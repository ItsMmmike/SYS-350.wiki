## Adding Additional Port Group in vCenter
> In this milestone, we need to configure additional port groups for the MGMT and DMZ networks. These subnets will also need to be isolated from one another, therefore we will also be using VLANs to separate network traffic for these networks.
* To configure a new network in our vCenter environment:
  * First navigate over to the Network menu on your ESXi Server
  * Under "Port groups" select "Add port group"
  * From here, specify a new port group name, Unique VLAN ID (other than "0"), and vSwitch
  * Lastly, click "Add" to create your new Port Group Network.

* Repeat this process for any other networks needed for this environment, the completed configuration should look similar to below

![image](https://github.com/user-attachments/assets/ca33b5f9-170d-483a-b898-3653b1493d92)

![image](https://github.com/user-attachments/assets/9be64707-5533-452e-a3be-566e6d753622)
