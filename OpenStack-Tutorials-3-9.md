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
> Mini info blurb here
* Step needed to complete task

(screenshots)

## Tutorial 5 - Templates
> Mini info blurb here
* Step needed to complete task

(screenshots)

## Tutorial 6 - Identities
> Mini info blurb here
* Step needed to complete task

(screenshots)

## Tutorial 7 - Multi-tenancy
> Mini info blurb here
* Step needed to complete task

(screenshots)

## Tutorial 8 - Network
> Mini info blurb here
* Step needed to complete task

(screenshots)

## Tutorial 9 - Instances
> Mini info blurb here
* Step needed to complete task

(screenshots)