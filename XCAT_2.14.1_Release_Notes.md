# 2.14.1 Pre Release Notes (GA Target: 6/1/18)

## Highlighted Functions and Changes in Behavior

### Features

#### Operating System Support 

* RHV 4.2 based on RHEL 7.5 Diskful on POWER8 ppc64le bare-metal server

#### Highlighted Functions

* **Cumulus Linux Switch OS**
  * Allow `syncfile` to be used to distribute files to Cumulus Linux switches managed by xCAT.  This is made possible by supporting `osimage` management on Cumulus Linux ISOs in xCAT. [[mini-design](https://github.com/xcat2/xcat-core/wiki/The-mini-design-of-syncfiles-for-cumulus)]

* **OpenBMC**
  * `rinv` performance enhancements on subcommands.  When calling sub options in `rinv`, xCAT will query only those data sets from the BMC instead of getting the complete inventory set. [[Issue #5158](https://github.com/xcat2/xcat-core/issues/5158)]
  * Resolved an issue that causes 100% CPU utilization when `rflash` is called. [[Issue #5176](https://github.com/xcat2/xcat-core/issues/5176)]

* **Hardware Discovery**
  * Increased the size of the `findme` packet to allow for successful discovery of servers that contain large dataset of inventory. [[Issue #5117](https://github.com/xcat2/xcat-core/issues/5177)]
  * Improved the discovery process by going to standby if nothing is specified in `nextdestiny`.  [[Issue #5098](https://github.com/xcat2/xcat-core/issues/5098)]

* **`[xcat-inventory v0.1.3](https://github.com/xcat2/xcat-inventory/tree/v0.1.3)`** [beta] 

  `xcat-inventory` is a new command that xCAT team is working on to help System Administrators more easily managed xCAT configuration data into source control by import/exporting configuration to flat files. 

  * New options added: 
     * `-t|--type <type1,type2...>` supporting comma delimited types
     * `-f <file_name>` supporting dump inventory data to a file
     * `-d <directory>` supporting import/export inventory data from/to a directory

* **`xcatprobe`**
  * `xcatmn` - added check for resources [[PR #5202](https://github.com/xcat2/xcat-core/pull/5202)]
  * `xcatmn` - added check for rsyslog configuration on MN [[Issue #5131](https://github.com/xcat2/xcat-core/issues/5131)]

* **`goconserver`**
  * New release of goconserver, [goconserver-0.2.2](https://github.com/xcat2/goconserver/releases/tag/v0.2.2)

* **RESTAPI enhance**
  * openbmc nodes support [[Issue #5127](https://github.com/xcat2/xcat-core/issues/5127)]
  * token expiration [[Issue #5082](https://github.com/xcat2/xcat-core/issues/5082)]
  * [nodels interface](https://github.com/xcat2/xcat-core/issues/5031), [rbeacon status](https://github.com/xcat2/xcat-core/issues/5145)
  * client hostname checking in policy table [[Issue #5111](https://github.com/xcat2/xcat-core/issues/5111)]

## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.14.1-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Linux/xcat-core/xcat-core-2.14.1-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.14.1-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.14.x_Ubuntu/xcat-core/xcat-core-2.14.1-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.14.1-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.14.1-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.14.1-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.14.1-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power System AC922      |   RHEL-Alt 7.5         |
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

[Issue #4248](https://github.com/xcat2/xcat-core/issues/4248) When booting into xCAT genesis shell, the status should be updated to be consistent

[Issue #4855](https://github.com/xcat2/xcat-core/issues/4855) Python error message for bmcstate needs to match Perl - blocker

[Issue #5006](https://github.com/xcat2/xcat-core/issues/5006) Check DD versions before attempting rflash 

[Issue #5021](https://github.com/xcat2/xcat-core/issues/5021) remoteshell postscript: sshd_config KeyRegenerationInterval option deprecated as of OpenSSH 7.4

[Issue #5142](https://github.com/xcat2/xcat-core/issues/5142) updatenode without options causes command to crash

[Issue #5257](https://github.com/xcat2/xcat-core/issues/5257) openbmc python agent exited unexpectedly

## Restrictions and Known Issues

[Issue #5121](https://github.com/xcat2/xcat-core/issues/5121): rspconfig failed to set bmc ip etc in some specific condition
 
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513): For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #5057](https://github.com/xcat2/xcat-core/issues/5057): This issue cannot be reproduced, and the work around is : check the bmc state use `rflash <node> -l`, if the target firmware state is `Active(+)`, execute `rpower <node> boot` to reboot the host and let new firmware take effect.

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284): While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on