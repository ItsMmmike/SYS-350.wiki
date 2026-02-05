# Description:
In this guide, I briefly cover the process of configuring Datastores and Virtual Networking on an ESXi Host Server.

> Note: For both tasks, you will need to have already configured basic networking and the network management port as we will be configuring the ESXi Server via the Web Interface.

## Configuring Datastores
In order to configure Datastores on the ESXi Web Interface: 
1. First navigate over to `Storage` > Select `Datastores` > Click on `New Datastore`
2. Select `Create new VMFS datastore`
3. Specify the storage device to use for the new datastore + specify a new datastore name (In my case, I used: `datastore1-super13`)
4. Select Default options for `Partitioning Options`
5. Select `Finish` to create the new datastore

### Configuring Datastore "ISOs" Directory + Adding New ISOs
* Following the creation of the new datastore, you should now be able to access its file directory by Navigating to the Main Menu > Selecting `Storage` > Right-Click your new datastore > And lastly, selecting "Browse" in the sub-menu.
* From here, you should be able to select the datastore and hit `Create Directory` to add a new folder to your datastore (In my case, I created a new directory named "ISOs" to store all of my VM ISOs needed for class)
* Lastly, you can upload files such as ISOs to the datastore by selecting the `Upload` button and specifying the file you wish to upload

![image](https://github.com/user-attachments/assets/56d0c7d4-e722-433a-a5e0-d2e83528a2d3)

> Screenshot of me successfully uploading ISO files onto my ESXi datastore for the PFsense and Xubuntu installers

## Configuring Virtual Networking
* In order to create a new Virtual Host-Only network on the ESXi Server, First Navigate to `Networking` > `Virtual Switches` > `Add Virtual Switch` > `Configure new Virtual Switch Settings` > Specify a new name for your new vSwitch and click `Add` (This should look similar to below)

![image](https://github.com/user-attachments/assets/2e3d83b6-ab53-473a-9f71-74764a345a98)

![image](https://github.com/user-attachments/assets/e347421b-7516-49f2-a7f6-7b78f4693315)

* Lastly, we need to configure a new Port Group for the new vSwitch in order to allow VMs to connect to the new Network.
* This can be done be Navigating to `Networking` > `Port groups` > `Add port group` > `Configure new port group settings` > Specifying a new name for the new Port Group ("350-Internal") and clicking on `Add`. (This should also look similar to below)

![image](https://github.com/user-attachments/assets/f730bfd9-4831-41ba-a48d-27ae23a8a7be)

![image](https://github.com/user-attachments/assets/3d9ae16a-2288-4c3d-90c2-cab2c7cb3584)

> From here, you should now be able to use the newly created network to connect to local VMs
