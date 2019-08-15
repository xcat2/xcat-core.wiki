# 2.15 Pre Release Notes (GA Target: TBD, maybe September 2019)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support
 
* RHEL 8.0
  * Flat xCAT cluster setup, xCATd on MN, dependencies, packages, scripts: net, osdeploy, ssh, ntp, pkgs installation, syslogs
  * hierarchical cluster, SN setup, scripts: servicenode configuration.
  * long term: cuda, mofed

#### Highlighted Functions

* xcat-core enhancement
  * [containerize xCAT](https://github.com/xcat2/xcat2-task-management/issues/405)
  * [RH8 support](https://github.com/xcat2/xcat2-task-management/issues/443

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
| IBM Power System AC922      |   RHEL 8.0         |
| IBM Power System AC922      |   RHEL-Alt 7.6         |
| IBM Power System AC922      |   Ubuntu 18.04.2       | 
| IBM Power S822LC for HPC    |   RHEL 8.0             |  
| IBM Power S822LC for HPC    |   RHEL 7.6             |  
| IBM Power S822LC for HPC    |   Ubuntu 16.04.5       | 
| IBM Power S822LC for HPC    |   Ubuntu 18.04.2       | 
| IBM Power S822LC for HPC    |   SLES 12.3 SP2 [Issue #2322](https://github.com/xcat2/xcat-core/issues/2322)|
| iDataPlex M4 DX360          |   RHEL 8.0             |
| iDataPlex M4 DX360          |   RHEL 7.6             |
| iDataPlex M4 DX360          |   Ubuntu 16.04.5       | 
| iDataPlex M4 DX360          |   Ubuntu 18.04.2       |
| iDataPlex M4 DX360          |   SLES 12.3 SP2 [Issue #2322](https://github.com/xcat2/xcat-core/issues/2322)|

## Key Issues Resolved

## Restrictions and Known Issues

> If deploying RHEL8 compute nodes after upgrading from a previous xCAT installation, the install of RHEL8 may hang and not complete without much reason given back to the user. This is related to the following issues: [#5794](https://github.com/xcat2/xcat-core/issues/5794) [#5798](https://github.com/xcat2/xcat-core/issues/5798) [#6061](https://github.com/xcat2/xcat-core/issues/6061) [#6090](https://github.com/xcat2/xcat-core/issues/6090)

> The root cause of this is `TLSv1` has been deprecated and unsupported in RHEL8. To check if you are hitting the issue `tabdump site | grep xcatsslversion` and see if `TLSv1` is configured. If so, unset it: `chdef -t site xcatsslversion=`.

[Issue #5121](https://github.com/xcat2/xcat-core/issues/5121) rspconfig failed to set bmc ip etc in some specific condition
 
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #5057](https://github.com/xcat2/xcat-core/issues/5057) This issue cannot be reproduced, and the work around is : check the bmc state use `rflash <node> -l`, if the target firmware state is `Active(+)`, execute `rpower <node> boot` to reboot the host and let new firmware take effect.

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on