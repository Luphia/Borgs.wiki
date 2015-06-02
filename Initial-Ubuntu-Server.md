## Install Library
```code
sudo chown <username> -R ~/
sudo apt-get update
sudo apt-get install openssl libtool autoconf automake uuid-dev build-essential gcc g++ python-software-properties unzip make git redis-server libcap2-bin -y
```

## Install Node with shell script
```code
vi install.sh
```
```file
#!/bin/bash

NODE_VERSION="v0.12.4"
NODE_FILENAME="node-$NODE_VERSION-linux-x64"
PARENT_LOCATION="/opt/nodejs"

###
### Install NodeJS ###
###

### Download NodeJS ###
cd /usr/local/src
sudo wget -nc http://nodejs.org/dist/$NODE_VERSION/$NODE_FILENAME.tar.gz
#wget -E -H -k -K -p http:///
sudo tar zxvf $NODE_FILENAME.tar.gz
sudo mkdir -p $PARENT_LOCATION
sudo mv $NODE_FILENAME $PARENT_LOCATION/

### Link binary files ###
rm -f /usr/local/bin/node
rm -f /usr/local/bin/npm
sudo ln -s $PARENT_LOCATION/$NODE_FILENAME/bin/node /usr/local/bin
sudo ln -s $PARENT_LOCATION/$NODE_FILENAME/bin/npm /usr/local/bin

sudo setcap cap_net_bind_service=+ep /usr/local/bin/node
```
```code
sh install.sh
rm install.sh
```

## Install pm2
```code
sudo npm install pm2 -g --unsafe-perm
sudo env PATH=$PATH:/usr/local/bin pm2 startup ubuntu -u [username]
```

## Server tuning
get auth for Node to use 80 & 443 port
```code
sudo setcap cap_net_bind_service=+ep /usr/local/bin/node
```
enhance max connections
```code
sudo vi /etc/security/limits.conf
```
```code
localadmin soft nofile 20480 
localadmin hard nofile 20480
```
```code
sudo vi /etc/pam.d/common-session
session required pam_limits.so
sudo vi /etc/profile
ulimit -SHn 20480
```
