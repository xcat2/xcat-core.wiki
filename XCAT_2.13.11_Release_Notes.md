# 2.13.11 Pre Release Notes (Target: 3/9/18)

## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* [xCAT configuration data export or import for version control](https://github.com/xcat2/xcat-core/issues/4201)(Alpha)
  

* goconserver to provide remote access to system consoles
  * [List current console connection status with `makegocons -q` command](https://github.com/xcat2/xcat-core/pull/4796).
  * [remove entries for nodes which have been removed](https://github.com/xcat2/xcat-core/pull/4870)
  * [Move goconserver packages into `xcat-dep`](https://github.com/xcat2/xcat-core/issues/4683).

* OpenBMC support: new prototype to call OpenBMC RESTful interface
    * [rinv](https://github.com/xcat2/xcat-core/issues/4673),[rvitals](https://github.com/xcat2/xcat-core/issues/4680),[rspconfig](4674),[rbeacon](https://github.com/xcat2/xcat-core/issues/4646),[rsetboot](https://github.com/xcat2/xcat-core/issues/4681)
* OpenBMC Support

   * **Python Support**

     In our scale up testing in 3Q 2017, it revealed that the xCAT Perl framework did not interface well with REST APIs and was not sending commands in parallel to the BMCs.  We decided to start working on a Python-based implementation that proved to be better performing.  With 2.13.11, we will default to execute the Python code as it becomes ready: 

      *  The following table documents the support for Python interface with OpenBMC:

          | Command | Python | Available | 
          |-----|-----|----
          | rpower | yes | 2.13.10 | 
          | rinv | yes | 2.13.11 |
          | rbeacon | yes | 2.13.11 |
          | rspconfig | yes (except setting bmc IP) | 2.13.11 |
          | rsetboot | yes | 2.13.11 |
          | rvitals | yes | 2.13.11 |
          | rflash | No | No ETA | 
          | reventlog | yes (except "resolved=") | 2.13.11 |
 
       * Install Instructions: 
 
            1. By upgrading to xCAT 2.13.11, `xCAT-openbmc-py` will automatically be installed. 
 
                If you do not wish to run the Python code:
                ```
                 chdef -t site clustersite openbmcperl=ALL
                ```

            2. The python code requires some python libraries provided by `pip`, 
                 * install `pip` following: https://pip.pypa.io/en/stable/installing/
                 * use `pip` to install the following packages:
                   ```
                   # satisfy the requirements for building architecture specific python libraries
                   yum -y install gcc python-devel libffi-devel openssl-devel
                   pip install gevent docopt requests paramiko  scp 
                   ```
* For hardware discovery
  * [move xCAT-genesis-base-ppc64 from Fedora26 to Centos7.4 ppc64le?](https://github.com/xcat2/xcat-core/issues/3196)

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
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on