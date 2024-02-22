I will first install my two Ubuntu VMs. One will be used as the Identity Provider, the other as the Service Provider.

# Prerequisites
* Have a VM orchestrator. I will use VMWare ESXi, version [`DellEMC-ESXi-6.7U3-18828794-A16`](https://dl.dell.com/FOLDER08517367M/1/VMware-VMvisor-Installer-6.7.0.update03-18828794.x86_64-DellEMC_Customized-A16.iso)
* Download an Ubuntu image. I will use [`ubuntu-22.04.3-live-server-amd64.iso`](https://releases.ubuntu.com/22.04.3/ubuntu-22.04.3-live-server-amd64.iso)

# Creating the IdP VM
* Open `VMWare ESXi`
* Open `Virtual Machines`
* Click on `Create / Register VM`
* In `Select creation type`, select `Create a new virtual machine`
* In `Select a name and guest OS`
  * Enter a name for the VM
  * Set `Compatibility` to `ESXi 6.7 U2 virtual machine`
  * Set `Guest OS family` to `Linux`
  * Set `Guest OS version` to `Ubuntu Linux (64-bit)`
* In `Select storage`, choose the appropriate datastore
* In `Customize settings`
  * Set `CPU` to `2`
  * Set `Memory` to `4096` `MB`
  * Set `Hard disk 1` to `10` `GB`
  * Set `Network Adapter 1` to the appropriate network (must have Internet)
  * Set `CD/DVD Drive 1` to `Datastore ISO file`
    * Click on `Upload` 
    * Upload [`ubuntu-22.04.3-live-server-amd64.iso`](https://releases.ubuntu.com/22.04.3/ubuntu-22.04.3-live-server-amd64.iso) in the datastore then select it
* In `Ready to complete`, review the settings then click `Finish`

Your configuration should look similar to [this](https://github.com/Amauryeen/ephec-shibboleth/assets/32741920/5981ef53-d00a-42a0-9d01-e7056615d8cf).

# Installing Ubuntu on the IdP VM
* Power on the newly created VM
* Click on `Console`
* Wait for the VM to boot until you see a configuration screen
* On the welcome page, select `English`
* In `Keyboard configuration`, choose the appropriate keyboard layout
* In `Choose type of install`, select `Ubuntu Server`
* In `Network connections`, connect the VM to the Internet
  * In `Name servers`, use the IP address of the Windows Server
  * In `Search domains`, use `shibboleth.lab`
* Skip `Configure proxy`
* In `Configure Ubuntu archive mirror`, if it returns `This mirror location passed tests.`, then your VM is connected to the Internet
* If `Installer update available` shows, select `Update to the new installer`
* Skip `Guided storage configuration`
* Skip `Storage configuration`
* In `Profile setup`, input a username and password
  * Set `Your servers name` to `idp`
* Skip `Upgrade to Ubuntu Pro`
* In `SSH Setup`, select `Install OpenSSH server`
* Skip `Featured Server Snaps`
* Once everything is installed, select `Reboot Now`
* Update the system
```
sudo apt update
sudo apt upgrade -y
```
* Set a proper hostname
```
sudo hostnamectl set-hostname idp.shibboleth.lab
```

The Identity Provider VM is now ready.

# Creating and installing the SP VM
We will now create the second VM. That new VM will be the Service Provider.

* Do the same steps as `Creating the IdP VM` and `Installing Ubuntu on the IdP VM`
  * Set the server's hostname to `sp.shibboleth.lab`