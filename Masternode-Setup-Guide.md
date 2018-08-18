## **Seed Blockchain Masternode Setup Guide**
This guide will assist you in setting up a Seed Blockchain Masternode (MN) on a Linux Server running Ubuntu 16.04
If you require further assistance please contact the Seed Blockchain project team @ [Seed Blockchain Discord](https://discord.gg/x4xW4uz)

## **Masternode Requirements**
1. 10,000 Seed Blockchain (SDB) tokens - purchase @ [Seed Blockchain Discord](https://discord.gg/x4xW4uz)
2. A VPS running Linux Ubuntu 16.04 - [Vultr](https://www.vultr.com/)
3. The Seed Blockchain Windows Local Wallet Installed - [Seed Blockchain Wallet](https://github.com/blockchainseed/seedblockchain/releases)
4. An SSH client - [PuTTY - SSH and Telnet Client Official Website](https://www.chiark.greenend.org.uk/~sgtatham/putty/)

## **Contents**
* **[Part 1:](https://github.com/blockchainseed/seedblockchain/wiki/Masternode-Setup-Guide#part-1-create-a-new-sdb-wallet-address-and-send-exactly-10000-sdb-tokens-for-mn-collateral)** Create a new SDB wallet address and send exactly 10,000 SDB tokens for MN collateral
* **[Part 2:](https://github.com/blockchainseed/seedblockchain/wiki/Masternode-Setup-Guide#part-2-obtain-the-transaction-hash-and-the-masternode-private-key)** Obtain the "Transaction Hash" and the "Masternode Private Key"
* **[Part 3:](https://github.com/blockchainseed/seedblockchain/wiki/Masternode-Setup-Guide#part-3-deploy-a-new-vps-server-using-vultr)** Deploy a new VPS server using Vultr
* **[Part 4:](https://github.com/blockchainseed/seedblockchain/wiki/Masternode-Setup-Guide#part-4-connect-to-the-vps-and-install-the-mn-script-via-putty)** Connect to the VPS and install the MN script via PuTTY
* **[Part 5:](https://github.com/blockchainseed/seedblockchain/wiki/Masternode-Setup-Guide#part-5-prepare-the-local-wallet-by-updating-the-masternodeconf-file)** Prepare the local wallet by updating the "masternode.conf" file
* **[Part 6:](https://github.com/blockchainseed/seedblockchain/wiki/Masternode-Setup-Guide#part-6-start-the-mn-and-check-the-status-via-putty)** Start the MN and check the status via PuTTY

## **Part 1: Create a new SDB wallet address and send exactly 10,000 SDB tokens for MN collateral**
**1.1 Create a new wallet address for each MN**
* Open the Seed Blockchain Windows local wallet
* From the top menu, go to **_File > Receiving addresses..._**
* Create a new wallet address for each MN

**1.2 Enable coin control features in the wallet**
* From the top menu, go to **_Settings > Options_**
* In the pop up window, navigate to the **"Wallet"** tab
* Make sure **"Enable coin control features"** is selected - this allows you to select where the 10,000 SDB tokens will be sent from within your current wallet and prevent tokens used for staking or allocated to another MN from being used
* Select **OK** to save settings

**1.3 Send exactly 10,000 SDB tokens to the new wallet address**
* Navigate to the **"Send"** tab
* Select **"Inputs..."**
* Select the wallet address/es where you want the 10,000 SDB tokens to be sent from by ticking the relevant checkboxes - if the wallet address/es has not been selected, the wallet will automatically use the next available wallet address
* Select **OK** to save the selection
* Paste the new wallet address created in **1.1** into the **"Pay To:"** field
* Leave blank or type any name into the **"Label:"** field
* Type **_10,000_** into the **"Amount:"** field
* Select **Send** (bottom left) to send the 10,000 SDB tokens to the new wallet address
* Leave the Seed Blockchain Windows local wallet open
* **NOTE:** Make sure the wallet address/es where the 10,000 SDB tokens is being sent from holds more than 10,000 SDB tokens to cover the transaction fee. If this is not done, the transaction will be less than the required 10,000 SDB tokens and the MN will not start

## **Part 2: Obtain the "Transaction Hash" and the "Masternode Private Key"**
**2.1 Obtain the "Transaction Hash"**
* The outputs will be used in **Part 5** to update the "masternode.conf" file
* Open the Seed Blockchain Windows local wallet
* From the top menu, go to **_Tools > Debug console_**
* Navigate to the **"Console"** tab
* Type **_masternode outputs_** into the input box (bottom) and hit **Enter**
* Copy the string of numbers/letters between the brackets into Notepad to be used later
* The long continuous string of numbers/letters will be used for the **collateral_output_txid**
* The single digit at the end (0 or 1) will be used for the **collateral_output_index**
* Leave the Seed Blockchain Windows local wallet open
* **NOTE:** Each 10,000 SDB transaction will create a new "Transaction Hash"

**2.2 Obtain the "Masternode Private Key"**
* The output will be used in **Part 4** during the MN install script and **Part 5** to update the "masternode.conf" file
* Open the Seed Blockchain Windows local wallet
* From the top menu, go to **_Tools > Debug console_**
* Navigate to the **"Console"** tab
* Type **_masternode genkey_** into the input box (bottom) and hit **Enter**
* Copy the string of numbers/letters into Notepad to be used later
* Leave the Seed Blockchain Windows local wallet open
* **NOTE:** A new private key is created every time the command is entered into the console. It does not matter which private key is used as long as a different private key is used for each MN created

## **Part 3: Deploy a new VPS server using Vultr**
**3.1 Register or use an existing account at Vultr**
* Follow the registration process and deploy funds into the account at [Vultr](https://www.vultr.com/)
* **NOTE:** Other VPS providers can be used

**3.2 Deploy a new VPS server**
* From the left hand navigation, go to "Servers"
* Select "Deploy New Server" ("+" icon in the top right)
* Select any **"Server Location"**
* Select Ubuntu 16.04 for **"Server Type"**
* Select $5/month or 1 CPU, 1024mb Memory, 1000Gb Bandwidth for **"Server Size"**
* Type any name into **"Server Hostname & Label"**
* Select **Deploy Now**

**3.3 Obtain the IP address and password of the deployed VPS server**
* The outputs will be used in **Part 4** to log onto the VPS server via PuTTY
* Select the deployed server from your Vultr dashboard
* Copy the "IP Address" and the "Password" into Notepad to be used later
* **NOTE:** A new server must be deployed for each MN created. You cannot install more than one SDB MN on the same VPS server

## **Part 4: Connect to the VPS and install the MN script via PuTTY**
**4.1 Download and install PuTTY**
* Install PuTTY from the [PuTTY - SSH and Telnet Client Official Website](https://www.chiark.greenend.org.uk/~sgtatham/putty/)
* **NOTE:** Other SSH clients can be used

**4.2 Log onto your VPS server via PuTTY**
* Open PuTTY
* Paste the IP address obtained in **3.3** into the **"Host Name (or IP address)"** field
* Select **Open**
* A **"PuTTY Security Alert"** pop up window will appear if this is the first time you are logging onto the VPS server via PuTTY. Select Yes to continue
* The PuTTY command window will now be opened
* Type in **_root_** after **"login as:"** and hit **Enter**
* Paste the Password obtained in **3.3** when the password is requested and hit **Enter**
* **NOTE:** To paste any value into PuTTY you must **RIGHT CLICK**. Ctrl + v does not work
* For additional instructions on how to log onto your VPS server via PuTTY, read the [Vultr PuTTY Guide](https://www.vultr.com/docs/connecting-to-your-server-with-ssh-via-putty-on-windows)

**4.3 Install the MN script using PuTTY**
* Copy and paste **_wget http://66.42.53.154/files/sdb_mn.sh_** into PuTTY and hit **Enter**
* Copy and paste **_bash sdb_mn.sh_** into PuTTY and hit **Enter**
* Type **_Y_** and hit **enter** for any prompts during the install process
* When prompted for the "Masternode Private Key", copy and paste the string of numbers/letters generated in **2.2** and hit **Enter**
* After the install script has finished running, leave PuTTY open

## **Part 5: Prepare the local wallet by updating the "masternode.conf" file**
**5.1 Open the "masternode.conf" file**
* Open the Seed Blockchain Windows local wallet
* From the top menu, go to **_Tools > Open Masternode Configuration File_**
* If prompted, open up the file with Notepad

**5.2 Update the "masternode.conf" file with the details of the MN created**
* Details of the MN created will need to be set exactly in the following format: **_alias IP:port masternodeprivkey collateral_output_txid collateral_output_index_**
* **_alias_** - any name determined by you e.g. MN1, MN2, MN3
* **_IP:port_** - the IP address from **3.3**, the port will **ALWAYS** be **5401** for a SDB MN
* **_masternodeprivkey_** - the "Masternode Private Key" generated in **2.2**
* **_collateral_output_txid_** - the "Transaction Hash" generated in **2.1** (long string of numbers/letters)
* **_collateral_output_index__** - the "Transaction Hash" generated in **2.1** (single 0 or 1 at the end)
* **NOTE:** Make sure there is a **SINGLE SPACE** between each element
* An example of a completed string **_mn1 127.0.0.2:5401 93HaYBVUCYjEMeeH1Y4sBGLALQZE1Yc1K64xiqgX37tGBDQL8Xg 2bcd3c84c84f87eaa86e4e56834c92927a07f9e18718810b92e0d0324456a67c 0_**
* Copy and paste the entire string containing the MN details into the next line of the opened Masternode Configuration File
* From the top menu, go to **_File > Save_**
* Close the Masternode Configuration File

**5.3 Restart the Seed Blockchain Windows local wallet**
* Close the Seed Blockchain Windows local wallet
* Open the Seed Blockchain Windows local wallet

## **Part 6: Start the MN and check the status via PuTTY**
**6.1 Start the MN from the Seed Blockchain Windows local wallet**
* Open the Seed Blockchain Windows local wallet
* Navigate to the **"Masternodes"** tab
* Select the MN created in **5.2** under the **"My Masternodes"** sub-tab
* Select **Start alias** (bottom left)

**6.2 Check the status of the MN via PuTTY**
* Return to the logged in PuTTY command window. If this has been closed, follow the instructions in **4.2** again
* Copy and paste **_seedblockchain-cli masternode status_** into PuTTY and hit **Enter**
* **"status"** should return a value of **"4"** if the MN has been successfully started
* **"outputidx"**, **"netaddr"**, **"addr"** values should all match the values of the created MN

## **Congratulations! You have successfully setup your SDB MN!**
