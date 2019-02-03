UNIX BUILD NOTES
====================

You can rent a Virtual Private Server and setup a MYCE wallet Ubuntu 16.04 VPS 

Prepare your Linux (Ubuntu & Debian) server
----------------------------------------------

Login as root user with the information you received on your terminal:

        ssh root@ip_address

	apt-get install build-essential libtool autotools-dev autoconf pkg-config libssl-dev libevent-dev libboost-all-dev

        add-apt-repository ppa:bitcoin/bitcoin

        apt-get update

	apt-get install libdb4.8-dev libdb4.8++-dev


To Build
---------------------

```bash
./autogen.sh
./configure
make
make install # optional
```