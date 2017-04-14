## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support 

#### Highlighted Functions

* The xCAT-genesis kernel for both ppc64(le) and x86_64 contains the **ntp-wait** command

* ONIE switch support, including Cumulus OS provision, licence installation, SNMP enable, switch discovery(snmp and nmap) 

* xCATprobe enhancement
 -  ``xcatmn`` adds NTP checking, enhances http checking.
 -  ``osdeploy`` shows timestamp in deployment logs.
 -  ``osdeploy`` captures postscript and postbootscript return code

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
| IBM Power S822LC for HPC    |   SLES 12 SP2(bug#2322)|
| IBM Power 750               |   RHEL 7.3             |
| IBM Power 750               |   RHEL 6.8             |
| IBM Power 750               |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   RHEL 7.3             |
| iDataPlex M4 DX360          |   RHEL 6.8             |
| iDataPlex M4 DX360          |   SLES 11 SP4          |
| iDataPlex M4 DX360          |   Ubuntu 14.04.4       | 
| iDataPlex M4 DX360          |   Ubuntu 16.04.1       |
| iDataPlex M4 DX360          |   SLES 12 SP1          |
| iDataPlex M4 DX360          |   SLES 12 SP2(bug#2322)|

## Key Issues Resolved

* [Issue 2176](https://github.com/xcat2/xcat-core/issues/2176) redhat 7.3 diskful install xcatprobe osdeploy reports failure

* [Issue 2177](https://github.com/xcat2/xcat-core/issues/2177) xcatprobe osdeploy fails to report postscript file errors...

* [Issue 2297](https://github.com/xcat2/xcat-core/issues/2297) "mysqlsetup -i" complains "Could not start the mysql daemon, in time allocated ( 2minutes)" on sles12.2

* [Issue 2302](https://github.com/xcat2/xcat-core/issues/2302) makeconserver -d should display an error if no noderange specified

* [Issue 2303](https://github.com/xcat2/xcat-core/issues/2303) copycds with centos 1611 iso image with wrong template call

* [Issue 2327](https://github.com/xcat2/xcat-core/issues/2327) ntp code in doxcat causing discovery delays up to 15 minutes

* [Issue 2362](https://github.com/xcat2/xcat-core/issues/2362)  If packimage is not run, osimage in the chain table will fail on netboot images

* [Issue 2392](https://github.com/xcat2/xcat-core/issues/2392) Unsupported character in bootparams.addkcmdline 

## Restrictions and Known Issues

* [Issue 2856](https://github.com/xcat2/xcat-core/issues/2856) nodes provisioned with redhat osimages created by xCAT 2.12.3 or earlier missed yum repo to MN in xCAT 2.12.4 or later.

    The work around is to rerun copycds against the redhat isos. Had been included in [2.13.3 release](https://github.com/xcat2/xcat-core/wiki/XCAT_2.13.3_Release_Notes).

* [Issue 2422](https://github.com/xcat2/xcat-core/issues/2422) Genesis missing commands

  Fixed with pull request [#2424](https://github.com/xcat2/xcat-core/pull/2424) and will be included in the next release.  Please take the development snapshot build as possible work around **or** patch the code manually and run `mknb <arch>`

* [Issue 2322](https://github.com/xcat2/xcat-core/issues/2322) Failed to install SN in sles12.2 p8le and X86

* [Issue 2398](https://github.com/xcat2/xcat-core/issues/2398) [FVT]:makentp -a returns NTP may not be synchronized on servicenode

* [Issue 2409](https://github.com/xcat2/xcat-core/issues/2409) Migration on sles12.* failes. xCAT-genesis-scripts-ppc64 gives vendor change issue  

   User is recommended to accept the vendor change if encountering this issue.  The vendor name spelling has been changed to be in sync across the various xCAT packages. 

