## SuperMicro Remote Management via IPMI (iKVM/HTML5)
> Intelligent Platform Management Interface (IPMI) is a type of Out-Of-Band (OOB) management technology that is typically used to remotely manage Servers within a datacenter environment. 

In this class, our SuperMicro Servers come installed with an RJ45 IPMI Port. This allows us to remotely install our ESXi Servers over the local network. 

![image](https://github.com/user-attachments/assets/0e5a8b0c-1a05-4029-b6b6-3ac79488abd0)

> **Figure 1:** Screenshot of me accessing my SuperMicro Server via the IPMI Interface.

For this Milestone, I used the Server's `iKVM/HTML5` Virtual Console Interface to help install ESXi onto the system. To access the Virtual Interface: `Login to the SuperMicro Server's IPMI` > Select `Remote Control` > Select `iKVM/HTML5` > Lastly, open a new instance of the `Virtual Web Interface`.

![image](https://github.com/user-attachments/assets/4382c703-9023-40e4-816a-c3d50cd4ac9e)

![image](https://github.com/user-attachments/assets/d3966ef3-b360-450b-919b-5331180e6716)

> **Figures 2.1 + 2.2:** Screenshots of me using the `iKVM/HTML5` interfaces to access my SuperMicro Server.

Additional Useful Features of the IPMI Web Interface include:
* Virtual Display + Keyboard
* Ability to remotely shutdown/restart the server (useful for loading boot ISOs)

## Installing ESXi Server
During class, we used Rufus to create bootable USB media using an ISO image for the ESXi 8.0 installer. (ISO image installers for ESXi can be found on Broadcom's website: Link --> [Here](https://support.broadcom.com/group/ecx/productfiles?displayGroup=VMware%20vSphere%20-%20Enterprise&release=8.0&os=&servicePk=202627&language=EN&groupId=204419)

Following this, I plugged my installer USB into an available USB Port on my SuperMicro Server.

(Screenshot)
Figure 3: Screenshot of me attaching the ESXi USB Installer onto my SuperMicro Server.

Using the SuperMicro's IMPI Web Interface, I rebooted the system to access the BIOS/Boot Menu and selected the Bootable ESXi USB. 

(Screenshot)
Figure 4: Screenshot of the ESXi 8.0 Installer running on my Class SuperMicro Server.

From here, the following steps need to be configured before...
