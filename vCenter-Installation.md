## Task Title
> Mini info blurb here
* Step needed to complete task

(screenshots)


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
