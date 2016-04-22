## New Functions and Changes in Behavior 

No new function is introduced in this release

## Resolved Issues and Pull Requests

[xCAT 2.11.1 Resolved Issues and Pull Requests] (https://github.com/xcat2/xcat-core/issues?q=milestone%3A2.11.1+is%3Aclosed)


## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.11.1-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.11.x_Linux/xcat-core/xcat-core-2.11.1-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.11.1-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.11.x_Ubuntu/xcat-core/xcat-core-2.11.1-ubuntu.tar.bz2)

* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.11.1.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.11.1.tar.bz2)
  - Ubuntu - [xcat-dep-ubuntu-2.11.1.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-ubuntu-2.11.1.tar.bz2)

## Test Environment
#### Hardware Platform and Operating Systems which have been verified(all tests are done on KVM/VM/LPAR):

| Hardware  Platform  | Operation System       | 
|---------------------|------------------------|
| IBM Power S822LC    |   RHELS7.2             |  
| IBM Power S822LC    |   Ubuntu14.04.3        |  
| IBM Power S822LC    |   SLES12               |
| IBM Power S822LC    |   SLES12 SP1           |
| IBM Power 750       |   RHELS6.7             |
| IBM Power 750       |   RHELS7.2             |
| IBM Power 750       |   SLES11 SP4           |
| iDataPlex M4 DX360  |   RHELS7.2             |
| iDataPlex M4 DX360  |   SLES11 SP4           |
| iDataPlex M4 DX360  |   Ubuntu14.04.3        |


## Restrictions and Known Problems

Please see the known issues documented in the [XCAT_2.11_Release_Notes](https://github.com/xcat2/xcat-core/wiki/XCAT_2.11_Release_Notes), the following list is for 2.11.1

### Known Issues in xCAT 2.11.1 

* [Issue #942](https://github.com/xcat2/xcat-core/issues/942): CN IP loss after 12 hours due to the dhcp.lease timeout value 43200
* [Issue #922](https://github.com/xcat2/xcat-core/issues/922): Ping not working for non root users on Diskless PowerKVM guests (rhels7.2)

### Resolved Issues from 2.11

* [Issue #471](https://github.com/xcat2/xcat-core/issues/471)
* [Issue #274](https://github.com/xcat2/xcat-core/issues/274)
