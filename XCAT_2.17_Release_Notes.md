# 2.17 Release Notes (November 13, 2024)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support

* RHEL/Alma/Rocky 9.4
* RHEL/Alma/Rocky 8.10
* For complete list of supported operating systems see [xCAT2 Release Information](https://xcat-docs.readthedocs.io/en/latest/overview/xcat2_release.html) and [Compute node support matrix](https://xcat-docs.readthedocs.io/en/latest/advanced/mixed_cluster/support_matrix.html)
 
#### Highlighted Changes

* Support for newer IPMI ciphers
* Alpha support for aarch64 (requires manual setup of [qemu-user-static](https://xcat-docs.readthedocs.io/en/stable/advanced/mixed_cluster/building_stateless_images.html#cross-build-ppc64-aarch64-stateless-statelite-image-on-x86-64-management-node) and [grub2](https://xcat-docs.readthedocs.io/en/stable/guides/install-guides/yum/grub2.html))
* Support for building stateless images for ppc64le and aarch64 on x86_64 management node (requires manual setup of [qemu-user-static](https://xcat-docs.readthedocs.io/en/stable/advanced/mixed_cluster/building_stateless_images.html#cross-build-ppc64-aarch64-stateless-statelite-image-on-x86-64-management-node) and [grub2](https://xcat-docs.readthedocs.io/en/stable/guides/install-guides/yum/grub2.html))
* [grub2 boot support](https://xcat-docs.readthedocs.io/en/stable/guides/install-guides/yum/grub2.html) for x86_64 and aarch64
* Support for macvtap VM nics
* Improve EL 9 support (especially confignetwork)
* Improve Dell/Supermicro BMC support
* Genesis fixes

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/


## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.17.0-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.17.x_Linux/xcat-core/xcat-core-2.17.0-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.17.0-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.17.x_Ubuntu/xcat-core/xcat-core-2.17.0-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.17.0-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.17.0-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.17.0-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.17.0-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platforms and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| x86                         |   RHEL/Alma/Rocky 9.4  | 
| x86                         |   RHEL/Alma/Rocky 8.10 |
| x86                         |   SLES 15.4            |
| x86                         |   SLES 12.5            |
| x86                         |   Ubuntu 18.04.2       |
| x86                         |   Ubuntu 16.04.6       | 

## Key Issues Resolved

## [Pull Requests](https://github.com/xcat2/xcat-core/pulls?q=is%3Apr+milestone%3A2.17+is%3Aclosed) and [Issues](https://github.com/xcat2/xcat-core/issues?q=is%3Aissue+milestone%3A2.17+is%3Aclosed) Resolved



## Restrictions and Known Issues
