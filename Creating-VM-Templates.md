## Creating VM Templates
> In this milestone, we research and learn how to create VM templates in our vCenter environment. This is useful as it can allow us to more quickly deploy standardized clones of our VM Template for use in future projects/milestone activities.

### Pre-Req:
  * Enable DHCP on the local network
    * For this environment, I created a new DHCP server on my AD01 for my internal SYS350 vcenter network
    > This is needed as VMs created from our Templates should acquire their IP via DHCP

    * To configure a new DHCP Server on AD01, Navigate to `Server Manager` > `Manage` > `Add Roles and Features` > `Add DHCP Server Role`
    * From here, I created a new IPv4 scope from 10.0.17.150-200/24

![image](https://github.com/user-attachments/assets/6ebd28ef-1a7b-4cc2-bd1d-1c79b6edd3c2)

![image](https://github.com/user-attachments/assets/40317859-08d7-466e-8dd6-38b6e13709d7)


### Creating Base VMs
* In order to create our VM Templates, we must first create a base image of our desired VMs (For this activity, I choose to use a Kali and Rocky 9 VM)
* To create each Base VM, I first downloaded an ISO installer for each VM and uploaded them to the local ESXi Server Datastore

![image](https://github.com/user-attachments/assets/3d4c8f6e-f146-4da8-adf6-b46bf92c689f)

* From here, I created new Base VMs using the specifications listed below

![image](https://github.com/user-attachments/assets/d425d56c-266e-433a-b89d-c8e73553fb92)

![image](https://github.com/user-attachments/assets/4c28cc98-abb5-4d00-a4de-90675d617566)


* After completing the initial installation for each Base VM, I made sure to update the system packages and proceeded to install VMWare-Tools on each system.

### Installing VMWare-Tools
> This is necessary as it enables us to more easily manage our template VMs once they have been deployed. Once running on each system, VMWare-Tools can allow us to manage the system power state (power on, power off, reboot, etc), configure system information and networking, as well as monitoring additional guest system information.

* On both system, make sure that you install perl as this is needed for VMWare-Tools to run properly (ex. `sudo apt install perl` or `sudo yum install perl`)

===

* **Kali Installation:**
  * VMWare-Tools should have already come installed by default on the system, however you can use the command `sudo apt install open-vm-tools'
  * Additionally, you can run the command `vmware-toolbox-cmd -v` to show the VMWare-Tools Version and verify that it is installed on the system

![image](https://github.com/user-attachments/assets/e8936573-1813-4755-9130-957680fcaf77)

===

* **Rocky 9 Installation:**
  * In order to install VMWare-Tools on my Rocky Base VM I ended up using the guides listed below
  * The Installation process works as follows:
    * Install tar + perl onto the system
    * Insert the VMWare Tools CDROM onto the VM then mount the disk onto the system
    * Copy over the installer file to a tmp directory, extract files then run the installation script
    * Lastly, you should be able to use the `vmware-toolbox-cmd -v` command to verify if VMWare-Tools has been successfully installed

![image](https://github.com/user-attachments/assets/ef4a13eb-df90-43ff-809d-ce2b48e2a24c)


  > ### Useful Links for Rocky 9 VMWare-Tools Installation:
  > * [installing vmware-tools via linux cmd](https://knowledge.broadcom.com/external/article/316557/installing-vmware-tools-in-a-linux-virtu.html)
  > * [Use link here unable to install vmware tools on rocky9 - due to non-existant "init" directory](https://docs.rockylinux.org/pl/guides/virtualization/vmware_tools/#installing-vmware-toolstm)
  > * [Link used to create a new cron job to start vmware tools on reboot](https://www.redswitches.com/blog/crontab-reboot/#:~:text=You%20need%20to%20use%20the,after%20the%20system%20starts%20up.&text=You%20need%20to%20provide%20the,command%20you%20wish%20to%20execute.&text=Once%20the%20job%20is%20added%2C%20save%20and%20exit%20the%20editor.)


* After confirming that VMWare Tools was installed on each of the Base VMs, I then turned off each system in order to prepare them to be converted into a template.

### Converting a VM to Template
* To convert a VM into a VM Template, Navigate to `vCenter` > Right-click on the VM you want to convert > Click on `Template` > Then select `Convert to Template`

![image](https://github.com/user-attachments/assets/5e00cdd1-177e-4a6d-8ff5-2d4356ff4779)

### Creating a VM Specification
> VM Specifications can be useful when deploying a standardized Template Clone as it can allow for additional customization of IP, hostname, storage, and hardware to be applied onto the new VM.

* In order to create a new VM Specifications for a given Template VM > Navigate to the VSphere Client Side Menu (top left hamburger menu) > Select “Policies and Profiles” > “VM Customization Specifications”

![image](https://github.com/user-attachments/assets/e1d11121-63b4-4538-b949-5ae5fc77bc77)

![image](https://github.com/user-attachments/assets/799c1a75-b2af-403d-92fb-6857a1cea2ba)

* The completed specification settings should look similar to below

![image](https://github.com/user-attachments/assets/63f3e218-720e-464e-9dd6-3660301878ae)


* Screenshot of both my Kali and Rocky 9 VM Specifications 

![image](https://github.com/user-attachments/assets/8ab121cd-286e-41d1-a0db-0c0501c21a1f)

### Deploying Template VMs using an existing Specification Setting
* To create a new Template VM using Specification Settings, first navigate to vCenter > Right click "template" > "New VM from this Template" > Configure Name + Storage/Folder Location to store the new VM > Under “Clone Options” Select “Customize the Operating System” > Select the desired VM Specification > Configure the necessary system settings > Lastly, Deploy + Test VM Functionality

* Example Template VM Deployment for a new Kali VM:

![image](https://github.com/user-attachments/assets/8974ce5e-edfc-4722-9742-9a694f9269b8)

![image](https://github.com/user-attachments/assets/41bc0575-fa4c-499b-ae42-5ee12c1bd4f9)

![image](https://github.com/user-attachments/assets/c95dcacf-4db5-468c-ae5a-baa762e77bef)


