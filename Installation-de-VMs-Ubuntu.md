Nous allons installer une VM Ubuntu Server et la dupliquer. L'une servira pour accueillir l'Identity Provider, l'autre servira pour le Service Provider.

# Prérequis
* Disposer d'un orchestrateur de VMs. Ce guide se servira de VMWare ESXi, version [`DellEMC-ESXi-6.7U3-18828794-A16`](https://dl.dell.com/FOLDER08517367M/1/VMware-VMvisor-Installer-6.7.0.update03-18828794.x86_64-DellEMC_Customized-A16.iso)
* Télécharger une image de Ubuntu Server. Ce guide utilisera l'image [`ubuntu-22.04.3-live-server-amd64.iso`](https://releases.ubuntu.com/22.04.3/ubuntu-22.04.3-live-server-amd64.iso)

# Création de la VM
* Ouvrir `VMWare ESXi`
* Ouvrir `Virtual Machines`
* Cliquer sur `Create / Register VM`
* Dans `Select creation type`, choisir `Create a new virtual machine`
* Dans `Select a name and guest OS`
  * Entrer un nom pour la VM
  * Dans `Compatibility`, choisir `ESXi 6.7 U2 virtual machine`
  * Dans `Guest OS family`, choisir `Linux`
  * Dans `Guest OS version`, choisir `Ubuntu Linux (64-bit)`
* Dans `Select storage`, choisir le bon Datastore
