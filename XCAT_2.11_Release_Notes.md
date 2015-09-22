## New Functions and Changes in Behavior
### New OS Support
* RHEL 7.2
  * Diskful / Diskless OS deployment
  * Install CUDA for NVidia GPU
  * Install driver and do config for Mellanox Infiniband adapter

* Ubuntu 14.04.03 diskless/diskful
  * Diskful / Diskless OS deployment
  * Nvidia GPU / Mellanox IB support

* PowerKVM 3.1
  * Diskful PowerKVM 3.1 deployment
  * KVM virtual machine management

### New Hardware Support
* Firestone support (GCA, GTA)
  * Hardware Discovery / Hardware Control
  * Firmware Update (?)
  * Diskful / Diskless OS deployment for RHEL 7.2
  * Diskful / Diskless OS deployment for Ubuntu 14.04.3
  * PowerKVM 3.1 Diskful 
  * NVidia GPU 
  * Mellanox Infiniband adapter
  * HPC kit support

* Habanero support
  * Hardware discovery / Hardware control
  * Firmware update (?)
  * Diskful / Diskless OS deployment for RHEL 7.2
  * Diskful / Diskless OS deployment for Ubuntu 14.04.3
  * PowerKVM 3.1 Diskful 

* Add xCAT Troubleshooting Log
  * Log output of each xcat command execution in "/var/log/xcat/commands.log"
  * Add more debug messages for xcatd
  * Add more verbose and debug messages for commands nodeset and makedhcp

* xCAT Log Classification
  * Separate the log xcat from system log to a separated log file 	/var/log/xcat/cluster.log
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
