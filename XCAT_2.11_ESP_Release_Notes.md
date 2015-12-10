## New Functions and Changes in Behavior
### New Operating System Support
* RHEL 7.2 LE
  * Diskful / Diskless OS deployment
  * Install CUDA for NVIDIA GPUs
  * Install Drivers and Configure Mellanox Infiniband adapters

* Ubuntu 14.04.03
  * Diskful / Diskless OS deployment
  * Install CUDA for NVIDIA GPUs
  * Install Drivers and Configure Mellanox Infiniband adapters

* Ubuntu 15.10
  * Diskful OS deployment
  * OpenPOWER, x86_64

* PowerKVM 3.1
  * Diskful PowerKVM 3.1 deployment
  * KVM virtual machine management (**Not Available for ESP**)

### New Hardware Support
* IBM Power Systems S822LC support (GCA/GTA)
  * Hardware Discovery / Hardware Control
  * Firmware Update (**Not Available for ESP**, see below for work around)
  * Diskful / Diskless OS deployment for RHEL 7.2 LE
  * Diskful / Diskless OS deployment for Ubuntu 14.04.3
  * PowerKVM 3.1 Diskful 
  * NVIDIA GPU 
  * Mellanox Infiniband adapter
  * HPC kit support

* IBM Power Systems S812LC support
  * Hardware discovery / Hardware control
  * Firmware update (**Not Available for ESP**, see below for work around)
  * Diskful / Diskless OS deployment for RHEL 7.2 LE
  * Diskful / Diskless OS deployment for Ubuntu 14.04.3
  * PowerKVM 3.1 Diskful 

* OpenPOWER Servers
  * NeuCloud OpenPOWER
  * ZoomNet RedPower
  * Basic Hardware Control (rpower, rcons)
  * Diskful OS Deployment (Ubuntu/PowerKVM)

### New Features
* NVIDIA GPU Support for OpenPOWER [[doc](https://xcat-docs.readthedocs.org/en/latest/advanced/gpu/index.html)]
  * Support installing CUDA Toolkit for diskful and diskless systems

* Infiniband Support for OpenPOWER [[doc](https://xcat-docs.readthedocs.org/en/latest/advanced/networks/infiniband/index.html)]
  * Implemented a new OFED install script: ``mlnxofed_ib_install.v2``
  * Support installing Mellanox OFED drivers for diskful and diskless

* xCAT KIT Support for OpenPOWER [[doc](https://xcat-docs.readthedocs.org/en/latest/advanced/kit/index.html)]
  * Support the KIT framework for OpenPOWER Server
  * HPC software stack supported using KIT for OpenPOWER Server 

* Add xCAT Troubleshooting Log
  * Log output of each xCAT command execution in ``/var/log/xcat/commands.log``
  * Add more debug messages for xcatd
  * Add more verbose and debug messages for commands nodeset and makedhcp

* xCAT Log Classification
  * Separate the log xcat from system log to a separated log file ``/var/log/xcat/cluster.log``
  * Support log rotation

* RAID Configuration for Power Server [[doc](https://xcat-docs.readthedocs.org/en/latest/advanced/raid/index.html)]
  * Discover all the RAID devices and disks which can be used to create raid array
  * Add a genesis runcmd ``raidconfig`` to configure the raid array for power server which is based on ``iprconfig``

* Accelerate the genimage process
  * Support to use ``pigz`` to accelerate the process of creating diskless images

* Add ``bmcdiscover`` Command [[manpage](https://xcat-docs.readthedocs.org/en/latest/guides/admin-guides/references/man1/bmcdiscover.1.html)]
  * Discover the BMCs in a specified IP range
  * Support to define the discovered BMC to a xCAT node

* Enhance the xcatdebugmode
  * Output more debug message in the syslog of Management Node
  * Output more debug message in the console of Compute Node
  * Output more debug message for bootloader grub2

## NEW xCAT Documentation

xCAT documentation has been refined and is now hosted at https://xcat-docs.readthedocs.org.  Please use the new documentation and open any issues on GitHub.  The original documentation is still left around on SourceForge as a reference.

## Download Early Ship Program (ESP) Build

* xcat-core 

  - [xcat-core-2.11-snap-ESP.tar.bz2 - RH/SLES](http://xcat.org/files/xcat/xcat-core/2.11.x_Linux/core-snap/xcat-core-2.11-snap-ESP.tar.bz2)
  - [xcat-core-2.11-debs-snap-ESP.tar.bz2 - Ubuntu](http://xcat.org/files/xcat/xcat-core/2.11.x_Ubuntu/core-snap/xcat-core-2.11-debs-snap-ESP.tar.bz2)

* xcat-dep 

  - [xcat-dep-2.11-ESP.tar.bz2 - RH/SLES](http://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.11-ESP.tar.bz2)
  - [xcat-dep-ubuntu-2.11-ESP.tar.bz - Ubuntu](http://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-ubuntu-2.11-ESP.tar.bz)


## Test Environment
#### xCAT dependency package verified with this xCAT release: 

- [xcat-dep-2.11-ESP.tar.bz2 - RH/SLES](http://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.11-ESP.tar.bz2)
- [xcat-dep-ubuntu-2.11-ESP.tar.bz - Ubuntu](http://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-ubuntu-2.11-ESP.tar.bz)

#### Operating Systems which have been verified:

* RHEL 7.2 LE
* Ubuntu 14.04.03

#### Hardware Platform which have been verified:  

* IBM Power Systems S822LC 

## Restrictions and Known Problems

* RHEL 7.2 LE is not yet GA so xCAT does not have the GA ISO identifier to add to ``copycds``.

  **Work around**:  Use the ``-n`` option to specify the name when running ``copycds``: 

   ```
    # copycds -n rhels7.2 <path_to_iso_file>.iso 
   ```

* Firmware Update using xCAT ``rflash`` is not available at this time

  **Work around**: Update the firmware directly using [ipmitool 1.8.15](http://sourceforge.net/projects/ipmitool/)

* [Issue #71](https://github.com/xcat2/xcat-core/issues/71): The package ``util-linux`` cannot be upgraded to latest version in Ubuntu 14.04.3 diskless systems. The root cause is a dependency of this package has been changed. 

  **Work around**: Run the ``apt-get dist-upgrade`` by yourself after doing a ``chroot`` into the ``rootimgdir``.

* [Issue #274](https://github.com/xcat2/xcat-core/issues/274): RHEL 7.2 diskless image cannot be booted up. 
  
  **Work around**: disable (or blacklist) the ``nvidiafb`` driver by adding to the modprobe.blacklist:

   ```
    # chdef <noderange> -p addkcmdline="modprobe.blacklist=nvidiafb"
   ```

* [Issue #236](https://github.com/xcat2/xcat-core/issues/236): The function to set the IP address of the BMC using the ``rspconfig`` for IBM Power System S822LC does not work. 
  
  **Work around**: Recycle the power of the server after the IP address has been changed using the ``rspconfig`` to have the IP take effect.

* [Issue #233](https://github.com/xcat2/xcat-core/issues/233): Output messages from ``rinv`` needs to be supported/corrected

* [Issue #234](https://github.com/xcat2/xcat-core/issues/234): Output messages from ``rvitals`` need to be supported/corrected 

* [Issue #398](https://github.com/xcat2/xcat-core/issues/398): Install OFED fail for diskful compute node.