I will first install my two Ubuntu VMs. One will be used as the Identity Provider, the other as the Service Provider.

# Prerequisites
* Have a VM orchestrator. I will use VMWare ESXi, version [`DellEMC-ESXi-6.7U3-18828794-A16`](https://dl.dell.com/FOLDER08517367M/1/VMware-VMvisor-Installer-6.7.0.update03-18828794.x86_64-DellEMC_Customized-A16.iso)
* Download an Ubuntu image. I will use [`ubuntu-22.04.3-live-server-amd64.iso`](https://releases.ubuntu.com/22.04.3/ubuntu-22.04.3-live-server-amd64.iso)

# Creating the first VM
* Open `VMWare ESXi`
* Open `Virtual Machines`
* Click on `Create / Register VM`
* In `Select creation type`, choose `Create a new virtual machine`
* In `Select a name and guest OS`
  * Enter a name for the VM
  * In `Compatibility`, choose `ESXi 6.7 U2 virtual machine`
  * In `Guest OS family`, choose `Linux`
  * In `Guest OS version`, choose `Ubuntu Linux (64-bit)`
* In `Select storage`, choose the appropriate datastore