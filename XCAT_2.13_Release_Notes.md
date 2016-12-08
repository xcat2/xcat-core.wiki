The xCAT 2.13.0 release lines up with the IBM High Performance Computing and technical compute software release on IBM Power Systems S822LC for High Performance Computing servers. [Announcement](http://www-01.ibm.com/common/ssi/ShowDoc.wss?docURL=/common/ssi/rep_ca/8/897/ENUS216-408/index.html&lang=en&request_locale=en)  **Generally Available:** 12/09/2016

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support 

* **Red Hat Enterprise Linux 7.3 ppc64le**

#### Highlighted Functions

* ``noboot`` option added to ``dhcpinterfaces`` keyword in the site table

  For the **IBM S822LC for HPC** _"Minsky"_ nodes, the recommended configuration for the integrated Ethernet adapter is to NOT run a shared wire for the BMC and compute-eth0.  Rather, use the compute-eth0 dedicated for the BMC and compute-eth1 dedicated for the Operating System.  In this configuration xCAT provides an ability to disable sending of the Genesis Kernel to a specific interface in the ``dhcpinterfaces`` keyword in the site table  See [noboot](http://xcat-docs.readthedocs.io/en/2.13.0/guides/admin-guides/manage_clusters/ppc64le/configure/networks.html#noboot) for more information


## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.13.0-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Linux/xcat-core/xcat-core-2.13.0-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.13.0-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Ubuntu/xcat-core/xcat-core-2.13.0-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.13.0-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.13.0-ubuntu.tar.bz2)   
  - Ubuntu - [xcat-dep-2.13.0-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.13.0-ubuntu.tar.bz2) 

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

* [Issue XXXX](https://github.com/xcat2/xcat-core/issues/XXXX) template 

## Restrictions and Known Issues

* [Issue XXXX](https://github.com/xcat2/xcat-core/issues/XXXX) template 
