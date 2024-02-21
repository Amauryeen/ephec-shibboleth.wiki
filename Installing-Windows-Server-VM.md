.

# Prerequisites
* Have a VM orchestrator. I will use VMWare ESXi, version [`DellEMC-ESXi-6.7U3-18828794-A16`](https://dl.dell.com/FOLDER08517367M/1/VMware-VMvisor-Installer-6.7.0.update03-18828794.x86_64-DellEMC_Customized-A16.iso)
* Download a Windows Server image. I will use [`SERVER_EVAL_x64FRE_en-us.iso`](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US)

# Creating the first VM
* Open `VMWare ESXi`
* Open `Virtual Machines`
* Click on `Create / Register VM`
* In `Select creation type`, select `Create a new virtual machine`
* In `Select a name and guest OS`
  * Enter a name for the VM
  * Set `Compatibility` to `ESXi 6.7 U2 virtual machine`
  * Set `Guest OS family` to `Windows`
  * Set `Guest OS version` to `Microsoft Windows Server 2016 or later (64-bit)`
* In `Select storage`, choose the appropriate datastore
* In `Customize settings`
  * Set `CPU` to `2`
  * Set `Memory` to `2048` `MB`
  * Set `Hard disk 1` to `40` `GB`
  * Set `Network Adapter 1` to the appropriate network (must have Internet)
  * Set `CD/DVD Drive 1` to `Datastore ISO file`
    * Click on `Upload` 
    * Upload [`SERVER_EVAL_x64FRE_en-us.iso`](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US) in the datastore then select it
* In `Ready to complete`, review the settings then click `Finish`

Your configuration should look similar to [this](https://github.com/Amauryeen/ephec-shibboleth/assets/32741920/fe1e09ab-bdfd-47b9-be17-b59b56b518bb).

# Installing Windows Server
* Power on the newly created VM
* Click on `Console`
* Wait for the VM to boot until you see a configuration screen