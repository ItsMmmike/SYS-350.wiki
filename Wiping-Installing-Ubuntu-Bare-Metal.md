## Wiping VMWare ESXi Server Using Gparted
> For this milestone, we will need to install Ubuntu onto the Bare Metal SuperMicro Server. To facilitate this, I used Gparted (disk management and partitioning tool) to wipe the previous ESXi Server install to allow only the new Ubuntu Desktop Install to run on the system.
* In order to wipe my ESXi Install, I first downloaded a live x64 Gparted ISO from their website [Here](https://gparted.org/download.php).
* Next, I downloaded [Rufus](https://rufus.ie/en/) in order to mount the Gparted ISO to a Bootable USB Drive
* From here I connected the Gparted Bootable USB used my SuperMicro Server and used the IPMI interface to reboot the server into the Gparted Menu

![{6830D954-5D10-411A-AEA9-0C74B14CBE18}](https://github.com/user-attachments/assets/8bb6b381-5f70-4ae6-b825-9a2e2bb75d27)

* Once in Gparted, I removed all partitions found on my Server’s Hard Drive, then clicked on the “check mark” to apply the changes as shown below. (*make sure that all system drives + partitions have been selected to be wiped)

![{900B04C3-7A93-40BD-9AC3-39FFEBC5ECF3}](https://github.com/user-attachments/assets/7b201fb1-b8a3-464f-a494-391ec29a175d)

![{5E096121-9E27-472D-BF8E-9B452ACDF4E2}](https://github.com/user-attachments/assets/bda9840b-505a-4f53-bd44-e65a2e79e263)

* After verifying successful deletion of the System's Partitions, I shutdown the server and removed the bootable USB drive.


## Installing Ubuntu Desktop Bare Metal
> In order to install MicroStack, we first need to install Ubuntu to act as a foundation layer for other necessary MicroStack Services to run on top.


## Installing Chrome Remote Desktop on Ubuntu
> Chrome Remote Desktop is useful in this environment as it can allow us to remotely manage the server environment.

* To configure Chrome remote desktop, I first navigated to the link [here](https://remotedesktop.google.com/headless) and clicked on “begin” to setup a headless client install on my class workstation.

![image](https://github.com/user-attachments/assets/24568299-2a8d-48dc-b06b-6eb57b7692d6)

* From here, I downloaded and installed the Chrome Remote Desktop Deb file onto my Ubuntu Server

```bash
# Downloads Chrome Remote Desktop (CRDP) install file
wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb ~/Downloads

# Installs deb file onto system
sudo apt install ~/Downloads/chrome-remote-desktop_current_amd64.deb

# Run Authorization Script
DISPLAY= /opt/google/chrome-remote-desktop/start-host --code="<SYSTEM-SPECIFIC-ID-HERE>(**Generate this with your specific CRDP Authorization Session" --redirect-url="https://remotedesktop.google.com/_/oauthredirect" --name=$(hostname)
```
* From here, Chrome Remote Desktop will prompt you to enter a new PIN to access your Ubuntu Server
* Following this, you should now be able to login to your Ubuntu Server via Chrome Remote Desktop
> Note: Make sure to log out of your user account before attempting to remote into your server as this can cause session conflicts

![image](https://github.com/user-attachments/assets/a4d38cb9-ae09-491e-a22f-07d227153138)

> ^^ Screenshot of Super13 Successfully added as an available host on my Chrome Remote Desktop management console

![image](https://github.com/user-attachments/assets/76dfa247-3226-4adf-921d-1da89175319a)

> ^^ Successful remote session onto Super13 Ubuntu Server via CRDP