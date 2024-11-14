## Installing MicroStack onto a Ubuntu Server
> In this guide page, I cover the basic process for installing MicroStack onto a Ubuntu Based System.
* In order to install MicroStack onto my Super13 Ubuntu System, I used the following commands below:

```bash
# Uses Snap to install MicroStack on a Ubuntu System
sudo snap install microstack --devmode --beta

# Initializes MicroStack networks and databases (Note: Process can take up to ~15-20 min)
sudo microstack init --auto --control

# Useful Alias to add for managing MicroStack environment
echo 'alias openstack="microstack.openstack"' >> ~/.bashrc source ~/.bashrc

```

## Accessing the MicroStack Environment
* After the initial setup completes, we should now be able to access our OpenStack environment by browsing to `http://10.20.20.1/` on the local system
* The OpenStack Web Management Console login page should look similar to below:

![image](https://github.com/user-attachments/assets/b61c9514-ab8c-4b80-afcc-3331f5768409)

### Logging into the OpenStack Web Console
* Once at the Web Console login page, you should be able to log into the interface as the "admin" user.
* In order to determine the default password of the new admin user, run the command below:

```bash
# Retrieves the OpenStack Admin User's Default Creds
sudo snap get microstack config.credentials.keystone-password
```

* Screenshot of me successfully logged into my OpenStack environment and viewing the Web Console's Dashboard

![image](https://github.com/user-attachments/assets/f6bf9dc7-00ef-47bc-8ceb-e183e4b60663)


### Launching a New OpenStack Instance (VM)
> For this section, I will briefly demonstrate how to create and access a new Instance within my OpenStack Server Environment



