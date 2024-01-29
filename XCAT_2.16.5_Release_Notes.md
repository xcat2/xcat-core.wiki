# 2.16.5 Release Notes (March 8, 2023)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support

* RHEL 8.6

* Beta support for SLES12 SP5, SLES15 SP4, Oracle Linux 8.5, Rocky Linux 8.5 and Alma Linux 8.6

* Alpha support for RHEL 9.0. See: [RHEL 9 support](https://github.com/xcat2/xcat-core/issues/7416)

* For complete list of supported operating systems see [xCAT2 Release Information](https://xcat-docs.readthedocs.io/en/latest/overview/xcat2_release.html) and [Compute node support matrix](https://xcat-docs.readthedocs.io/en/latest/advanced/mixed_cluster/support_matrix.html)
 
#### Highlighted Changes

* Support for AppStream Modules on RHEL8

* Documentation and test case improvements

* Add force option to update_mlnx_adapter_firmware script

* Changed KVM virtual machine default audio support from ac97 to ich6

* mknb: Correctly specify initrd file when generating netboot configs

* Improve packimage time zone handling when osimage does not contain an exlist

* Enable go-xcat to insall xCAT on Alma Linux

## Security Advisory

* xCAT 2.16.5 contains the fix for [CVE-2023-27486 Insufficient authorization validation between zones when xCAT zones are enabled](https://github.com/xcat2/xcat-core/security/advisories/GHSA-hpxg-7428-6jvv) 

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.16.5-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.16.x_Linux/xcat-core/xcat-core-2.16.5-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.16.5-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.16.x_Ubuntu/xcat-core/xcat-core-2.16.5-ubuntu.tar.bz2)

* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.16.5-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.16.5-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.16.5-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.16.5-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platforms and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power System AC922      |   RHEL 8.6             |
| IBM Power System AC922      |   RHEL 8.4             |
| IBM Power System AC922      |   RHEL 7.6-Alt         |
| IBM Power System AC922      |   SLES 15.1            |
| IBM Power System AC922      |   Ubuntu 18.04.2       |
| IBM Power System S822LC     |   RHEL 8.6             |
| IBM Power System S822LC     |   RHEL 8.4             | 
| IBM Power System S822LC     |   RHEL 7.7             |  
| IBM Power System S822LC     |   SLES 12.4            |  
| IBM Power System S822LC     |   Ubuntu 18.04.2       | 
| IBM Power System S822LC     |   Ubuntu 16.04.5       |
| IBM iDataPlex M4 DX360      |   RHEL 8.6             | 
| IBM iDataPlex M4 DX360      |   RHEL 8.4             |
| IBM iDataPlex M4 DX360      |   RHEL 7.6             |
| IBM iDataPlex M4 DX360      |   SLES 15.4            |
| IBM iDataPlex M4 DX360      |   SLES 12.5            |
| IBM iDataPlex M4 DX360      |   Ubuntu 18.04.2       |
| IBM iDataPlex M4 DX360      |   Ubuntu 16.04.6       | 

## Key Issues Resolved

## [Pull Requests](https://github.com/xcat2/xcat-core/pulls?q=is%3Apr+milestone%3A2.16.5+is%3Aclosed) and [Issues](https://github.com/xcat2/xcat-core/issues?q=is%3Aissue+milestone%3A2.16.5+is%3Aclosed) Resolved



## Restrictions and Known Issues
