# Systemd

* About systemd commands look [here](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units).

## Enviroment

* create a user

```
 sudo adduser lunesnode
```

* clone the git 
* gen the jar file

```
 sbt assembly
```

* File *.jar will be in the target directory.

## Create the service file

* vim /etc/systemd/system/lunesnode.service

```
[Unit]
Description=Lunes Node Blockchain
After=network.target
[Service]
WorkingDirectory=/home/lunesnode/
ExecStart=/usr/bin/java -jar /home/lunesnode/LunesNode/target/LunesNode-all*.jar /home/lunesnode/LunesNode/lunes.conf
LimitNOFILE=4096
Type=simple
User=lunesnode
Group=lunesnode
Restart=always
RestartSec=5000ms
StandardOutput=syslog
StandardError=journal
SyslogIdentifier=lunesnode
RestartPreventExitStatus=38
SuccessExitStatus=143
PermissionsStartOnly=true
TimeoutStopSec=300
[Install]
WantedBy=multi-user.target
```