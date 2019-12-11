
On this type of setup you will need to rent a Virtual Private Server that will mantain your node running online 24/7. You can do this on [Vultr](https://www.vultr.com/?ref=7560280)  

### With a main wallet and a rented Virtual Private Server

* 100,000 YCE
* A main computer
* Masternode Server or VPS (The computer that will be on 24/7) 

_Tutorial will use Windows as main wallet and Ubuntu Server 16.04 LTS for the VPS_

The main wallet will hold all YCE used to run the masternode.

For this guide, I'm going to refer to your main computer's wallet as the main wallet, and the VPS's wallet as the masternode wallet.

### Step 1) 
Using the main wallet, enter the debug console and type the following command:

`masternode genkey`
   
 (This will be the masternode's privkey. We'll use this later...)


### Step 2) 
Using the main wallet still, enter the following command :

`getaccountaddress masternodename`


### Step 3) 
Still in the main wallet, send exactly 100 000 YCE to this last address. 

### Step 4) 
On the main wallet, enter the command into the console:

`masternode outputs`

 (This gets the proof of transaction of sending 100 000 YCE: collateral output tx and collateral output id)


### Step 5) 
While on the main wallet Tools > Open Masternode Configuration File

_MN01 YOUR_IP:23511 masternodeprivkey collateral_output_txid collateral_output_index_

**Example**: _MN1 31.14.135.27:23511 892WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh c8f4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1_

Substitute it with your own values and without the "<>"s


### Step 6) 
Restart the main wallet.

### Step 7) 
Login now on the VPS Server with your root and password usually located on the dashboard of the service you are using. 

We will download an executable with MYCE code from official github
`wget https://github.com/myceworld/myce/releases/download/v3.0.0.0/myce-3.0.0-x86_64-linux-gnu.tar.gz`

We unzip this file on the server
`sudo tar -xvzf myce-3.0.0-x86_64-linux-gnu.tar.gz`

We create the hidden folder where all the configuration files usually are
`mkdir ~/.myce`

We go into the root folder
`cd ~`

### Step 8) 
Open the myce.conf file with the following command

`nano ~/.myce/myce.conf`

Copy paste the following information
```
rpcuser=username
rpcpassword=mysupersecretpassword
daemon=1
listen=1
server=1

externalip=your_ip
bind=your_ip
masternode=1
masternodeaddr=your_ip:23511
masternodeprivkey=myprivatekey
```

Make sure to replace rpcuser & rpcpassword with your own chosen words. After pasting that information press *Control X* and following that *Y* to save your modifications. You can check what you have just did is correct by typing this on the command line: 
`cat ~/.myce/myce.conf`

### Step 9) 
Let's enter the folder to start our VPS node
`cd ~/myce-3.0.0/bin`

And we can now start this VPS node with
`./myced -daemon`

It should tell you it's starting =)


### Step 10) 
Coming back to the main desktop wallet, open the Debug Console and enter the following command:

`startmasternode alias 0 "alias of first masternode"`

 (Make sure wallet is unlocked)

The output should look something like this:
```
                {
                       "overall" : "Successfully started 1 masternodes, failed to start 0, total 1",
                       "detail" : {
                          "status" : {
                             "alias" : "mn1",
                             "result" : "successful"
                         }
                 }
```

### Step 11) 
To confirm everyting is correct in the VPS node wallet, type the following command:

`./myce-cli masternode status`

You should get "message" : "Masternode successfully started"

Welcome to MYCE
