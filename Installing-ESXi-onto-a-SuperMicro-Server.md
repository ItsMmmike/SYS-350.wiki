## Installing ESXi Server
During class, we used Rufus to create bootable USB media using an ISO image for the ESXi 8.0 installer. (ISO image installers for ESXi can be found on Broadcom's website: Link --> [Here](https://support.broadcom.com/group/ecx/productfiles?displayGroup=VMware%20vSphere%20-%20Enterprise&release=8.0&os=&servicePk=202627&language=EN&groupId=204419)

Following this, I plugged my installer USB into an available USB Port on my SuperMicro Server.

(Screenshot)
Figure 3: Screenshot of me attaching the ESXi USB Installer onto my SuperMicro Server.

Using the SuperMicro's IMPI Web Interface, I rebooted the system to access the BIOS/Boot Menu and selected the Bootable ESXi USB. 

(Screenshot)
Figure 4: Screenshot of the ESXi 8.0 Installer running on my Class SuperMicro Server.

From here, the following steps need to be configured before the ESXi Installation can begin: (**More Screenshots needed here)
* Accept the VMWare EULA Agreement
* Select a disk to install the ESXi Host onto
* Specify the ESXi Installer to run a clean installation by overwriting the VMFS datastore (*Step only needed if there was already a previous installation of ESXi Server found on disk)
* Continue past CPU Errors (if any - you may get this error if you are using an unsupported CPU)
* Finally, select `Install` to confirm and begin the ESXi server installation
> Note: After the installation progress begins, you may unplug the bootable USB from the system

(Screenshot of completed installation goes here)

(Screenshot of ESXi server configuration menu goes here)