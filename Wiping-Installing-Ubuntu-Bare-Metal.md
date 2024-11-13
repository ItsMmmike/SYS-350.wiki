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
