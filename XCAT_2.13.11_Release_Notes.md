# PRE-RELEASE NOTES (Target GA: 3/9/18)

# Update: 2.13.11 GA is delayed (New Target: TBD) 

We apologize for any inconvenience this may cause and will update a new target date as soon as possible. 

## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* goconserver - A new console service to replace conserver
 
  With this release, ``goconserver`` is packaged in xcat-dep and is installed as part. of xCAT install/update. The following table shows the corresponding commands between the two services: 

  | purpose | goconserver | conserver | 
  |---|---|---|
  | start/stop service | service goconserver start/stop | service conserver start/stop | 
  | create console files |makegocons | makeconservercf | 
  | clean up invalid consoles | makegocons -C | makeconservercf -C | 
  | list console connection status | makegocons -q | | 
  
  ``goconserver`` also allows for the ability to write console logs to TCP/UDP ports, configure this in ``/etc/goconserver/server.conf``.  

* OpenBMC **Python** Framework (Beta) - Feedback is appreciated

    _Please treat this as Beta as we are still working out some of the framework issues_
 
    An new Python-based framework is introduced with this release of xCAT which improves the response time significantly for xCAT commands issued against OpenBMC REST API.  This framework has dependencies on Python libraries that may not be available from the OS distribution.  
 
    See this [reference documentation](http://xcat-docs.readthedocs.io/en/latest/references/coral/cluster_mgmt/scalability/index.html) for supported more information.

* New project: [xcat2/xcat-inventory](https://github.com/xcat2/xcat-inventory)(Alpha) - An inventory tool to manipulate xCAT configuration data

   This tool enables cluster administrators to:

   * manage xCAT cluster configuration under source control
   * define and create an xCAT cluster more easily
    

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
[Issue #4840](https://github.com/xcat2/xcat-core/issues/4840) verify the kdump on pegas 1.x diskless

[Issue #4820](https://github.com/xcat2/xcat-core/issues/4820) error message improvement when adding users in hierarchical configuration

[Issue #4811](https://github.com/xcat2/xcat-core/issues/4811) not set domain in site table will cause dhcp service failed to start

[Issue #4754](https://github.com/xcat2/xcat-core/issues/4754) confignetwork -s prevents nodes to be deployed

[Issue #4743](https://github.com/xcat2/xcat-core/issues/4743) setroute doesn't work for DHCP interfaces

[Issue #4735](https://github.com/xcat2/xcat-core/issues/4735) enhance Installing a New Kernel in the Diskless Image doc 

[Issue #4652](https://github.com/xcat2/xcat-core/issues/4652) bmcdiscover command will not able to find Boston node

[Issue #4615](https://github.com/xcat2/xcat-core/issues/4615) Enhance output of rflash -c for ipmi controlled machines

[Issue #4582](https://github.com/xcat2/xcat-core/issues/4582) Install loops forever, no easy way to trace install progress of diskful nodes

[Issue #4629](https://github.com/xcat2/xcat-core/issues/4629) For sites that would like to forward to their own DNS servers, the site table includes the 'forwarders' attribute to allow for this. If the site internal DNS resolves RFC1918 addresses, xCAT dns doesn't work.

## Restrictions and Known Issues 

[Issue #4936](https://github.com/xcat2/xcat-core/issues/4936) Python framework stops responding, commands reply empty response

[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on