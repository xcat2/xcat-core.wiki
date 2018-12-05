# 2.14.5 Pre Release Notes (GA Target: 12/07/18)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support
 
* RHEL 8.0 beta(2018-11-06 Beta)
* RHEL7.6(10/8 RC, 10/30 GA)
* sles15 

#### Highlighted Functions

* performance issue fix:
  * [Restarting xcatd service on Service Node don't regenerate initrds](https://github.com/xcat2/xcat-core/issues/5561)

* xcat-core enhancement:
  * [syslog tag refine](https://github.com/xcat2/xcat2-task-management/issues/335)
  * [refine logs for updatenode and deployment](https://github.com/xcat2/xcat2-task-management/issues/336)
  * [localdisk support GPT partition](https://github.com/xcat2/xcat-core/issues/5709)
  * [Add site:key=httpport to scripts](https://github.com/xcat2/xcat-core/issues/2629)(restriction: [VMs/LPARs on Power using bootloader grub2 can not support specified httpport](https://github.com/xcat2/xcat-core/issues/5869))

* xcat-inventory Enhancement
  * key bug fixing 
    * [Issue_139](https://github.com/xcat2/xcat-inventory/issues/139) 
    * [Issue_85](https://github.com/xcat2/xcat-inventory/issues/85)
  * multiple key
    * [store passwd table](https://github.com/xcat2/xcat-inventory/issues/86)
    * [switch table export](https://github.com/xcat2/xcat-inventory/issues/140)
  * [support yaml files for environment variables](https://github.com/xcat2/xcat-inventory/issues/149)
  * [new xCAT-inventory UT framework](https://github.com/xcat2/xcat-inventory/issues/114)
 

* [Build Service Framework](https://github.com/xcat2/xcat2-task-management/issues/253)
  * [set up Jenkins master from scratch](https://github.com/xcat2/xcat2-task-management/issues/321)
  * [build xcat-dep in the new build framework](https://github.com/xcat2/xcat2-task-management/issues/332)

* HPC-devops
  * [osimage to setup PowerAI environment](https://github.com/xcat2/xcat2-task-management/issues/299)
  * [osimage to setup ICP cluster](https://github.com/xcat2/xcat2-task-management/issues/349)
  * [osimage to setup DLI 1.2.1 master](https://github.com/xcat2/xcat2-task-management/issues/407)

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.14.5-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Linux/xcat-core/xcat-core-2.14.5-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.14.5-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Ubuntu/xcat-core/xcat-core-2.14.5-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.14.5-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.14.5-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.14.5-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.14.5-ubuntu.tar.bz2) 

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