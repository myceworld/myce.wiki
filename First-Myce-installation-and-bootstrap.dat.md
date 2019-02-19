
**Always backup your wallet.dat**

## 1) Download Myce wallet and bootstrap.dat file

The latest wallet will be on Myce official Github under [Releases](https://github.com/myceworld/myce/releases)

## 2) Start the wallet

Double click on your downloaded Myce wallet and close it after a few minutes. We have just created the initial configuration files on the system and you have confirmed it works. 

## 3) Let's replace your wallet.dat and place the bootstrap for a fast sync

If you had a previous Myce wallet with funds you will replace the backup _wallet.dat_ into this new installation. Place it on /Myce folder on top of this newly generated wallet.dat.
  
Next for a faster sync place the bootstrap.dat file inside your /Myce folder with the name _bootstrap.dat_. This will synchronise Myce blockchain from your disk. 

Your /Myce folder can be found on this paths

```
Windows: C:\Users\%username%\AppData\Roaming\Myce

Mac OS: ~/Library/Application Support/Myce

Linux: ~/.Myce
```

## 4) Add fellow peer nodes to get connected immediately to the network

Open _myce.conf_ inside /Myce folder and copy/paste the following

```
addnode=68.148.208.207
addnode=51.15.196.225
addnode=140.82.10.152
addnode=95.179.146.127
addnode=185.125.216.181
addnode=209.250.237.76
addnode=173.199.70.181
addnode=209.97.134.194
addnode=144.202.52.44
```

## 5) Double click on your Myce wallet 

This will start your wallet and sync the entire blockchain. You can check against the official [Myce explorer](https://explore.myce.world) the corresponding block. 


 