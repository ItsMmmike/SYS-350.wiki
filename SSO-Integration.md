## Configuring vCenter AD SSO Integration
> In this milestone, we configure an AD SSO Integration for our vCenter Server in order to be able to setup user permissions for users/groups within the AD Domain. This is useful in enterprise environments as it can allow organizations to have more control how specific users and groups are able to interact with their internal/virtual resources.

### Pre-Reqs:
* Make sure that both AD01 and the vCenter Server are both using the same NTP Server (`pool.ntp.org`) - Important as both servers need to be able to sync with each other within a specific time-frame for this to work
* Ensure that both your AD Domain and vCenter Environments have been set up and are in proper working order (See previous Guide Pages for more info)

### Adding a New AD Identity Source to vCenter:
* In vCenter: Navigate to `Administration` > `Single Sign On` > `Configuration` > Select (), then join your domain to the vCenter enviornment (you will need to use the credentials of a domain admin user)

(screenshots)