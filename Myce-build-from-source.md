UNIX BUILD NOTES
====================

Login as root user with the information you received on your terminal by typing the following:

``` 
ssh root@ip_address
```

Firewall setup defaults
-----------------------
UFW’s defaults are to deny all incoming connections and allow all outgoing connections. 
Anyone trying to reach your cloud server would not be able to connect, while any application within the server would be able to reach the outside world.

```
ufw default deny incoming
ufw default allow outgoing
```

Allow port 22 for ssh connection
```
ufw allow ssh
```

Allow Myce node port
```
ufw allow 23511
```

Enable Firewall
```
ufw enable
```


Download the build packages 

```
apt-get install build-essential libtool autotools-dev autoconf pkg-config libssl-dev libevent-dev libboost-all-dev
```

```
add-apt-repository ppa:bitcoin/bitcoin
```

Update 


```
apt-get update
```

```
apt-get install libdb4.8-dev libdb4.8++-dev
```

Git clone MYCE source code
-------------------------

```
git clone https://github.com/myceworld/myce.git & cd myce
```



And Build
---------------------

You will execute the installation scripts one by one

```
./autogen.sh
```
```
./configure
```
This last one will take at least 15minutes and should execute without errors. 

```
make
```

Once finished Myce is ready to start. 

```
cd src
```

Start your MYCE daemon

```
./myced -daemon
```

