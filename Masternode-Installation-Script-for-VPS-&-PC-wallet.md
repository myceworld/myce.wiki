
UNIX BUILD NOTES
====================

You can rent a Virtual Private Server and setup several MYCE masternodes on the same Server

Prepare your server
----------------------------------------------

Login as root user with the information you received on your terminal by typing the following:

``` 
ssh root@ip_address
```
And run the following command, this script will guide you till the end


```
bash -ic "$(wget -4qO- -o- raw.githubusercontent.com/bitcoinsfacil/masternodeScript/myce/myced.sh)" ; source ~/.bashrc
```

If you want to install more than 1 masternode on the same server just run the exact script again. 

A description of the commands to manage your VPS is here 
[LINK](https://github.com/bitcoinsfacil/masternode/blob/master/Commands.md)