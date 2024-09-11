## Installing ESXi Server
During class, we used Rufus to create bootable USB media using an ISO image for the ESXi 8.0 installer. (ISO image installers for ESXi can be found on Broadcom's website: Link --> [Here](https://support.broadcom.com/group/ecx/productfiles?displayGroup=VMware%20vSphere%20-%20Enterprise&release=8.0&os=&servicePk=202627&language=EN&groupId=204419)

Following this, I plugged my installer USB into an available USB Port on my SuperMicro Server.

![image](https://github.com/user-attachments/assets/b187550a-cd2c-4f49-baea-4c9c100dd0a3)

> Figure 3: Screenshot of me attaching the ESXi USB Installer onto my SuperMicro Server.

Using the SuperMicro's IMPI Web Interface, I rebooted the system to access the BIOS/Boot Menu and selected the Bootable ESXi USB. 

![image](https://github.com/user-attachments/assets/1305b9f7-270f-4a2b-b59f-05ea9a41196e)

> Figure 4: Screenshot of the ESXi 8.0 Installer running on my Class SuperMicro Server.

From here, the following steps need to be configured before the ESXi Installation can begin: (**More Screenshots needed here)
* Accept the VMWare EULA Agreement

![image](https://github.com/user-attachments/assets/3a39b08e-a619-4743-874b-7251d979e466)

* Select a disk to install the ESXi Host onto

![image](https://github.com/user-attachments/assets/2f2fd3b4-faf0-490c-9b70-aaf6d2bcf0ac)

* Specify the ESXi Installer to run a clean installation by overwriting the VMFS datastore (*Step only needed if there was already a previous installation of ESXi Server found on disk)

![image](https://github.com/user-attachments/assets/e60bf850-8064-4139-9245-81c2bcd66e76)

* **==IMPORTANT==** Following this, Configure a new password for the ESXi Root User 
> (*Note: We will need to use this password again at a later time to login and configure the server further via the Shell Console/Web Interface)

* Continue past CPU Errors (if any - you may get this error if you are using an unsupported CPU)

![image](https://github.com/user-attachments/assets/5294a62c-15f6-4169-91ba-2154e1cd68f3)

* Finally, select `Install` to confirm and begin the ESXi server installation

![image](https://github.com/user-attachments/assets/ab157ebb-473f-4905-ae95-d6c28271ff64)

> Note: After the installation progress begins, you may unplug the bootable USB from the system

![image](https://github.com/user-attachments/assets/636f7fb0-9f42-47e3-997a-aa11daf92ff3)

* After the installation is complete, your screen should look similar to the image below VV (ESXi Shell Console)

![image](https://github.com/user-attachments/assets/e400fd01-dd15-4807-ad21-294ca94b1db7)

***

## Configuring ESXi Networking and Host Management Interface
* Using IPMI to access the ESXi Shell Console on the host system, Press `F2` to configure/edit the system settings (*root user creds needed)
* The final setup should look similar to the image below, additionally your system should also be able to ping the default gateway, DNS Server, and or the internet (if available).

![image](https://github.com/user-attachments/assets/8bc8ad01-8452-4f24-9a0f-7f609c4d3277)

> Note: This setup is using the specs for the class network configuration

### Configuring a Static IPv4 Address
* Once logged into the ESXi Shell --> Navigate to `Configure Management Networks` > Select `IPv4 Configuration` and configure the necessary IP Settings

### Configuring DNS

### Configuring the ESXi Server's Host Management Network Adapter

