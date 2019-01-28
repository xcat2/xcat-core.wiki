# 2.14.6 Pre Release Notes (GA Target: 03/29/2019)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support
 
* RHEL 8.0 beta
  * Flat xCAT cluster setup, xCATd on MN, dependencies, packages, scripts: net, osdeploy, ssh, ntp, pkgs installation, syslogs
  * hierarchical cluster, SN setup, scripts: servicenode configuration.
  * use checklist to verify the support issues

* sles15
  * N/A

#### Highlighted Functions

* xcat-core enhancement
  * [containerize xCAT](https://github.com/xcat2/xcat2-task-management/issues/405)
    * [xcat-docker centos image](https://github.com/xcat2/xcat-core/issues/5867)  ==> Done
    * [xcat-docker ubuntu image](https://github.com/xcat2/xcat2-task-management/issues/507) ==> Done
    * [build and test script for the images](https://github.com/xcat2/xcat2-task-management/issues/508)
    * create documents
  * [RH8 beta support](https://github.com/xcat2/xcat2-task-management/issues/369)
    * RH8 MN enablement, RH8 diskful/diskless CN deployment
    * Use the steps below to install xCAT to deploy RH8 CN
```
wget https://raw.githubusercontent.com/xcat2/xcat-core/master/xCAT-server/share/xcat/tools/go-xcat -O - >/tmp/go-xcat

chmod +x /tmp/go-xcat

/tmp/go-xcat \
  --xcat-core=https://xcat.org/files/xcat/xcat-core/devel/Linux/core-snap/core-rpms-rhel8.tar.bz2 \
  --xcat-dep=https://xcat.org/files/xcat/xcat-dep/2.x_Linux/beta/xcat-dep-rhel8-201901240303.tar.bz2 \
  install
```
  * new xcat daemon ==> sprint2
    * [prototype](https://github.com/xcat2/xcat2-task-management/issues/510)
    * [new xcat daemon based on confluent, confluent plan pickup and discussion](https://github.com/xcat2/xcat2-task-management/issues/509)
  * redfish
    * [redfish interface schedule](https://github.com/xcat2/xcat2-task-management/issues/515)
    * the script to do interface checking ===> TODO: discussion

* xcat-inventory enhancement
  * [github backend code refine and merge: conflict + document + issue fix + UT cases](https://github.com/xcat2/xcat2-task-management/issues/494)
  * [xcat-inventory apply prototype?](https://github.com/xcat2/xcat-inventory/issues/165)
  * ~~[new xCAT-inventory UT framework](https://github.com/xcat2/xcat-inventory/issues/114)~~
 
* ~~[Build Service Framework](https://github.com/xcat2/xcat2-task-management/issues/253)~~
  * ~~[set up Jenkins master from scratch](https://github.com/xcat2/xcat2-task-management/issues/321)~~
  * ~~[build xcat-dep in the new build framework](https://github.com/xcat2/xcat2-task-management/issues/332)~~

* HPC-devops
  * ~~[osimage to setup PowerAI environment](https://github.com/xcat2/xcat2-task-management/issues/299)~~
  * ~~[osimage to setup ICP cluster](https://github.com/xcat2/xcat2-task-management/issues/349)~~
  * ~~[osimage to setup DLI 1.2.1 master](https://github.com/xcat2/xcat2-task-management/issues/407)~~
  * build powerAI1.5.4+edi docker image?
  * [OS+epel+conda+pip offline repo??](https://github.com/xcat2/xcat2-task-management/issues/512)

* [create xCAT homepage](https://github.com/xcat2/xcat2-task-management/issues/434)

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.14.6-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Linux/xcat-core/xcat-core-2.14.6-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.14.6-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Ubuntu/xcat-core/xcat-core-2.14.6-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.14.6-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.14.6-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.14.6-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.14.6-ubuntu.tar.bz2) 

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