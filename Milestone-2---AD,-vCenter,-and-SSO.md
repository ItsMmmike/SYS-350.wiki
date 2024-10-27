# Overview
In this Milestone, we learn how to integrate VMware vCenter with our ESXi Servers. VMware vCenter is useful as it can allow users to manage multiple  virtualization hosts (ESXi) from a centralized web interface. Additionally, we learn how to use Windows AD to provide Single Sign On (SSO) logins into our vCenter environments.

## Guide Pages:
* [[Upload WinSrv19 & VCSA ISOs to Datastore]]
* [[AD01-350 Setup]]
* [[vCenter Installation]]
* [[SSO Integration]]

## Reflection:
* Overall, my main takeaway from working on this milestone is to ensure that both your AD + ESXi hosts are using the same NTP Server since vCenter will not properly install if this step is not taken.
* Additionally, a quick reminder to check if DNS is working properly --> Was unable to update vCenter Server due to AD01 not being able to resolve external DNS queries properly for some time.

***
## Deliverables
Deliverable 1 - Screenshot of a successful SSH from Mgmt1 to michael-adm@michael.local@10.0.17.4 showing the Current Logged In User, their Primary AD Groups, and the DNS A Records for my domain's primary zone.

![image](https://github.com/user-attachments/assets/f24d699e-dd75-45cb-ba8d-daa3e93cf1b0)

Deliverable 2 - Description goes here

![{85DE0578-4176-4F71-868C-2E21A099852D}](https://github.com/user-attachments/assets/ea6bf9b0-6d12-4513-9ee9-d3c778b66978)

Deliverable 3 - Description goes here

![{C36EE915-47F4-4256-9B74-5FE206B6D277}](https://github.com/user-attachments/assets/d94e5bf4-ec03-4676-8f6c-7df2410231a2)

