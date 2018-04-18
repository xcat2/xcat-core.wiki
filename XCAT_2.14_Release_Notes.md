# 2.14 Pre Release Notes (GA Target: 4/20/18)

## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* [xCAT configuration data export or import for version control](https://github.com/xcat2/xcat-core/issues/4201)(Alpha)
  

* OpenBMC support: new prototype to call OpenBMC RESTful interface
    * [rspconfig basics][rspconfig set bmc ip](https://github.com/xcat2/xcat-core/pull/4884)
    * [reventlog clear/ resolved](https://github.com/xcat2/xcat-core/pull/4877)

* OpenBMC Support

  * **Python Support**

    In our scale up testing in 3Q 2017, it revealed that the xCAT Perl framework did not interface well with REST APIs and was not sending commands in parallel to the BMCs.  We decided to start working on a Python-based implementation that proved to be better performing.  With 2.13.11, we will default to execute the Python code as it becomes ready: 

    The following table documents the support for Python interface with OpenBMC:

    | Command | Python | Available | 
    |-----|-----|----
    | rpower | Yes | 2.13.10 | 
    | rinv | Yes | 2.13.11 |
    | rbeacon | Yes | 2.13.11 |
    | rspconfig | No| 2.14 ETA |
    | rsetboot | Yes | 2.13.11 |
    | rvitals | Yes | 2.13.11 |
    | rflash | No | No ETA | 
    | reventlog | No | 2.14 ETA | 
 
    * Install Instructions: 
 
      Upgrading to 2.13.11 will automatically install the `xCAT-openbmc-py` RPM (Only affects `mgt=openbmc`).  Without Python dependencies satisfied, you will get some errors.  To revert back to the Perl framework, run: 
       
         ```
         chdef -t site clustersite openbmcperl=ALL
         ```

      The python code requires some python libraries provided by `pip`, 
         
      1. install `pip` using one of the following methods:
          * Follow: https://pip.pypa.io/en/stable/installing/
          * install from EPEL: `yum install python2-pip`
        
      2. Install OS packages to build pip packages

         ```
         yum -y install gcc python-devel libffi-devel openssl-devel
         ```

      3. Use `pip` to install the following packages:

         ``` 
         pip install gevent docopt requests paramiko  scp 
         ```

* For hardware discovery

  For user who build xCAT-genesis-base-ppc64 with xCAT-genesis-builder get from https://xcat.org/files/xcat/xcat-dep/2.x_Linux/beta/:
    * To use latest xCAT-genesis-base-ppc64 package shipped by xCAT, use the command below to uninstall original package before update xCAT:
      ```
      rpm -e xCAT-genesis-base-ppc64-xxx.noarch --nodeps
      ```
    * To build a newer version of xCAT-genesis-base-ppc64, download xCAT-genesis-builder-2.13.11-snap201803200001.noarch.rpm from https://xcat.org/files/xcat/xcat-dep/2.x_Linux/beta/, then rebuild and install it. 


  **The main updating is including 'libnss_dns' into xCAT-genesis-base for hostname resolution.**

* RH7.5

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
| IBM Power System AC922    |   [RHEL 7.5 for Power Little Endian (POWER9)](https://www.redhat.com/en/blog/red-hat-launches-support-latest-ibm-hardware-red-hat-enterprise-linux) |
| IBM Power S822LC for HPC    |   RHEL 7.5             |  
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

[Issue #5035](https://github.com/xcat2/xcat-core/issues/5035) NODE info missing from `/opt/xcat/xcatinfo` after diskless and statelite boot

## Restrictions and Known Issues 
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #5057](https://github.com/xcat2/xcat-core/issues/5057) This issue cannot be reproduced, and the work around is : check the bmc state use `rflash <node> -l`, if the target firmware state is `Active(+)`, execute `rpower <node> boot` to reboot the host and let new firmware take effect.

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on