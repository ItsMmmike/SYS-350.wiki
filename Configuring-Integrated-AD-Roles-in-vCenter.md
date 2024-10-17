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


