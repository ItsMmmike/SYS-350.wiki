## Installing VSCode + Pyvmomi on Debian/Ubuntu
> In order to start working on this Milestone project, we first need to install the necessary tools and software to begin developing our automation scripts. (Mgmt01)
* To install Pyvmomi on a Debian/Ubuntu based system, we can use the following command:

```bash
sudo apt update
sudo apt install python3-pip
# Install as logged in user
pip3 install wheel
pip3 install pyvmomi
pip3 install pyvim
```

* VSCode can be installed with the command below:

```bash
sudo snap install code --classic
```

![{2FAEFB21-2824-484F-A1B5-57158B2B2C0C}](https://github.com/user-attachments/assets/479aae5d-f689-4f35-be24-6ea4945e54c5)

## Installing Git + Cloning Base Repo for Milestone
> I've also made a clone my SYS-350 course repo onto the Mgmt01 VM in order to store and upload my Pyvmomi scripts onto GitHub later

* In order to clone a repo from GitHub, we first need to install git:

```bash
# Installs Git on Debian/Ubuntu
sudo apt update
sudo apt install git
```

* From here, I used `git clone <Link-To-GitHub-Repo>` in order to clone my course repo locally onto my Mgmt01 VM.

![{140E63BA-91FE-4072-A865-FC9FA0D2071F}](https://github.com/user-attachments/assets/e31ac609-6b90-49bc-ae78-5b2dd765639d)

## Syncing GitHub Repo onto VSCode
> This is useful in the event that you need to push/pull project files to your GitHub Repo while working in the VSCode environment.

To get this working, we need to run the following commands to configure the user information that will be used to log into GitHub as well as accessing our Repo.

```bash
# Run this in a Linux terminal
git config --global user.name <username-goes-here>
git config --global user.email <email-goes-here>
```

* From here, open VSCode's File Explorer and open your cloned GitHub Repo Directory
* To do this, navigate to the left panel, click on "Source Control" and click on "sync" to update to the latest version of your GitHub Repo
* Lastly, we should now be able to make commit, push, and pull requests from Mgmt01 to our GitHub Repo
