## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support 

#### Highlighted Functions

* The xCAT-genesis kernel for both ppc64(le) and x86_64 contains the **ntp-wait** command

* ONIE switch support, including Cumulus OS provision, licence installation, SNMP enable, switch discovery(snmp and nmap) 

* xCATprobe enhancement

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.13.1-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Linux/xcat-core/xcat-core-2.13.1-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.13.1-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Ubuntu/xcat-core/xcat-core-2.13.1-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.13.1-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.13.1-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.13.1-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.13.1-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power S822LC for HPC    |   RHEL 7.3             |  
| IBM Power S822LC for HPC    |   Ubuntu 14.04.4       | 
| IBM Power S822LC for HPC    |   Ubuntu 16.04.1       | 
| IBM Power S822LC for HPC    |   SLES 12 SP1          |
| IBM Power 750               |   RHEL 7.3             |
| IBM Power 750               |   RHEL 6.8             |
| IBM Power 750               |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   RHEL 7.3             |
| iDataPlex M4 DX360          |   RHEL 6.8             |
| iDataPlex M4 DX360          |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   Ubuntu 14.04.4       | 
| iDataPlex M4 DX360          |   Ubuntu 16.04.1       |
| iDataPlex M4 DX360          |   SLES 12 SP1          |


## Key Issues Resolved

* [Issue 2176](https://github.com/xcat2/xcat-core/issues/2176) redhat 7.3 diskful install xcatprobe osdeploy reports failure

## Restrictions and Known Issues