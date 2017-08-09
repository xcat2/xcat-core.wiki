# 2.13.6 Pre Release Notes (GA Date: 8/11/17)

## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* OpenBMC support (Alpha level code)  
  * rflash (TBD, depended on Firmware team)
  * rsetboot
  * rspconfig ip/netmask/gateway

* WSP EUH support
  * Hardware discovery
  * bmcsetup 

* nodeset performance enhancement(Phase 3)
  * Dispatch request to the specified service nodes

* Boston server verification

* RH7.4 support

* CORAL hardware/switch discovery process
  * the DHCP dynamic range
  * DHCP relay

* network configuration interface:
  * ~~~use confignetwork as the only interface for user~~~
  * ~~~the usage, document...~~~
  * ~~~use confignetwork to config static ip for installnic and secondary nic~~~'
  * niccustomscripts
  * refine xCAT network scripts related document

* xCAT MN migration steps verification

* new xCAT prototype:
  * the framework for copycds
  * the framework for deploying RH on x86 VMs

* [**xcat-deps**] `xcat-genesis-base` package based on Fedora 26 ppc64(Will be GAed on 7/11)

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.13.6-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Linux/xcat-core/xcat-core-2.13.6-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.13.6-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Ubuntu/xcat-core/xcat-core-2.13.6-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.13.6-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.13.6-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.13.6-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.13.6-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power S822LC for HPC    |   RHEL 7.4             |  
| IBM Power S822LC for HPC    |   Ubuntu 14.04.4       | 
| IBM Power S822LC for HPC    |   Ubuntu 16.04.1       | 
| IBM Power S822LC for HPC    |   SLES 12 SP2 [Issue #2322](https://github.com/xcat2/xcat-core/issues/2322)|
| IBM Power 750               |   RHEL 7.4             |
| IBM Power 750               |   RHEL 6.9             |
| IBM Power 750               |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   RHEL 7.4             |
| iDataPlex M4 DX360          |   RHEL 6.9             |
| iDataPlex M4 DX360          |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   Ubuntu 14.04.4       | 
| iDataPlex M4 DX360          |   Ubuntu 16.04.1       |
| iDataPlex M4 DX360          |   SLES 12 SP2 [Issue #2322](https://github.com/xcat2/xcat-core/issues/2322)|

## Key Issues Resolved


## Restrictions and Known Issues 
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on