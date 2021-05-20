# 2.16.2 Pre Release Notes (GA Target: May 2021)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support
 
* RHEL 8.3 
* Beta support for SLES 12.4, SLES 15.1 (ppc64le), SLES 15.2 (x86_64)
* Alpha support for Oracle Linux 8.3 and 7.9
  * Basic diskfull and diskless provisioning is functional

* For complete list of supported operating systems see [xCAT2 Release Information](https://xcat-docs.readthedocs.io/en/latest/overview/xcat2_release.html) and [Compute node support matrix](https://xcat-docs.readthedocs.io/en/latest/advanced/mixed_cluster/support_matrix.html)
 
#### Highlighted Changes
  * xNBA has been updated to an iPXE 1.20.1 base
  * Missing file elilo-x86.efi has been added to elilo-xcat-3.14-6_all.deb

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.16.2-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/devel/Linux/core-snap)
  - Ubuntu    - [xcat-core-2.16.2-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/devel/Ubuntu/core-snap)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.16.2-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.16.2-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.16.2-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.16.2-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platforms and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power System AC922      |   RHEL 8.3             |
| IBM Power System AC922      |   RHEL 8.2             |
| IBM Power System AC922      |   RHEL 7.6-Alt         |
| IBM Power System AC922      |   SLES 15.1            |
| IBM Power System AC922      |   Ubuntu 18.04.2       | 
| IBM Power System S822LC     |   RHEL 8.3             |  
| IBM Power System S822LC     |   RHEL 8.2             |  
| IBM Power System S822LC     |   RHEL 7.7             |  
| IBM Power System S822LC     |   SLES 12.4            |  
| IBM Power System S822LC     |   Ubuntu 18.04.2       | 
| IBM Power System S822LC     |   Ubuntu 16.04.5       | 
| IBM iDataPlex M4 DX360      |   RHEL 8.3             |
| IBM iDataPlex M4 DX360      |   RHEL 8.2             |
| IBM iDataPlex M4 DX360      |   RHEL 7.6             |
| IBM iDataPlex M4 DX360      |   SLES 15.2            |
| IBM iDataPlex M4 DX360      |   SLES 12.4            |
| IBM iDataPlex M4 DX360      |   Ubuntu 18.04.2       |
| IBM iDataPlex M4 DX360      |   Ubuntu 16.04.6       | 

## [Pull Requests](https://github.com/xcat2/xcat-core/pulls?q=is%3Apr+milestone%3A2.16.2+is%3Aclosed) and [Issues](https://github.com/xcat2/xcat-core/issues?q=is%3Aissue+milestone%3A2.16.2+is%3Aclosed) Resolved

## Restrictions and Known Issues
