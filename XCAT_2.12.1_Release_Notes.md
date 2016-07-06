## New Functions and Changes in Behavior

### New Features

* **go-xcat**

  **A tool to perform xCAT install.**

  Refer to the xCAT download page http://xcat.org/download.html

  Steps to use **go-xcat** to install/update xCAT. 

~~~~
  #wget http://xcat.org/files/go-xcat -O - >/tmp/go-xcat
  #chmod +x /tmp/go-xcat

  #/tmp/go-xcat install (install the latest stable version of xCAT)
  #/tmp/go-xcat -x 2.12.1 install (install the specific version of xCAT)
~~~~

* --template for ``lsdef`` and ``mkdef``

* rinstall enhancement

* xcatdebugmode for diskless

* discovery framework enhancement

* xcatprobe (experimental)
## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/en/2.12/

Some highlights to documentation improvements: 
  * Refined the Mellanox OFED management documentation [[link](http://xcat-docs.readthedocs.org/en/2.12/advanced/networks/infiniband/index.html)]
  * Refined the MTMS-based Hardware Discovery documentation [[link](http://xcat-docs.readthedocs.org/en/2.12/guides/admin-guides/manage_clusters/ppc64le/discovery/mtms/index.html)]

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.12-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.12.x_Linux/xcat-core/xcat-core-2.12-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.12-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.12.x_Ubuntu/xcat-core/xcat-core-2.12-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.12-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.12-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.12-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.12-ubuntu.tar.bz2) 

  * xCAT currently provides `ipmitool-xcat-1.8.15` for the following Operating systems: 
      * RHEL 7  (ppc64le, ppc64, x86_64)
      * RHEL 6  (ppc64, x86_64)
      * SLES 12 (ppc64le, x86_64)
      * SLES 11 (ppc64, x86_64)

    1.8.15 or higher must be installed on an xCAT MN that manages OpenPower machines.

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform  | Operation System       | 
|---------------------|------------------------|
| IBM Power S822LC    |   RHELS7.2             |  
| IBM Power S822LC    |   Ubuntu14.04.3        |  
| IBM Power S822LC    |   Ubuntu14.04.4        | 
| IBM Power S822LC    |   Ubuntu16.04          | 
| IBM Power S822LC    |   SLES12               |
| IBM Power S822LC    |   SLES12 SP1           |
| IBM Power 750       |   RHELS7.2             |
| IBM Power 750       |   SLES11 SP4           |
| iDataPlex M4 DX360  |   RHELS7.2             |
| iDataPlex M4 DX360  |   SLES11 SP4           |
| iDataPlex M4 DX360  |   Ubuntu14.04.3        |
| iDataPlex M4 DX360  |   Ubuntu14.04.4        | 
| iDataPlex M4 DX360  |   Ubuntu16.04          |
| iDataPlex M4 DX360  |   SLES12 SP1           |


## Key Bug Fixes

* [Issue 471](https://github.com/xcat2/xcat-core/issues/471)

## Restrictions and Known Problems

* [Issue 1329](https://github.com/xcat2/xcat-core/issues/1329) 
  xCAT has problem to support **slatelite** against sles12.1
  