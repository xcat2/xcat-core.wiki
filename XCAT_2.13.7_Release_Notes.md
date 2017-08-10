# 2.13.7 Pre Release Notes (GA Date: 9/22/17)

## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* OpenBMC support (Alpha level code)  
  * manpage/doc of rflash
  * rspconfig to set OpenBMC ip/netmask/gateway/vlan

* performance enhancement
  * investigate and enhance hardware discovery process
  * investigate and enhance xcat command such as nodeset/makedhcp in hierarchical cluster
  * Add log for subroutine that access the Database
  * investigate the performance of bmcdiscover in large cluster

* For hardware discovery
  * add document about the option '--sn' of bmcdiscover
  * enhance bmcdiscover to use BMC MAC address to identify BMC with its host
  * enhance "xcatprobe discovery" tool to do configuration check on specified SN

* The solution to switch Mellanox IB device to Ethernet mode

* xCAT MN migration steps verification

* Cuda 9.0 and MOFED 4.2 Bate verification

* FVT:
  * test cases for hardware discovery
  * test cases for IB+GPU
  * CORAL E2E verification

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.13.7-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Linux/xcat-core/xcat-core-2.13.7-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.13.7-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Ubuntu/xcat-core/xcat-core-2.13.7-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.13.7-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.13.7-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.13.7-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.13.7-ubuntu.tar.bz2) 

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