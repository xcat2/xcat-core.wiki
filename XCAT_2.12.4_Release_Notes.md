## New Functions and Changes in Behavior

### Features

#### New Operating System Support 

* RHEV 4.0 OpenPower Servers - initial support documented for installing RHEV packages on a RHEL server  [RHEV 4.0](http://xcat-docs.readthedocs.io/en/latest/guides/admin-guides/manage_clusters/ppc64le/virtual_machines/hypervisorKVM.html#rhev)  As of this time, there is no .ISO provided for RHEV 4.0 on Power. 

#### New Arguments

#### New Functions

* **xcatprobe** new subcommands

  `xcatmn` - Checking whether it is installed correctly and ready for use after installed xCAT.

  `osdeploy` - Probe operating system provision process.

  `discovery` - Probe for discovery process, can do pre-check for required configuration and realtime monitor of
                 discovery process

#### Deprecated Function 

* The "dev" and "celogin1" options of `rspconfig` have been removed from the code. For more information, see [Security Bulletin](TODO)

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.12.4-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.12.x_Linux/xcat-core/xcat-core-2.12.4-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.12.4-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.12.x_Ubuntu/xcat-core/xcat-core-2.12.4-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.12.4-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.12.4-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.12.4-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.12.4-ubuntu.tar.bz2) 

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
| iDataPlex M4 DX360          |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   Ubuntu 14.04.4       | 
| iDataPlex M4 DX360          |   Ubuntu 16.04.1       |
| iDataPlex M4 DX360          |   SLES 12 SP1          |


## Key Issues Resolved

* [Issue #1747](https://github.com/xcat2/xcat-core/issues/1747) As a result of this issue, the behavior of `rmvm` is changed to accurately reflect what happens.  If xCAT cannot remove the VM or files associated with the VM due to the definition removed from xCAT, the command will fail accordingly.  

## Restrictions and Known Issues

* [Issue #2143](https://github.com/xcat2/xcat-core/issues/2143) When powering on KVM Virtual Machines on OpenPower LE machines, there is an issue with "AC97" sound driver error.  See issue mentioned for work around/fix.
