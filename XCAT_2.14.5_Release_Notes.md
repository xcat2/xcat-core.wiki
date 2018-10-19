# 2.14.5 Pre Release Notes (GA Target: 12/14/18)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support
 
* RHEL 8.0 beta(2018-11-06 Beta)
* RHEL7.6(10/8 RC, 10/30 GA)
* ubuntu18.04.1
* sles15 

#### Highlighted Functions

* performance issue fix:
  * [petitboot disjoint mode does not work during the service node booting](https://github.com/xcat2/xcat-core/issues/5536)
  * [Restarting xcatd service on Service Node don't regenerate initrds](https://github.com/xcat2/xcat-core/issues/5561)

* xcat-inventory Enhancement
  * [`xcat-inventory diff` enhancement](https://github.com/xcat2/xcat-inventory/issues/92)
  * [investigate xcat-inventory integration with git](https://github.com/xcat2/xcat-inventory/issues/94)
  * [print human readable error message of inventory validation during import](https://github.com/xcat2/xcat-inventory/issues/91)
  * [prototype of xcat-inventory support on IaC](https://github.com/xcat2/xcat-inventory/issues/95)


* [Build Service Framework](https://github.com/xcat2/xcat2-task-management/issues/253)
  * [investigate to support other operations by build_xcat scripts](https://github.com/xcat2/xcat2-task-management/issues/259)
    * [x] multiple user
    * [ ] del, list...
  * [Move xcat daily build to xcat-build framework](https://github.com/xcat2/xcat2-task-management/issues/277)

* [Shared-data based xCAT MN HA automate cases](https://github.com/xcat2/xcat2-task-management/issues/249)

* [pickup user scenario in xcat-cluster repo](https://github.com/xcat2/xcat2-task-management/issues/262)

* xcat cluster setup:
  * image copy, mv, delete???

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.14.3-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Linux/xcat-core/xcat-core-2.14.3-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.14.3-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Ubuntu/xcat-core/xcat-core-2.14.3-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.14.3-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.14.3-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.14.3-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.14.3-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power System AC922      |   RHEL-Alt 7.5         |
| IBM Power S822LC for HPC    |   RHEL 7.5             |  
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

[Issue #5121](https://github.com/xcat2/xcat-core/issues/5121) rspconfig failed to set bmc ip etc in some specific condition
 
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #5057](https://github.com/xcat2/xcat-core/issues/5057) This issue cannot be reproduced, and the work around is : check the bmc state use `rflash <node> -l`, if the target firmware state is `Active(+)`, execute `rpower <node> boot` to reboot the host and let new firmware take effect.

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on