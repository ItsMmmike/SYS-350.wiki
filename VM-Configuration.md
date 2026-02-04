# Description
In this milestone, I configure a new FW01 PFSense VM to act as the internal Firewall/Router for my internal vCenter network environment. Additionally, I also setup an Xubuntu Mgmt01 VM in order to complete the rest of the PFsense config via the Web GUI.

## SYS-350 FW01 - PFSense Config

![image](https://github.com/user-attachments/assets/aed7fe86-c4f9-4531-b749-30aaad405d73)

For this installation, I used the following specs for the new VM deployment:
* Name: `FW01`
* 1 CPU
* 2GB RAM
* 8GB Storage (Thin Provision)
* NET-Adapter_1: (VM Network)
* NET-Adapter_2: (Internal-Net)
* CD/ROM: "pfSense-CE-2.7.0.iso"

### Additional Resources:
* Link to guide - (How to configure a PFsense Firewall/Router)


## SYS-350 Mgmt01 - Xubuntu Config

![image](https://github.com/user-attachments/assets/1fa8cbbf-3a5d-4b35-8e32-e31cc28c2277)

The following specs were used for the deployment of the Mgmt01 VM:
* Name: `Mgmt01`
* 2 CPU
* 5GB RAM
* 30GB Storage (Thin Provision)
* NET-Adapter_1: (VM Network) --> Switch over to (Internal-Net) after completing basic config
* CD/ROM: "xubuntu-22.04-desktop-amd64.iso"

## Extra Notes:
* This VM will be used to complete the setup and installation of `FW01` via the Web GUI
* The end result should look similar to below VV

![image](https://github.com/user-attachments/assets/822f4277-d81c-406b-aab4-2da8526325f3)


### Additional Resources:
* For more information on how to complete basic config, refer to the linked guide --> [here](https://github.com/ItsMmmike/SYS-255_Tech-Journal/wiki/Lab-01:-Environment-Setup)