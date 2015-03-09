=========Setup CentOS 6.5 with mongo on Azure====================

1. Create new vm on Azure make sure to add MongoDB endpoint 27017 port

2. Connect via ssh

3. Disable SELinux 
 sudo vi /etc/sysconfig/selinux
 SELINUX=disabled 

4. System Architecture should be x64 check by running  
 arch

5. Add mongo repos
 sudo vi /etc/yum.repos.d/mongodb.repo
 [mongodb]
name=MongoDB Repository
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64/
gpgcheck=0
enabled=1

6. Install MongoDB
 yum install mongodb-org

mongodb-org
This package is a metapackage that will automatically install the four component packages listed below.
mongodb-org-server
This package contains the mongod daemon and associated configuration and init scripts.
mongodb-org-mongos
This package contains the mongos daemon.
mongodb-org-shell
This package contains the mongo shell.
mongodb-org-tools
This package contains the following MongoDB tools: mongoimport bsondump, mongodump, mongoexport, mongofiles, mongooplog, mongoperf, mongorestore, mongostat, and mongotop.

7. Configure Firewall

sudo iptables -A INPUT -s <ip-address> -p tcp --destination-port 27017 -m state --state NEW,ESTABLISHED -j ACCEPT

sudo iptables -A OUTPUT -d <ip-address> -p tcp --source-port 27017 -m state --state ESTABLISHED -j ACCEPT

8. Save iptables
 sudo service iptables save

9. Restart iptables
 sudo service iptables restart

10. Edit mongo conf 
 sudo vi /etc/mongod.conf
	comment out #bind_ip 127.0.0.1
	in order to allow to connect remotely

11. Start MongoDB

 sudo service mongo start

TAKE A LOT OF TIME ON AZURE BASIC A0 INSTANCE

=========================ATTACHING DATA DISK TO VM=====================

1. In azure select your vm and secret Attach empty data disk option
 Select name and size, ok
2. Login via ssh, run dmesg to see latest hardware update logs
3. Find something like sdc: unknown partition table
4. Format new drive sudo mkfs.ext4 /dev/sdc
	if ask it whole drive click yes
5. Find UUID of new disk sudo blkid /dev/sdc
6. Add new line to disk mapping sudo vi /etc/fstab
  mount to /mongo
7. Create folder /mongo
   sudo mkdir /mongo
   sudo mkdir /mongo/data
   sudo mkdir /mongo/log
8. Mount sudo mount /mongo
9. Add permissions for mongo user
	sudo chown mongod.mongod /mongo
	sudo chown mongod.mongod /mongo/data
	sudo chown mongod.mongod /mongo/log
10. Edit sudo /etc/mongod.conf
change data path, log path, pid path

11. Restart sudo sevice mongod restart

12. Add mongod service to autostart
 sudo chkconfig mongod on

 

=========================TROUBLESHOOTING================================
If you see message like can’t find locale or UTF or LC_CTYPE and LC_ALL
run
locale -a to display all locales 
find something like en.US_utf8
and run
export LC_CTYPE=“en.US_utf8”
export LC_ALL=“en.US_utf8”

————————————————

If you can’t start mongo and it says something like
exception in initAndListen:

you can try:
1. remove lock file and start again
2. remove data directory and start again
