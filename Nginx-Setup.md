# Nginx Setup


### WebSocket on Nginx

Nginx support websockets only after 1.3 v. So I have to upgrade my nginx to latest one,
[here](http://leftshift.io/upgrading-nginx-to-the-latest-version-on-ubuntu-servers) good guide for it.

After that we need to edit teach4tech conf file in /etc/nginx/sites-enabled folder, basically added few lines to location / directive:

```
   location / {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade; //or "upgrade" or "Upgrade"
        }
```