Steward Masternode Hosting
==========================


On this type of setup you don't need a server, Steward takes care of keeping it online.

What you need
-------------

* 100,000 YCE
* A local computer

Guide
-----

The main wallet will hold all YCE assets used to run the masternode.

For this guide, I'm going to refer to your main computer's wallet as the main wallet.

Step 1) 

Using the main wallet, create a new Myce address. Send exactly 100 000 YCE to this last address. 

Step 2) 

Enter https://steward.myce.world and copy paste your receiving address into the box.
Wait for Steward to acknowledge that your 100 000 YCE arrived and are confirmed. 

Step 3)

When confirmed Steward will ask you to verify the address is yours by signing a message on your local wallet.
On your local wallet menu tab, click on Tools and after that on `Debug Console`. The Tools Window will open for you to paste the message. 

Copy the answer you receive. A long string with letters and numbers. Paste it back into Steward.
Select the collateral that Steward recognized and click on Configure Masternode.

Step 4)

A line with your masternode identifier will appear. You can copy the config with the small button next to `Waiting for Remote Start`

While on the main wallet click on the Menu tab > Tools > Open Masternode Configuration File
A file will appear, you can now paste your config on it:

Example for you to substitute it with your values.

```
_MN01 YOUR_IP:23511 masternodeprivkey collateral_output_txid collateral_output_index_

**Example**: _MN1 31.14.135.27:23511 892WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh c8f4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1_
```

Save and close the file. 

Step 6) 

Quit your main wallet.
This action will reload the Masternode Configuration file.

Step 7) 
Open again the Debug Console by clicking on the Menu Tab > Tools > Debug console.

Steward will put an alias to your masternode, for example `myce-cash-combo`.
Enter the following text with your values on the command line and the alias of your masternode. 

`startmasternode alias true myce-cash-combo`


The output should look something like this:
```
                {
                       "overall" : "Successfully started 1 masternodes, failed to start 0, total 1",
                       "detail" : {
                          "status" : {
                             "alias" : "myce-cash-combo",
                             "result" : "successful"
                         }
                 }
```

Step 8) 

Steward dashboard will now show the Masternode is `Active`
It will turn into `Enabled` during the day.
Welcome to MYCE.
