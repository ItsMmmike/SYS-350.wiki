## Adding New Networks to a PFSense Router
> In this milestone lab, we need to add additional network adapters to our PFSense router in order to enable

### Pre-Reqs:
* First make sure that the necessary port groups have been created before continuing with this configuration (
* You will also need a functioning PFSense VM + Desktop Management VM to configure PFSense following the initial configuration

### Adding Additional Network Adapters onto PFSense
* First shutdown your PFSense Router VM
* Edit the VM's hardware settings and add 2 new network adapters
* Assign the network adapters to their respective network port groups as shown below (ensure that each network is connected and remains connected on reboot)


* Lastly reboot your PFSense Router

> **Note: You may need to re-assign Network Interfaces for PFSense. If so, make sure to keep track of the MAC Address for each Network Adapter + Network Bridge Pairs --> Then reconfigure using the PFSense cmd line console

### Configuring Network Interfaces in PFSense Web GUI
* Using your Desktop Management VM, login to your PFSense Router's Web GUI interface then navigate to "Interface" > "Assignments"
* Under “Interface Assignments” Configure your DMZ + MGMT interfaces such that each interface is enabled, is assigned the correct name, and IP
* Make sure to save and apply the config following this
> (*Also keep track of each adapter’s MAC Address - this must match to their corresponding network)

![image](https://github.com/user-attachments/assets/470cd64c-98a2-45d7-95d2-8f43257909ab)
> ^^ Screenshot of the configuration used for my DMZ Network Interface

![image](https://github.com/user-attachments/assets/c5b2fd7b-0236-4cbe-b65c-583abed9c664)
> ^^ Screenshot of the configured network adapters on my PFSense Router
