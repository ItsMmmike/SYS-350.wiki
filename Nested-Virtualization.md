# Nested Virtualization in vCenter
> For this milestone, we learn how to implement nested virtualization on our vCenter environment as well as how to import a VM/Templates using an OVA file.

## Pre-Reqs:
* Before moving forward with the configuration, we must first prepare a couple of things vCenter before implementing our virtual nested environment.
* The following must first be compl

### Configure DNS Entries for the new Nested ESXi Servers
* On the AD01 DNS Server, create new A and PTR records for `nested1`, `nested2`, and `nested3` 
* The completed configuration should look similar to the screenshot below:

(screenshots)