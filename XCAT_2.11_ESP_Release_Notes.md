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
  * OpenPower, x86_64

* PowerKVM 3.1
  * Diskful PowerKVM 3.1 deployment
  * KVM virtual machine management (N/A)

### New Hardware Support
* IBM Power Systems S822LC support (GCA/GTA)
  * Hardware Discovery / Hardware Control
  * Firmware Update (**Not Available for ESP**)
  * Diskful / Diskless OS deployment for RHEL 7.2 LE
  * Diskful / Diskless OS deployment for Ubuntu 14.04.3
  * PowerKVM 3.1 Diskful 
  * NVIDIA GPU 
  * Mellanox Infiniband adapter
  * HPC kit support

* IBM Power Systems S812LC support
  * Hardware discovery / Hardware control
  * Firmware update (**Not Available for ESP**)
  * Diskful / Diskless OS deployment for RHEL 7.2 LE
  * Diskful / Diskless OS deployment for Ubuntu 14.04.3
  * PowerKVM 3.1 Diskful 

* OpenPower Servers
  * NeuCloud OpenPOWER
  * ZoomNet RedPower
  * Basic Hardware Control (rpower, rcons)
  * Diskful OS Deployment (Ubuntu/PowerKVM)

### New Features
* NVIDIA GPU Support for OpenPower [doc](https://xcat-docs.readthedocs.org/en/latest/advanced/gpu/index.html)
  * Support to install CUDA toolkit for diskful and diskless systems

* Infiniband Support for OpenPower [doc](https://xcat-docs.readthedocs.org/en/latest/advanced/networks/infiniband/index.html)
  * Implemented a new OFED install script: ``mlnxofed_ib_install.v2``
  * Support to install OFED for diskful and diskless

* xCAT KIT Support for OpenPower [doc](https://xcat-docs.readthedocs.org/en/latest/advanced/kit/index.html)
  * Support the KIT framework for OpenPower Server
  * Has HPC software stack supported in KIT for OpenPower Server 

* Add xCAT Troubleshooting Log
  * Log output of each xCAT command execution in "/var/log/xcat/commands.log"
  * Add more debug messages for xcatd
  * Add more verbose and debug messages for commands nodeset and makedhcp

* xCAT Log Classification
  * Separate the log xcat from system log to a separated log file /var/log/xcat/cluster.log
  * Support the log rotation

* RAID Configuration for Power Server [doc](https://xcat-docs.readthedocs.org/en/latest/advanced/raid/index.html)
  * Discover all the RAID devices and disks which can be used to create raid array
  * Add a genesis runcmd ``raidconfig`` to configure the raid array for power server which is based on ``iprconfig``

* Accelerate the genimage process
  * Support to use ``pigz`` to accelerate the process of creating diskless images

* Add ``bmcdiscovery`` Command [man page](https://xcat-docs.readthedocs.org/en/latest/guides/admin-guides/references/man1/bmcdiscover.1.html)
  * Discover the BMCs in a specified IP range
  * Support to define the discovered BMC to a xCAT node

* Enhance the xcatdebugmode
  * Output more debug message in the syslog of MN
  * Output more debug message in the console of compute node
  * Output more debug message for bootloader grub2

## New xCAT User Guide
  xCAT Refined the entire document in [New xCAT Doc](https://xcat-docs.readthedocs.org). You are recommended to use this new doc. The original document in Sourceforge can only be a reference.

## Download ESP Build

* xcat-core 

  [xcat-core - RH/SLES](http://xcat.org/files/xcat/xcat-core/devel/Linux/core-snap/xcat-core-2.11-snap-ESP.tar.bz2)

  [xcat-core - Ubuntu](http://xcat.org/files/xcat/xcat-core/devel/Ubuntu/core-snap/xcat-core-2.11-debs-snap-ESP.tar.bz2)

* xcat-dep 

  [xcat-dep - RH/SLES](http://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.11-ESP.tar.bz2)
 
  [xcat-dep - Ubuntu](http://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-ubuntu-2.11-ESP.tar.bz)


## Test Environment
###xCAT dependency package verified with this xCAT release: 
[xcat-dep - RH/SLES](http://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-201510220842.tar.bz2)

[xcat-dep - Ubuntu](http://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-ubuntu-201510220845.tar.bz)

###Operating Systems which have been verified:
* RHELS 7.2

* Ubuntu 14.04.03

###Hardware Platform which have been verified:  
* IBM Power Systems S822LC 

## Restrictions and Known Problems

* Since the rh7.2 has not be released, xCAT cannot predict its iso ID. You must use **-n** when run the copycds command to copy the install repository.
~~~~
    copycds <rh7.2.iso> -n rhels7.2
~~~~

* [Issue #71](https://github.com/xcat2/xcat-core/issues/71): The package ``util-linux`` cannot be upgraded to latest version in Ubuntu 14.04.3 diskless systems. The root cause is a dependency of this package has been changed. **Work around**: Run the ``apt-get dist-upgrade`` by yourself after doing a ``chroot`` into the ``rootimgdir``.

* [Issue #274](https://github.com/xcat2/xcat-core/issues/274): rh7.2 diskless image cannot be booted up. The work around is to disable (or blacklist) the driver "nvidiafb" with the following command:

~~~~
    # chdef c910f05c33 -p addkcmdline="modprobe.blacklist=nvidiafb"
~~~~

* [Issue 236](https://github.com/xcat2/xcat-core/issues/236): The functionality that using **rspconfig** command to set IP address of BMC for S822LC does not work. The work around is to recycle the server after the IP change with **rspconfig** command.

* [Issue 233](https://github.com/xcat2/xcat-core/issues/233) and [Issue 234](https://github.com/xcat2/xcat-core/issues/234): There are some output messages for **rinv** and **rvitals** commands need be corrected.