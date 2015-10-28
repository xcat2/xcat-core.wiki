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
* NVIDIA GPU Support for OpenPower
  * Support to install CUDA toolkit for diskful and diskless systems

* Infiniband Support for OpenPower
  * Implemented a new OFED install script: ``mlnxofed_ib_install.v2``
  * Support to install OFED for diskful and diskless

* xCAT KIT Support for OpenPower
  * Support the KIT framework for OpenPower Server
  * Has HPC software stack supported in KIT for OpenPower Server 

* Add xCAT Troubleshooting Log
  * Log output of each xCAT command execution in "/var/log/xcat/commands.log"
  * Add more debug messages for xcatd
  * Add more verbose and debug messages for commands nodeset and makedhcp

* xCAT Log Classification
  * Separate the log xcat from system log to a separated log file /var/log/xcat/cluster.log
  * Support the log rotation

* RAID Configuration for Power Server
  * Discover all the RAID devices and disks which can be used to create raid array
  * Add a genesis runcmd ``raidconfig`` to configure the raid array for power server which is based on ``iprconfig``

* Accelerate the genimage process
  * Support to use ``pigz`` to accelerate the process of creating diskless images

* Add ``bmcdiscovery`` Command
  * Discover the BMCs in a specified IP range
  * Support to define the discovered BMC to a xCAT node

* Enhance the xcatdebugmode
  * Output more debug message in the syslog of MN
  * Output more debug message in the console of compute node
  * Output more debug message for bootloader grub2

## Test Environment
###xCAT dependency package verified with this xCAT release: 

### Operating Systems which have been verified:


### Hardware Platform which have been verified:  


## Key Bug fixes

## Restrictions and Known Problems

* [Issue #71](https://github.com/xcat2/xcat-core/issues/71): The package ``util-linux`` cannot be upgraded to latest version in Ubuntu 14.04.3 diskless systems. The root cause is a dependency of this package has been changed. **Work around**: Run the ``apt-get dist-upgrade`` by yourself after doing a ``chroot`` into the ``rootimgdir``.