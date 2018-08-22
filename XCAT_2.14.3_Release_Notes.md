# 2.14.3 Pre Release Notes (GA Target: 8/24/18)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support

* [Ubuntu 18.04 Enhancements](https://github.com/xcat2/xcat2-task-management/issues/231)
* SLES 12.3
    * Verified diskful/diskless provisioning on Power8, Power9, and x86_64 
* RHEL 8.0

#### Highlighted Functions

* xCAT GPG key updated
```
pub   4096R/CA548A47 2018-06-22 [expires: 2037-08-20]
      Key fingerprint = F2A2 306F 7EB3 3463 487F  7B84 6858 3856 CA54 8A47
uid                  xCAT Automatic Signing Key <xcat@cn.ibm.com>
```

* xcat-inventory Enhancement
  * [The Object `diff` function](https://github.com/xcat2/xcat-inventory/pull/89)
  * [Built-in Regular Expression Exporting](https://github.com/xcat2/xcat-inventory/pull/79)
  * [Add "-e" option to pass ENV variables on osimages](https://github.com/xcat2/xcat-inventory/pull/70)
  * [Source Control xCAT CA and Keys](https://github.com/xcat2/xcat-inventory/pull/75)
  * [Compatibility between xCAT version and xcat-inventory Schema version](https://github.com/xcat2/xcat-inventory/pull/71)

* performance issue fix for Large Scale Cluster
  * high CPU utilization when starting xcatd on Service Node [Issue #5505](https://github.com/xcat2/xcat-core/issues/5505)
  * `getopenbmccons` does not work efficiently [Issue #5507](https://github.com/xcat2/xcat-core/issues/5507)
  * `hierarchicalattrs` cause bad performance when querying nodes attributes [Issue #5534](https://github.com/xcat2/xcat-core/issues/5534)
  * skip cumulus discovery if the static dhcp lease of switch already exists [Issue #5528](https://github.com/xcat2/xcat-core/issues/5528)
  * skip switches which have no port connect to switchs and pdus for switch discovering [Issue #5527](https://github.com/xcat2/xcat-core/issues/5527)

* goconserver [v0.3.1](https://github.com/xcat2/goconserver/releases/tag/v0.3.1)
  * [Support console broadcast mode](https://github.com/xcat2/goconserver/pull/45)
  * [Fix the systemd unit file error](https://github.com/xcat2/goconserver/issues/24)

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
| IBM Power System AC922      |   Ubuntu 18.04         |
| IBM Power S822LC for HPC    |   RHEL 7.5             |  
| IBM Power S822LC for HPC    |   Ubuntu 18.04         | 
| IBM Power S822LC for HPC    |   Ubuntu 16.04.1       |  
| IBM Power S822LC for HPC    |   SLES 12 SP3          |
| IBM Power 750               |   RHEL 7.5             |
| IBM Power 750               |   RHEL 6.10            |
| IBM Power 750               |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   RHEL 7.5             |
| iDataPlex M4 DX360          |   Ubuntu 18.04         |
| iDataPlex M4 DX360          |   Ubuntu 16.04.1       | 
| iDataPlex M4 DX360          |   SLES 12 SP3          |

## Key Issues Resolved

## Restrictions and Known Issues

[Issue #5121](https://github.com/xcat2/xcat-core/issues/5121) rspconfig failed to set bmc ip etc in some specific condition
 
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #5057](https://github.com/xcat2/xcat-core/issues/5057) This issue cannot be reproduced, and the work around is : check the bmc state use `rflash <node> -l`, if the target firmware state is `Active(+)`, execute `rpower <node> boot` to reboot the host and let new firmware take effect.

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on