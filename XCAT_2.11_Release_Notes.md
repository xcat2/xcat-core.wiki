## New Functions and Changes in Behavior
### New OS Support
* RHEL 7.2 LE
  * Diskful / Diskless OS deployment
  * Install CUDA for NVidia GPU
  * Install driver and do config for Mellanox Infiniband adapter

* Ubuntu 14.04.03 diskless/diskful
  * Diskful / Diskless OS deployment
  * Nvidia GPU / Mellanox IB support

* PowerKVM 3.1
  * Diskful PowerKVM 3.1 deployment
  * KVM virtual machine management (N/A)

### New Hardware Support
* Firestone support (GCA, GTA)
  * Hardware Discovery / Hardware Control
  * Firmware Update (N/A)
  * Diskful / Diskless OS deployment for RHEL 7.2
  * Diskful / Diskless OS deployment for Ubuntu 14.04.3
  * PowerKVM 3.1 Diskful 
  * NVidia GPU 
  * Mellanox Infiniband adapter
  * HPC kit support

* Habanero support
  * Hardware discovery / Hardware control
  * Firmware update (N/A)
  * Diskful / Diskless OS deployment for RHEL 7.2
  * Diskful / Diskless OS deployment for Ubuntu 14.04.3
  * PowerKVM 3.1 Diskful 

* OpenPower Servers
  * NeuCloud OpenPOWER
  * ZoomNet RedPower
  * Basic Hardware Control (rpower, rcons)
  * Diskful OS Deployment (Ubuntu/PowerKVM)

### New Features
* Nvidia GPU Support for OpenPower
  * Support to install CUDA for diskful and diskless

* Infiniband Support for OpenPower
  * Implemented a new OFED install script mlnxofed_ib_install.v2
  * Support to install OFED for diskful and diskless

* xCAT KIT Support for OpenPower
  * Support the KIT framework for OpenPower Server
  * Has HPC software stack supported in KIT for OpenPower Server 

* Add xCAT Troubleshooting Log
  * Log output of each xcat command execution in "/var/log/xcat/commands.log"
  * Add more debug messages for xcatd
  * Add more verbose and debug messages for commands nodeset and makedhcp

* xCAT Log Classification
  * Separate the log xcat from system log to a separated log file /var/log/xcat/cluster.log
  * Support the log rotation

* RAID Configuration for Power Server
  * Discover all the RAID devices and disks which can be used to create raid array
  * Add a genesis runcmd ‘raidconfig’ to configure the raid array for power server which bases on the ‘iprconfig’

* Accelerate the genimage Command
  Support to use 'pigz' to accelerate the process to perform genimage command

* Add bmcdiscovery Command
  * Discover the BMCs in a specified ip range
  * Support to define the discovered BMC to a xcat node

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

* Issue #71: The package util-linux cannot be upgraded to latest version in Ubuntu 14.04.3 diskless system. The root cause was the dependency of this package has been changed. Work around: Run the 'apt-get dist-upgrade' by yourself after chroot to the rootimage.