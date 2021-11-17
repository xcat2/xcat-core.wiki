# 2.16.3 Release Notes (November 17 2021)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support
 
* RHEL 8.4

* Beta support for Oracle Linux 8.4 and Rocky Linux 8.4

* For complete list of supported operating systems see [xCAT2 Release Information](https://xcat-docs.readthedocs.io/en/latest/overview/xcat2_release.html) and [Compute node support matrix](https://xcat-docs.readthedocs.io/en/latest/advanced/mixed_cluster/support_matrix.html)
 
#### Highlighted Changes

 * Updated xCAT Genesis Base (xCAT-genesis-base-ppc64-2.16.3) to support IBM Power System AC922 servers out of the box and no longer require rebuilding after installation

 * Virtual Machine QEMU-KVM machine type can now be configured via vmothersetting=machine

 * xNBA has been updated to an iPXE 1.21.1 base

 * xCAT Genesis boot for x86_64 updated to no longer use elilo during UEFI boot

 * Improvements to the logic for disabling firewalld during node installation on RHEL 8

 * Improvements to go-xcat to display more accurate information for the "In Repository" packages for rpm based installation

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/


## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.16.3-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.16.x_Linux/xcat-core/xcat-core-2.16.3-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.16.3-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.16.x_Ubuntu/xcat-core/xcat-core-2.16.3-ubuntu.tar.bz2)

* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.16.3-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.16.3-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.16.3-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.16.3-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platforms and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power System AC922      |   RHEL 8.4             |
| IBM Power System AC922      |   RHEL 8.2             |
| IBM Power System AC922      |   RHEL 7.6-Alt         |
| IBM Power System AC922      |   SLES 15.1            |
| IBM Power System AC922      |   Ubuntu 18.04.2       | 
| IBM Power System S822LC     |   RHEL 8.4             |
| IBM Power System S822LC     |   RHEL 8.2             |  
| IBM Power System S822LC     |   RHEL 7.7             |  
| IBM Power System S822LC     |   SLES 12.4            |  
| IBM Power System S822LC     |   Ubuntu 18.04.2       | 
| IBM Power System S822LC     |   Ubuntu 16.04.5       | 
| IBM iDataPlex M4 DX360      |   RHEL 8.4             |
| IBM iDataPlex M4 DX360      |   RHEL 8.2             |
| IBM iDataPlex M4 DX360      |   RHEL 7.6             |
| IBM iDataPlex M4 DX360      |   SLES 15.2            |
| IBM iDataPlex M4 DX360      |   SLES 12.4            |
| IBM iDataPlex M4 DX360      |   Ubuntu 18.04.2       |
| IBM iDataPlex M4 DX360      |   Ubuntu 16.04.6       | 

## Key Issues Resolved

## [Pull Requests](https://github.com/xcat2/xcat-core/pulls?q=is%3Apr+milestone%3A2.16.3+is%3Aclosed) and [Issues](https://github.com/xcat2/xcat-core/issues?q=is%3Aissue+milestone%3A2.16.3+is%3Aclosed) Resolved



## Restrictions and Known Issues
