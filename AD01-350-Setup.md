## Installing WinSrv2019 Standard Eval (Desktop)
> In this milestone, I configure an AD server which will provide ADDS, DNS, and DHCP services for my local vCenter environment.

* First I created a new VM on my ESXi host with the following specs:
  * Name: `AD01-350`
  * 2 CPU
  * 8GB RAM
  * 60GB Storage (Thin Provision)
  * NET-Adapter_1: (VM Network)
  * CD/ROM: "Win_Srv_2019-Installer.iso"

* Select `Windows Server 2019 Standard Evaluation (Desktop Experience)` for installation

![image](https://github.com/user-attachments/assets/b55b353a-316c-4d50-ad14-eb626762c42d)

* Continue selecting the default options for the installation configuration (Agree to the Terms and Conditions, and select storage devices) and then start the installer.

## Sysprepping A Base Snapshot
* On first startup, Press `Ctrl + Shift + F3` to skip Admin Password (useful for sysprepping a clean base image)
* Following this, Navigate to Windows Settings + make sure that the Current windows system is up to date before continuing to the next step
* (Info on how to configure SSH goes here - you also want to ensure that you have key access available if you need it)
* Also take a pre-config snapshot??
* Setting up OpenSSH for windows Server 2019 --> Useful Link [Here](https://techcommunity.microsoft.com/t5/itops-talk-blog/installing-and-configuring-openssh-on-windows-server-2019/ba-p/309540)

* Step needed to complete task

(screenshots)

## Task Title
> Mini info blurb here
* Step needed to complete task

(screenshots)
