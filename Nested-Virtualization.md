# Nested Virtualization in vCenter
> For this milestone, we learn how to implement nested virtualization on our vCenter environment as well as how to import a VM/Templates using an OVA file.

## Pre-Reqs:
* Before moving forward with the configuration, we must first prepare a couple of things vCenter before implementing our virtual nested environment.
* The following must first be compl

### Configure DNS Entries for the new Nested ESXi Servers
* On the AD01 DNS Server, create new A and PTR records for `nested1`, `nested2`, and `nested3` 
* The completed configuration should look similar to the screenshot below:

(screenshots)

### Configuring VM Autostart
> This is useful as it can allow you to queue the boot up of necessary internal infrastructure VMs and services. Additionally, configuring Autostart VMs can help to ensure access to the local virtual environment in the event of a system shutdown or reboot.
* To configure Autostart VMs, log into your ESXi Server > Navigate to "Host" > Select "Manage" > "System" > "Autostart"
* From here, Select a VM to configure autostart and click "Enable"
  * **Make sure to note the order you boot up VMs as some Services may depend/require other services to be up and running to function correctly (ex. FW01)

(Screenshot)
> ^^ Screenshot of my ESXi Server displaying its VM Autostart Configuration

###