## Installing vCenter onto an ESXi Server
> In this milestone, we also look into configuring a new vCenter Server in order to more easily manage our virtual environment through a web console interface.

### Pre-Reqs:
* To install vCenter, we first need a vCenter/VCSA iso installer file as well as valid licenses to install onto our vCenter server once it is fully installed.
  * Once you obtain a VMWare VCSA installer, you can upload it to your ESXi Server's datastore in order to be mounted onto Mgmt01.
  * In this scenario, Mgmt01 will be used to run the installer script which will connect with the local ESXi server to create the new vCenter Server VM
> ****IMPORTANT:** Make sure to change the DNS on Mgmt01 to point towards our AD01 Server, this is needed for the script to be able to locate our ESXi Server as well as to help setup vCenter to work with our local AD Domain at a later point.

### Installing VMWare VCSA/vCenter via the Installer Script (Pt.1 Deploy vCenter Server)
* On Mgmt01, mount the ISO Installer File onto the VM's CD/DVD ROM drive
* Next, verify that the ISO file has successfully mounted to your Linux system 
  * This can be done by running the following command: `cd /media/<user>/VMware\ VCSA/vcsa-ui-installer/lin64`
  * If the ISO file did not mount, you can use this command instead to mount the ISO file to your system: `sudo mount /dev/cdrom /mnt"

![image](https://github.com/user-attachments/assets/79147c1d-8c61-45a4-9ef0-3ce5f8b69edf)

> Screenshot of the VCSA ISO Installer file successfully mounted to the Mgmt01 system

* Following this, we can start the installation by running `./installer` (The Screen should look similar to below)

![image](https://github.com/user-attachments/assets/6add87ac-3163-47b6-b899-69359bfb3b25)

> Screenshot of the VCSA 8.0 Installer Script menu

* From here, I click on "Install" and Configured the following settings:
  * Specified VM Name for the new VCSA Server ("vcenter")

![image](https://github.com/user-attachments/assets/e82bc03f-8bd6-4543-bcd1-318258685bc6)

  * Specified a Deployment Size of "Small" with a Storage Size of "Default"

![image](https://github.com/user-attachments/assets/29773f4e-3032-4a14-bae5-5e6161778a8b)

  * Selected "Datastore1-Super13" as my Datastore with "Thin Disk Mode" Enabled

![image](https://github.com/user-attachments/assets/f3d416a9-488b-44eb-959f-1f164cc3c8b6)

  * Lastly I configured the necessary network settings for my new vCenter VM and clicked on "Finish" to complete the first step process

![image](https://github.com/user-attachments/assets/5b3d14fc-c36a-4e34-abe2-0755bef611ef)

***

From here, we will need to wait ~10-30 minutes for the vCenter server VM to be deployed and installed.

![image](https://github.com/user-attachments/assets/d29c0ecd-4088-4912-8442-e992b6bea835)

* When Stage 1 completes, you should see a screen similar to the snapshot below. Once here, we are ready to move onto Stage 2 of the vCenter Server Installation.

![image](https://github.com/user-attachments/assets/dada86f3-88a2-4d3c-a026-180a313100c1)

> Screenshot of vCenter Server Installation Stage 1 successfully completed

### Installing VMWare VCSA/vCenter (Pt.2 Set Up vCenter Server)
> For this next step, we will be configuring a

* vCenter Server Configuration

(Screenshot)

* Next, create a new SSO Domain similar to the screenshot below (Note: This is the default SSO domain and admin users which can be used to log into vCenter and its web management console.

* When Stage 2 completes, you should see a screen similar to the snapshot below. From here, we can now log into the vCenter Management Web 



## Configuring NTP Servers for both ESXi and AD01

### ESXi NTP Config


### WinSrv2019NTP Config (PowerShell)

On AD01, Open up a new Administrator PowerShell Terminal and run the following commands to setup NTP:
```powershell
# Uses W32tm to check NTP time sync status
w32tm /query /status

# Sets time AnnounceFlags to "5" (Indicates reliable source)
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\services\W32Time\Config" -Name "AnnounceFlags" -Value 5

# Specify Specific NTP Pool Servers to Use (For this install, I'll use "pool.ntp.org")
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\w32time\Parameters" -Name "NtpServer" -Value pool.ntp.org

# Enables NTP Server
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\w32time\TimeProviders\NtpServer" -Name "Enabled" -Value 1

# Restart the Windows Time Service
Restart-Service w32Time

# Resyncs Windows Time Service
w32tm /resync

```

```powershell
### Troubleshooting:
- Ensure that your system can connect to the specified time server pool (ipconfig /flushdns > ping)
- Verify NTP Sync Status using "w32tm /query /status"

# Configure NTP Server Settings via w32tm (use if above doesn't work)
w32tm /config /manualpeerlist:<ntp ip address> /syncfromflags:manual /reliable:yes /update
Restart-Service w32Time
w32tm /resync

```

* A successful Windows NTP Time Sync should look similar to the screenshot below VV

![image](https://github.com/user-attachments/assets/64ffd4cf-f825-4e39-a893-624742a4df3c)

### Additional Resources Here:
* https://docs.vultr.com/how-to-set-the-timezone-and-configure-ntp-on-windows-server
* https://www.ntppool.org/en/use.html
* https://learn.microsoft.com/en-us/answers/questions/194746/the-computer-did-not-resync-because-no-time-data-w
