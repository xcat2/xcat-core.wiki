# 2.14.1 Pre Release Notes (GA Target: 6/1/18)

## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* [xcat-inventory osimage enhance](https://github.com/xcat2/xcat-inventory/pull/28):
  * Option `-t|--type <type1,type2...>` supporting comma delimited types
  * Option `-f <file_name>` supporting dump inventory data to a file
  * Option '-d <directory>' supporting import/export inventory data from/to a directory

* [shared-data based xCAT MN HA](https://github.com/xcat2/xcat-core/issues/5170)

* [osimage and "syncfiles" support for cumulus switch](https://github.com/xcat2/xcat2-task-management/issues/59)

* openbmc support enhancement:
  * [rinv enhancement for specified options](https://github.com/xcat2/xcat-core/issues/5158)
  * [rflash operation cause 100% CPU used](https://github.com/xcat2/xcat-core/issues/5176)

* hardware discovery enhancement:
  * [node discovery failed due to large findme request package](https://github.com/xcat2/xcat-core/issues/5177)
  * [ondiscover loop and error log in cluster.log](https://github.com/xcat2/xcat-core/issues/5098)

* xcatprobe enhancement:
  * [xcatmn to check tuning parameters](https://github.com/xcat2/xcat2-task-management/issues/62)
  * [xcat log configuration checking](https://github.com/xcat2/xcat-core/issues/5131)

* [etcd investigate and integrate with gocons](https://github.com/xcat2/xcat2-task-management/issues/51)

* [xCAT integrate with Ansible](https://github.com/xcat2/xcat2-task-management/issues/55)

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.14.0-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Linux/xcat-core/xcat-core-2.14.0-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.14.0-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Ubuntu/xcat-core/xcat-core-2.14.0-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.14.0-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.14.0-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.14.0-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.14.0-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power System AC922    |   [RHEL 7.5 for Power Little Endian (POWER9)](https://www.redhat.com/en/blog/red-hat-launches-support-latest-ibm-hardware-red-hat-enterprise-linux) |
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