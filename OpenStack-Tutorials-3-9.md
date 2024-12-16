# OpenStack Tutorials
> For this Milestone, we will briefly review each OpenStack component and services using the Official Documentation found on the Ubuntu Website [here](https://ubuntu.com/openstack/tutorials). This can be used as a helpful reference for becoming more familiar with our OpenStack environment as well as better understanding how to configure OpenStack Permissions and Services.

### Overview/Key Terms:
* `OpenStack` - A collection of open source projects configured to work together to provide a public/private cloud environment.
* `Sunbeam` - Automation Tools used to help make OpenStack deployments more easier and accessible to install. (Project managed by the OpenInfra Foundation or OIF).
* `MicroStack` - A lightweight version of OpenStack based on Sunbeam used to smaller-scale cloud environment deployments. Important to note that MicroStack contains only the core services needed for OpenStack to run.

> Note: It can also be useful to add a new alias to replace "openstack" with "microstack.openstack" in order to ensure that the tutorial commands work and are consistent with our MircoStack server environmente. Additional information on setting up this config can be found --> [Here](https://github.com/ItsMmmike/SYS-350/wiki/MicroStack-Installation#installing-microstack-onto-a-ubuntu-server)

## Tutorial 3 - Services
> In this tutorial section, we will be reviewing some key OpenStack Services as well as their functions.

### Listing All MicroStack Services
* To view a list of all services running on your MicroStack Server, run the following command: 

```bash
openstack catalog list
```

![image](https://github.com/user-attachments/assets/3af2ade3-1aef-416d-9f48-8dfcc281354d)

  * Note that each service has 3 open "Endpoints" (internal, admin, public) which is used to allow services to communicate with the following groups or components. 
    * **Internal** - Access for internal services
    * **Admin** - Access for the "admin" project
    * **Public** - Access for various other projects

### Keystone Service
* Based on my understanding, the Keystone is an Identity Service used to login and authenticate domains, projects, and user accounts. 
* To view all users created by Keystone, you can use the following command below:

```bash
openstack user list
``` 

![image](https://github.com/user-attachments/assets/8a8659c4-8aae-4496-a9cc-489457a3824c)

### Glance Service
* The Glance Service is used to manage the catalogue of cloud images that can be used as templates to create new OpenStack Instances.
* To view all images uploaded to Glance, you can use the following command below:

```bash
openstack image list
```

![image](https://github.com/user-attachments/assets/bd06a52d-137d-40b7-8e00-9d2a761e4cf5)

### Neutron Service
* The Neutron Service is used to configure and manage the virtual networks and SDNs (Software Defined Networks) within a given OpenStack Server.
* To view all virtual networks created by Neutron, you can use the following command below:

```bash
openstack network list
```

![image](https://github.com/user-attachments/assets/c252e363-324d-40c4-b09c-01d3b86658d0)


### Nova Service
* In OpenStack, the Nova Service is responsible for managing the compute resources needed to run instances (ex. Schedule Tasks, Create Instances, Remove Instances).
* To view all hypervisors managed by Nova, you can use the following command below:

```bash
openstack hypervisor list
```

![image](https://github.com/user-attachments/assets/689f6b05-d36b-4d88-95ec-94f961ec15ea)


### Cinder Service
* To my understanding, the Cinder Service is used by OpenStack to manage its storage. 
* It is responsible for scheduling, creating, and removing storage volumes on a given OpenStack Server.
* Additionally, it provides an API that allows you manage your OpenStack Storage volumes similar to other SDS (Software Defined Storage) solutions.

## Tutorial 4 - Dashboard
> In this tutorial section, I will be covering basic navigation through the OpenStack dashboard menu as well as how to add a new admin user.
* Step needed to complete task

### Changing Dashboard Theme
* To change the theme of the OpenStack Dashboard, you first need to login to the web console. From here you can select the dropdown for the user account and then you can select a different theme to apply to your dashboard.

![image](https://github.com/user-attachments/assets/89dfb5e8-2878-47b1-b37a-15b236b45c1f)

### Adding a New Admin User
* In order to add a new admin user onto OpenStack, first login to the OpenStack web console. From here, navigate to the left menu tab, then open the drop down for "Identity" > Select "Users" > Then create a new user for the new admin account

![image](https://github.com/user-attachments/assets/71830cf6-9b9e-4a5c-80cc-fbb22d165e60)

* From here, enter in a new Username and Password for the new user account. To ensure that this user has admin privileges, make sure to add this user to the "admin" project with the "admin" role (this makes sure that the user has necessary admin permissions for your OpenStack environment). 

![image](https://github.com/user-attachments/assets/6c302b3d-6af1-479f-87d2-2b3b71645f11)

* When complete select "Create User" to create the new admin user account via the web console. (This new user should now also be able to login to the OpenStack web console/dashboard and have access similar to the default admin user)

![image](https://github.com/user-attachments/assets/1f212957-12e4-482f-987d-bd4ed35eb1ae)

> ^^ Screenshot of me successfully creating a new "test" admin user via my OpenStack web console.

### Project Menu Navigation
* To access a given project, navigate to the OpenStack Dashboard and locate your current project using the drop-down menu located at the top left of the screen. (This shows the name of the current project and give you the option to switch over to working with other projects if available)

![image](https://github.com/user-attachments/assets/0cce7fa3-b5a4-4dad-9b7f-713d43df7268)

* From here, you would be able to use the "Project" menu dropdown of the left hand side of the screen to interact with specific resources/elements for you selected project (this includes API Access, Compute resource management, and Network resource management).

![image](https://github.com/user-attachments/assets/b6cb4418-9b42-4214-ab86-4484db005230)

### Admin Menu Navigation
* The Admin Menu can be found under the left hand tab menu on the OpenStack Dashboard.
* When clicking on the "admin" menu dropdown, you will have access to five sections:
  * **Overview** - Displays metrics on usage between all projects on the server.
  * **Compute** - Allows the admin to access to all global computer resources such as hypervisors
  * **Network** - Provides access to all global network resources on the OpenStack environment which includes RBAC policies.
  * **System** - Allows the admin user to find various info about the system.

![image](https://github.com/user-attachments/assets/bec84f91-ebc8-4b01-87cf-4ec8343e5690)

### Identity Menu Navigation
* The Identity menu can be found under the left hand tab menu on the OpenStack Dashboard. This menu is important as it can allow you to setup users, groups, and permission access for your OpenStack environment.
* When clicking on the "identity" menu dropdown, you will have access to six sections:
  * **Domains** - Allows you to configure domains for your OpenStack environment
  * **Projects** - Menu used to manage/control access to project accounts
  * **Users** - Allows you to view and manage all user accounts within your OpenStack environment
  * **Groups** - Allows you to configure/manage user groups
  * **Roles** -  Allows you to setup up user roles for OpenStack
  * **Application Credentials** - Allows you to create/manage API Token credentials for applications

![image](https://github.com/user-attachments/assets/75773fe5-41f2-4b86-912f-31fe4e36f133)

## Tutorial 5 - Templates
> In this tutorial section, I will be reviewing how to mange images and flavors from within OpenStack.

### OpenStack Images
* To my understanding, Images are templates that are used to create new instances on an OpenStack Server (Similar to templates for creating a new VM).
* In order to upload a new image template to OpenStack, you must first have a valid KVM .img file for your selected OS downloaded onto your system. From here we can upload the image to OpenStack using either the CLI or GUI Methods described below.

```bash
# Command used to upload a new image to OpenStack's Glance Storage Service
openstack image create --disk-format qcow2 --min-disk <int/GB> --min-ram <int/MB> --file <filepath-to-template-.img> --private <name-of-new-image-template>

# Command used to verify successful image upload
openstack image list
```

* To add a new KVM image to Openstack, you can follow the steps below:
  * In the OpenStack Dashboard, navigate to "Admin" > "Compute" > "Images" > then click on "Create Image"

![image](https://github.com/user-attachments/assets/4bbee45b-5372-4bea-a1a8-e53ec3ae48dc)

  * From here, provide the necessary info to upload/create your new image, then click on "Create Image" when complete. (You should now see your new image  appear under your available Images.

![image](https://github.com/user-attachments/assets/6e7933b3-9bb7-483e-ab86-2aa03c82f3f1)

![image](https://github.com/user-attachments/assets/dfbd3a96-f79b-4882-aa4a-d6200cf5a806)

### OpenStack Flavors
* To my understanding, Flavors in OpenStack are used as a template to configure the virtual resources for a new instance during its provisioning process.
* In order to configure a new Flavor via the OpenStack CLI, we can run the commands below:

```bash
# Command used to create a new OpenStack Flavor
openstack flavor create --ram <int/MB> --disk <int/GB> --vcpus <int> <name-of-new-flavor>

# Command used to lists all flavors available on your OpenStack Server
openstack flavor list
```

* To add a new Flavor to OpenStack via the web console, follow the steps below:
  * Navigate to "Admin" > "Compute" > "Flavors" > Click on "Create Flavor"

![image](https://github.com/user-attachments/assets/c946cc6f-8226-468f-849a-3ab479e1cefc)

  * From here, provide the necessary info to create your new Flavor, then click on "Create Flavor" to finalize this process. (Our new Flavor should now appear under available Flavors).

![image](https://github.com/user-attachments/assets/89edd967-c754-427a-ade9-4b7e7029f257)

![image](https://github.com/user-attachments/assets/410021f2-10c0-447a-b13e-d0de0ec2ab40)

## Tutorial 6 - Identities
> In this tutorial section, I will be going over how to configure and interact with various elements of OpenStack's Identity Management such as Domains, Roles, Projects, Users and Groups, as well as Membership and Assignments.

### **Domain Management
> Note: I faced some issues when attempting to setup Domain Management, however the notes below should outline how to create a new OpenStack Domain and Domain User.

```bash
# Command used to create a new OpenStack Domain
openstack domain create --description "<Brief-description-goes-here>" <new-domain-name>

# Command used to list all available Domains on OpenStack
openstack domain list

# Command used to create and assign permissions for a new admin domain user
openstack user create --domain <name-of-new-domain> --password <password-goes-here> admin (<--- Note: Username goes here)
openstack role add --domain <name-of-new-domain> --user-domain <name-of-new-domain> --user admin admin (<--- Note: This is the name of the new "admin" role for this domain)

```

> Notice: Some workarounds are also needed in order to enable multidomain access to work on MicroStack (outlined below)

```bash
# Troubleshooting Notes

# Enabling multidomain support for OpenStack Horizon (user login portal)
## Navigate to "/var/snap/microstack/common/etc/horizon/local_settings.d" --> Use text editor to edit file "*_Snap_Tweaks.py" and add the following line
OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT='TRUE'

# Restart the Horizon Service using Snap
sudo snap restart microstack.horizon-uwsgi

```

* Following the steps from the troubleshooting notes, you should now be able to login to the Dashboard using our new user domain

![image](https://github.com/user-attachments/assets/d52af8ef-f313-4799-a6df-7695f63c1d51)

![image](https://github.com/user-attachments/assets/e8618536-63b3-4c84-94de-e895d9ddae29)


> Note: It is also normal to see errors at the top right of the screen after first login here due to there not being any projects created or assigned to this domain.


### Role Management
* In Openstack, roles are used to manage and assign user permissions to access various resources provided on the cloud environment.

```bash
# Command use to create a new user role
openstack role create <role-name-here>

# Command used to list all available roles
openstack role list

```

### Project Management
* In OpenStack, Projects are used by the system's services to group and isolate various system resources.
* Additionally, a given domain can be assigned multiple different projects in order to better control access to system resources such as volume storage and instance compute.

```bash
# Command used to create a new project for a specified domain
openstack project create --domain <name-of-openstack-domain> <new-name-of-project>

# Command use to list all available projects for the specified domain
openstack project list --domain <name-of-openstack-domain-here>

```

### User and Group Management
* To create a new user for a given domain, you can use the following commands below:

```bash
# Command used to create a new user for the specified domain
openstack user create --domain <openstack-domain-name-goes-here> --password <user-pass-goes-here> <name-of-new-user>

# Command used to list the available users for the specified openstack domain
openstack user list --domain <openstack-domain-name-goes-here>

```

* To create a new user group, you can user the commands below:

```bash
# Command use to create a new group for the specified domain
openstack group create --domain <openstack-domain-name-goes-here> <name-of-new-user-group-here>

# Command used to list the available groups for the specified openstack domain
openstack group list --domain <openstack-domain-name-goes-here>

```

### Membership and Assignment Management
* To add a user to a new group, use the following commands below:

```bash
# Command used to add a new user to the specified domain group
openstack group add user --group-domain <name-of-openstack-domain-here> --user-domain <name-of-openstack-domain-here> <name-of-domain-group-here> <name-of-domain-user-here>

# Command used to add a role to a specified project group
openstack role add --project <name-of-project-here> --group <name-of-group-here> --group-domain <name-of-openstack-domain-here> <name-of-role-here>

```

# Finalize Creation of Admin User for New Domain
* Following the creation of a new Admin User for a given domain, it is recommended to run the following commands to assign necessary project roles and permissions.

```bash
# commands use to assign member and admin roles for a new OpenStack domain admin user
openstack role add --project <project-name-here> --project-domain <domain-name-here> --user <name-of-user-here> --user-domain <domain-name-here> member
openstack role add --project <project-name-here> --project-domain <domain-name-here> --user <name-of-user-here> --user-domain <domain-name-here> admin

```

## Tutorial 7 - Multi-tenancy
> In this tutorial section, I briefly cover how to enable multi-tenancy in OpenStack, Managing Global and tenant resoruces, as well as how to create new Key Pairs.

### Key Notes for this Section
* This tutorial mostly goes over the process of managing a variety of different user accounts that can reside on different OpenStack domains
  * (*refer to the previous section for more info on creating domains + user accounts for domains)
* It is also important to note that some objects/resources are global in openstack such as public instance templates, external netoworks, and roles (ex. "openstack image list" --> shows all images available to your openstack environment).

### Creating a Project Specific Key Pair
* Here we create a new SSH Keypair that will be used in a later demo of an instance provisioning

```bash
# Command used to create a new SSH key pair in Openstack
openstack keypair create --private-key <./name-of-new-key-file.pem> <name-of-new-key-file>

# Command used to list the available openstack SSH keypairs
openstack keypair list
```

## Tutorial 8 - Network
> In this section, we will cover how to view and manage different network resources in OpenStack

### Display Network Topology
* Networking is managed by the OpenStack Neutron Service
* In order to launch instances, the following network resources are required:
  * `Networks` - SDN Virtual Networks that can be created for use by instances
  * `Subnets` - IP Addressing services used to create separate Virtual Networks inside of Openstack
  * `Routers` - Used to connect multiple subnets together inside of OpenStack
  * `Floating IPs` - Mechanism that allows access into a given instance from the External Network via NAT
  * `Security Groups` - Basically Network ACLs used to restrict and limit access to/from a given instance.

* To display the current network topology > Navigate to the OpenStack Web GUI > Select "Project" > "Network> and click on "Network Topology" from the dropdown.

(screenshots)

### Manage OpenStack Networks and Subnets

## Tutorial 9 - Instances
> Mini info blurb here
* Step needed to complete task

(screenshots)