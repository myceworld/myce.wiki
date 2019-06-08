
On this type of setup you can use a Virtual Private Server that will mantain your node running online 24/7. You can do this on [Vultr](https://www.vultr.com/?ref=7560280)  

### With a main wallet and a rented Virtual Private Server

_Tutorial will use Windows as main wallet and Ubuntu Server 16.04 LTS for the VPS_


### Step 1) 
Login as root user with the information you received on your terminal by typing the following:

``` 
ssh root@ip_address
```
If you are going to install more than 1 daemon/wallet on the same vps you should create several users. One user for each daemon/wallet

Create a Unix user and give sudo/root power for each one
```
adduser username
usermod -aG sudo username
```

### Step 2) 
For entering the user and going into main folder
```
su username
cd 
```

We will download an executable with MYCE code from official github
`wget https://github.com/myceworld/myce/releases/download/v3.0.0.0/myce-3.0.0-x86_64-linux-gnu.tar.gz`

We unzip this file on the server
`sudo tar -xvzf myce-3.0.0-x86_64-linux-gnu.tar.gz`

### Step 3) 
Let's enter the folder to start our VPS node
`cd ~/myce-3.0.0/bin`

And we can now start this VPS node with
`./myced -daemon`

It should tell you it's starting 

### Step 4) 
To control your blockchain against https://explorer.myce.world:
`./myce-cli getblockcount`

### Step 5) Optional
Repeat from step 2 for each user. You should wait for each blockchain to sync so you don't load your virtual server that much.

Welcome to MYCE
