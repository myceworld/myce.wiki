

* 100 000 YCE
* A single 24/7 running computer running Windows.
* A fixed IP Address

_Tutorial will use Windows as main wallet and masternode_

### Step 1) 
Open the debug console and type the following command:

`masternode genkey`
   
 _This will be the masternode's privkey. We'll use this later._

### Step 2) 
Next, enter the following on the same debug console

`getaccountaddress masternodename`

You have just created an address **on your own wallet**. 

### Step 3) 
Send exactly 100 000 YCE to the address above. You are generating this way a **collateral** for the masternode. 

### Step 4) 
Next, enter the command into the console:

`masternode outputs`

_This gets the proof of transaction of sending 100 000 YCE: collateral output tx and collateral output id_
If you receive open brackets as an answer it means that either the transaction is still not confirmed or that the address didn't receive exactly 100 000 YCE. 

### Step 5) 
Still on the main wallet open Tools > Open Masternode Configuration File
YOUR_IP value will be the result of your local IP. 

_MN01 YOUR_IP:23511 masternodeprivkey collateral_output_txid collateral_output_index_

**Example:** _MN1 31.14.135.27:23511 892WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh c8f4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1_

Substitute it with your own values and without the "<>"s

### Step 6) 
Tools > Open Wallet Configuration File
Copy paste the following information replacing your values:
```
rpcuser=long random username
rpcpassword=longer random password
rpcallowip=127.0.0.1
listen=0
server=1
daemon=1
logtimestamps=1
maxconnections=256
masternode=1
externalip=your unique public ip address
bind=your unique public ip address
masternodeaddr=your unique public ip address
masternodeprivkey=Result of Step 1
```
Make sure to replace rpcuser & rpcpassword with your own.

### Step 8) 
Close and restart your wallet.


### Step 9) 
Open the Debug Console and enter the following command:

`startmasternode alias 0 <alias>`

Make sure that the wallet is unlocked. The output should look something like this:

_Successfully started 1 masternodes, failed to start 0, total 1_

Welcome to MYCE World =)


