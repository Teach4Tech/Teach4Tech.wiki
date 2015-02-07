Currently working with binary.js websocket server which will create read stream and then will pipe it to client, but the client side will not start the payback until stream is ended :(


```
  binaryClient.on('stream', function (stream) {
          var parts = [];
          stream.on('data', function (data) {
            parts.push(data);
          });
          stream.on('error', function (err) {
            cb(err);
          });

          stream.on('end', function () {
            var src = (window.URL || window.webkitURL).createObjectURL(new Blob(parts));
            cb(null, src);
          });
        });
```


With this solution it will start playback with partially loaded video content :)

Solution with lazy loading of video file with PartialContent:

```
var fs = require("fs"),
    http = require("http"),
    url = require("url"),
    path = require("path");

http.createServer(function (req, res) {
  if (req.url != "/movie.mp4") {
    res.writeHead(200, { "Content-Type": "text/html" });
    res.end('<video src="http://localhost:8888/movie.mp4" controls></video>');
  } else {
    var file = path.resolve(__dirname,"movie.mp4");
    var range = req.headers.range;
    var positions = range.replace(/bytes=/, "").split("-");
    var start = parseInt(positions[0], 10);

    fs.stat(file, function(err, stats) {
      var total = stats.size;
      var end = positions[1] ? parseInt(positions[1], 10) : total - 1;
      var chunksize = (end - start) + 1;

      res.writeHead(206, {
        "Content-Range": "bytes " + start + "-" + end + "/" + total,
        "Accept-Ranges": "bytes",
        "Content-Length": chunksize,
        "Content-Type": "video/mp4"
      });

      var stream = fs.createReadStream(file, { start: start, end: end })
        .on("open", function() {
          stream.pipe(res);
        }).on("error", function(err) {
          res.end(err);
        });
    });
  }
}).listen(8888);
```

More deeply about Node.js and partial content [here](http://www.codeproject.com/Articles/813480/HTTP-Partial-Content-In-Node-js)

But looks like fs.createReadStream doesn't support files bigger then 1.7 Gig, f*ck :(

So maybe 1.7 Gig is enough not sure, but there is another way :
[Here](https://github.com/mifi/hls-vod) some Http Live Streaming solution HLS need to try it as well.
Basically it spawning child process with video codecs like (ffmpg, vlc, or smth like these) and pipe their output to client.