# PRE-RELEASE NOTES (Target GA: 3/9/18)

# Update: 2.13.11 GA is delayed (New Target: TBD) 

We apologize for any inconvenience this may cause and will update a new target date as soon as possible. 

## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* [xcat-inventory](https://github.com/xcat2/xcat-inventory)(Alpha): an inventory tool to manipulate configuration data in xCAT cluster, enable cluster Admin to:
   * manage xCAT cluster configuration under source control
   * define and create a xCAT cluster easily
    
* goconserver to provide remote access to system consoles
  * [`makegocons -q` to list current console connection status](https://github.com/xcat2/xcat-core/pull/4796).
  * [`makegocons -C|--cleanup` to remove entries for nodes whose definition have been removed](https://github.com/xcat2/xcat-core/pull/4870)
  * [Move goconserver packages into `xcat-dep`](https://github.com/xcat2/xcat-core/issues/4683).

* OpenBMC support: new prototype to call OpenBMC RESTful interface
    * [rinv](https://github.com/xcat2/xcat-core/issues/4673),[rvitals](https://github.com/xcat2/xcat-core/issues/4680),[rbeacon](https://github.com/xcat2/xcat-core/issues/4646),[rsetboot](https://github.com/xcat2/xcat-core/issues/4681)
* OpenBMC Support

  * **Python Support**

    An optional Python framework is available with this release of xCAT which improves the response time for xCAT commands issued against OpenBMC REST API.  This framework has dependencies on Python libraries that may not be available from the OS distribution. 
 
    See this [reference documentation](http://xcat-docs.readthedocs.io/en/latest/references/coral/cluster_mgmt/scalability/python/install/index.html) for supported commands and install instructions. 

* RH7.5
  * 2018-03-12	RC
  * 2018-04-03	GA

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.13.11-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Linux/xcat-core/xcat-core-2.13.11-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.13.11-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Ubuntu/xcat-core/xcat-core-2.13.11-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.13.11-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.13.11-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.13.11-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.13.11-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power System AC922    |   [RHEL 7.4 for Power Little Endian (POWER9)](https://www.redhat.com/en/blog/red-hat-launches-support-latest-ibm-hardware-red-hat-enterprise-linux) |
| IBM Power S822LC for HPC    |   RHEL 7.4             |  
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
[Issue #4629](https://github.com/xcat2/xcat-core/issues/4629) For sites that would like to forward to their own DNS servers, the site table includes the 'forwarders' attribute to allow for this. If the site internal DNS resolves RFC1918 addresses, xCAT dns doesn't work.


## Restrictions and Known Issues 

[Issue #4922](https://github.com/xcat2/xcat-core/issues/4922) https://github.com/xcat2/xcat-core/issues/4922

[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on