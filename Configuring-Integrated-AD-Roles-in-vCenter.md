## Configuring Integrated User/Group AD Roles in vCenter
> In this Milestone, we also learn how configure vCenter Roles and Folder Permissions in order to restrict VM access for AD Users.

### Pre-Reqs:
* In order to configure AD User Permissions, I first created three users in AD ("alice", "bob", and "charlie"). 
* From here, I created 2 AD Groups ("sys350-power-user" and "sys350-restricted-user") and added the new users to their respective groups as shown below:

![image](https://github.com/user-attachments/assets/a83b638c-2746-47a9-8e80-39c434e440ad)

![image](https://github.com/user-attachments/assets/0b5c9d08-b5f3-48dd-ae36-44c9ef392576)


* In vCenter, I created a new RBAC VM Folder and created additional VM folders for each new AD User in order to assign new permissions. (*Similar to the screenshot below)

![image](https://github.com/user-attachments/assets/8b0e8976-fb0c-4060-85bb-b743aba7f915)

### Configuring AD User Role Permissions in vCenter via AD Group
> In this guide, I will discuss how to assign vCenter permissions for the "alice" user to be able to access objects in their "RBAC" VM folder.

* To configure user permissions for the "alice" user, I first navigated to vCenter > From here I right-clicked on the "alice" folder > Selected "Add Permission" and configured the settings similar to below (*Here I give users in the michael.local "" group Power User Permissions)

![image](https://github.com/user-attachments/assets/01ced6e5-a5fc-4f49-9d1b-46dd12ec3206)

* From here, the "alice" user should now be able to login to vCenter and access VMs under their named user VM folder. Additionally, this shows that the AD User Permissions were successfully configured in vCenter.

![image](https://github.com/user-attachments/assets/20b2a430-ca89-4c55-92cc-39d3b9c8297e)

* This can also be verified by navigating to the "alice" user folder and checking the "Permissions" Tab. Here we should see that Alice is able to access this folder (as well as the VMs and Folders below it) as they are a part of the "sys350-power-user" AD group.

![image](https://github.com/user-attachments/assets/edf293e0-ee06-4bb8-ade8-60bb7974fb0a)

### Cloning and Modifying an Existing vCenter Role
> In the event that you need to restrict/modify user permissions for an existing vCenter Role, the selected Role can be Cloned in order to create a new Role with the necessary permissions for your environment's needs. 

In this example, I clone and configure the vCenter "VM Console User" Role into a new "Virtual Machine console no power user" Role which has the same permission access - just without the ability for the user to configure VM Power Settings.

* To Clone an Existing vCenter Role, I first navigated to vCenter > Opened the left side menu > Selected "Administration" > Under "Access Control", Selected "Roles"

* Under "Roles" I selected the "Virtual Machine console user" Role and clicked on "Clone" (*As shown below)

![image](https://github.com/user-attachments/assets/5a4485b1-6d4e-46c3-9096-c1c663c7f8d8)

![image](https://github.com/user-attachments/assets/723788f0-077f-4aaa-a23f-434cee17c683)

* From here, I specified a name for the new Cloned Role ("Virtual Machine console no power user") 

* Lastly, I modified the new "Virtual Machine console no power user" Role by clicking "Edit" > Selecting "Virtual Machine" permissions and unchecking the options for the user to Power On/Off, Reset, and Suspend their VM.

![image](https://github.com/user-attachments/assets/e9031332-8087-4ec2-b343-e7d64399bd0d)

* To verify the permission functionality of the new role, I changed the permissions of "sys350-restricted-user" group under the "shared-vms" folder to have the new "Virtual Machine console no power user" Role. After the change, I confirmed that the "bob" user no longer had the ability to manage power settings for VMs under the "shared-vms" folder.

![image](https://github.com/user-attachments/assets/1a480228-853a-4ea5-abd7-5ba64fb23a60)



