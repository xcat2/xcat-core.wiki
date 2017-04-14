## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support 

#### Highlighted Functions

* Refine ONIE switch support [documentation](xcat-docs.readthedocs.io/en/2.13.2/advanced/networks/edgecore_switches/index.html)  

* Add PDU support and provide following commands
  - rpower compute_node pduoff/pduon/pdustat
  - rpower pdu_node off/on/stat
  - rinv pdu_node

* ``xcatprobe`` enhancements
   - Add option ``-p`` to support some performance calculation

     ``xcatprobe osdeploy -n node_range [-r roll_back_duration] [-p compact/phase/origin]``
      - compact: elapsed time of provision for each node
      - phase: elapsed time for dhcp, install, postscripts and postbootscripts stages, and time for whole provision
      - origin: show origin start time of each stage.

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.13.2-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Linux/xcat-core/xcat-core-2.13.2-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.13.2-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Ubuntu/xcat-core/xcat-core-2.13.2-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.13.2-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.13.2-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.13.2-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.13.2-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power S822LC for HPC    |   RHEL 7.3             |  
| IBM Power S822LC for HPC    |   Ubuntu 14.04.4       | 
| IBM Power S822LC for HPC    |   Ubuntu 16.04.1       | 
| IBM Power S822LC for HPC    |   SLES 12 SP2(bug#2322)|
| IBM Power 750               |   RHEL 7.3             |
| IBM Power 750               |   RHEL 6.8             |
| IBM Power 750               |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   RHEL 7.3             |
| iDataPlex M4 DX360          |   RHEL 6.8             |
| iDataPlex M4 DX360          |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   Ubuntu 14.04.4       | 
| iDataPlex M4 DX360          |   Ubuntu 16.04.1       |
| iDataPlex M4 DX360          |   SLES 12 SP2(bug#2322)|

## Key Issues Resolved

* [Issue #2422](https://github.com/xcat2/xcat-core/issues/2422) Missing Commands in Genesis Image
* [Issue   #62](https://github.com/xcat2/xcat-core/issues/62) Add support for switched (managed) PDU
* [Issue #2459](https://github.com/xcat2/xcat-core/issues/2459) "xcatd: install monitor" process(listening on ipv6 socket) will die on status update from node failed on reverse dns lookup
* [Issue #2473](https://github.com/xcat2/xcat-core/issues/2473) "updatenode <node> -P" will complain "msgutil_r: command not found" if no "/xcatpost" on <node>
* [Issue #2487](https://github.com/xcat2/xcat-core/issues/2487) 2.13.2 xcat install monitor process hang and could not report the node status
* [Issue #2521](https://github.com/xcat2/xcat-core/issues/2521) `makedhcp` fails for nodes on remote networks
* [Issue #2436](https://github.com/xcat2/xcat-core/issues/2436) tftp continued after xcatd shutdown

 

## Restrictions and Known Issues

* [Issue 2856](https://github.com/xcat2/xcat-core/issues/2856) nodes provisioned with redhat osimages created by xCAT 2.12.3 or earlier missed yum repo to MN in xCAT 2.12.4 or later.

    The work around is to rerun copycds against the redhat isos. Had been included in [2.13.3 release](https://github.com/xcat2/xcat-core/wiki/XCAT_2.13.3_Release_Notes).

* [Issue #2412](https://github.com/xcat2/xcat-core/issues/2412) - Partially Resolved.  Regular expression in nicips.* can be resolved correctly.  `makehosts` and `configurenics` still require some enhancements to fully support this.  Running `makehosts` will generate garbage entries in `/etc/hosts`. 