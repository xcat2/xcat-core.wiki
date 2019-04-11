## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* xcat-core enhancement
  * [Add --noupdateinitrd option to rinstall to don't regenerate initrd](https://github.com/xcat2/xcat-core/issues/5497)
  * [syslog tag refine](https://github.com/xcat2/xcat2-task-management/issues/335)
  * [refine logs for updatenode and deployment](https://github.com/xcat2/xcat2-task-management/issues/336)
  * [localdisk support GPT partition](https://github.com/xcat2/xcat-core/issues/5709)
  * [Add site:key=httpport to scripts](https://github.com/xcat2/xcat-core/issues/2629) restriction: [Ubuntu can not support specified httpport on **Power LPARs/VMs**](https://github.com/xcat2/xcat-core/issues/5869)

* xcat-inventory Enhancement [v0.1.6](https://github.com/xcat2/xcat-inventory/releases/tag/v0.1.6)
  * multiple key
    * [store passwd table](https://github.com/xcat2/xcat-inventory/issues/86)
    * [switch table export](https://github.com/xcat2/xcat-inventory/issues/140)
  * [support yaml files for environment variables](https://github.com/xcat2/xcat-inventory/issues/149)

* goconserver [v0.3.2](https://github.com/xcat2/goconserver/releases/tag/v0.3.2)
  * [goconserver need to be restart after upgraded](https://github.com/xcat2/goconserver/issues/49)
  * [goconserver missing `\n` at the end of the logged messages](https://github.com/xcat2/goconserver/issues/52)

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
| IBM Power System AC922      |   RHEL-Alt 7.6         |
| IBM Power S822LC for HPC    |   RHEL 7.6             |  
| IBM Power S822LC for HPC    |   Ubuntu 16.04.5       | 
| IBM Power S822LC for HPC    |   Ubuntu 18.04.1       | 
| IBM Power S822LC for HPC    |   SLES 12 SP3          |
| IBM Power 750               |   RHEL 7.6             |
| IBM Power 750               |   RHEL 6.10            |
| IBM Power 750               |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   RHEL 7.6             |
| iDataPlex M4 DX360          |   SLES 12 SP3          |
| iDataPlex M4 DX360          |   Ubuntu 16.04.5       | 
| iDataPlex M4 DX360          |   Ubuntu 18.04.1       |


## Key Issues Resolved
[Issue #5785](https://github.com/xcat2/xcat-core/issues/5785) Cumulus Switches get wrong master for static management IP address configuration

[Issue #5761](https://github.com/xcat2/xcat-core/issues/5761) lsdef -l -t group hang with 100% CPU in large size cluster

[Issue #5755](https://github.com/xcat2/xcat-core/issues/5755) synclist: EXECUTE{ALWAYS} ignore noderange

[Issue #5740](https://github.com/xcat2/xcat-core/issues/5740) Installing `xCAT-genesis-base` will remove files provided by `xCAT-genesis-scripts`

[Issue #5734](https://github.com/xcat2/xcat-core/issues/5734) nodeset failed to put vmlinuz into correct location for ubuntu16.04.5 x86

[Issue #5721](https://github.com/xcat2/xcat-core/issues/5721) xCAT-client rpm seems to depend on xCAT-server

[Issue #5712](https://github.com/xcat2/xcat-core/issues/5712) Kdump can not work correctly in rhels7.6 and rhels7.6-alt

[Issue #5644](https://github.com/xcat2/xcat-core/issues/5644) ./otherpkgs: line 931: /usr/bin/logger: Argument list too long

[Issue #5564](https://github.com/xcat2/xcat-core/issues/5564) restart goconserver after yum update to prevent > Unknown lvalue ‘After’ in section ‘Service’

[Issue #5497](https://github.com/xcat2/xcat-core/issues/5497) add rinstall option to skip rebuilding initrd when osdistroupdate/netdrivers is used

[Issue #5209](https://github.com/xcat2/xcat-core/issues/5209) Unable to find pxelinux.0 when attempting to use nodeset

## Restrictions and Known Issues

[Issue #5905](https://github.com/xcat2/xcat-core/issues/5905) makedhcp -n cannot generate right URL in dhcpd.conf file: [the patch](https://github.com/xcat2/xcat-core/issues/5905#issuecomment-448165125)

[Issue #5121](https://github.com/xcat2/xcat-core/issues/5121) rspconfig failed to set bmc ip etc in some specific condition
 
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #5057](https://github.com/xcat2/xcat-core/issues/5057) This issue cannot be reproduced, and the work around is : check the bmc state use `rflash <node> -l`, if the target firmware state is `Active(+)`, execute `rpower <node> boot` to reboot the host and let new firmware take effect.

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on