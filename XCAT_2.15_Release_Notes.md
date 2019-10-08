# 2.15 Pre Release Notes (GA Target: TBD, around October/November 2019)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support
 
* Add support for RHEL 8.0

  * For complete list of supported operating systems see [xCAT2 Release Information](https://xcat-docs.readthedocs.io/en/latest/overview/xcat2_release.html) and [Compute node support matrix](https://xcat-docs.readthedocs.io/en/latest/advanced/mixed_cluster/support_matrix.html?highlight=matrix)

* Drop Management Node support for RHEL 6 and SLES 11. Support for provisioning RHEL 6 and SLES 11 compute nodes remains.

#### Highlighted Changes

  * No KITs support on RHEL 8.0 or above.

  * conserver is no longer shipped in xcat-dep. It is replaced by goconserver.

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.15.0-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.15.x_Linux/xcat-core/xcat-core-2.15-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.15.0-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.15.x_Ubuntu/xcat-core/xcat-core-2.15-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.14.5-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.14.5-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.14.5-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.14.5-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power System AC922      |   RHEL 8.0             |
| IBM Power System AC922      |   RHEL-Alt 7.6         |
| IBM Power System AC922      |   Ubuntu 18.04.2       | 
| IBM Power S822LC for HPC    |   RHEL 8.0             |  
| IBM Power S822LC for HPC    |   RHEL 7.6             |  
| IBM Power S822LC for HPC    |   Ubuntu 16.04.5       | 
| IBM Power S822LC for HPC    |   Ubuntu 18.04.2       | 
| IBM Power S822LC for HPC    |   SLES 12.3            |
| iDataPlex M4 DX360          |   RHEL 8.0             |
| iDataPlex M4 DX360          |   RHEL 7.6             |
| iDataPlex M4 DX360          |   Ubuntu 16.04.5       | 
| iDataPlex M4 DX360          |   Ubuntu 18.04.2       |
| iDataPlex M4 DX360          |   SLES 12.3            |

## [Issues Resolved](https://github.com/xcat2/xcat-core/issues?q=is%3Aissue+milestone%3A2.15+is%3Aclosed)

## Restrictions and Known Issues

[Issue #5121](https://github.com/xcat2/xcat-core/issues/5121) rspconfig failed to set BMC ip etc in some specific condition