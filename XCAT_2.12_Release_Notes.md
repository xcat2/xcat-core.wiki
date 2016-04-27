**Note: This doc is under editing and not ready for using.**

## New Functions and Changes in Behavior
### New Operating System Support

* Ubuntu 16.04
  * Diskful / Diskless OS deployment
  * Install CUDA for NVIDIA GPUs
  * Install Drivers and Configure Mellanox Infiniband adapters

* Ubuntu 14.04.04
  * Diskful / Diskless OS deployment
  * Install CUDA for NVIDIA GPUs
  * Install Drivers and Configure Mellanox Infiniband adapters

* Rhels 6.8
  * Diskful / Diskless OS deployment

### New Features
* Running xCAT in Docker Container [[doc](http://xcat-docs.readthedocs.org/en/latest/advanced/docker/dockerized_xcat/dockerized_xcat.html)]

  Ship xCAT in docker image, user can run xCAT in a docker container instead of a full OS. 

* Docker Container Life Cycle Management [[doc](http://xcat-docs.readthedocs.org/en/latest/advanced/docker/lifecycle_management.html)]
  * Set up docker host
  * Manage docker container: create, remove, list, power on/off/state/pause

* Set up Local Docker Registry [[doc](http://xcat-docs.readthedocs.org/en/latest/advanced/docker/docker_registry.html)]
  * How to set up local docker registry
  * how to use local docker registry
  
* getadapter - new command [[getadapter](http://xcat-docs.readthedocs.org/en/latest/guides/admin-guides/references/man1/getadapter.1.html)]

  Scan the network adapters for compute nodes. It depends on the xCAT genesis to scan all the nics for target nodes. To use this new command, the mac and IP for the nodes must have been configured.

* Support [get_first_install_disk]

  During the OS deployment, xCAT will scan all the available disks and choose the one which has OS installed as the first priority. If there are multiple candidates, use the WWN or Device type to sort.

  This feature works for Rhels, Sles, Ubuntu and PowerKVM3.1

* Support [xcatdebugmode] [[doc](http://xcat-docs.readthedocs.org/en/latest/troubleshooting/index.html)]

  Enable xcatdebugmode will get more verbose log for debugging.

* Support snmp-based switch discovery method [[switchdiscover](http://xcat-docs.readthedocs.org/en/latest/guides/admin-guides/references/man1/switchdiscover.1.html)]

  Add the new method '-s snmp' for switchdiscover command to discover switches. The '-s snmp' method will leverage snmpwalk command to collect the switch name and type.

* BMC IP will be discovered if user did not set it in the pre-defined node

* SHA256 is used to digest the xCAT certificates

## NEW xCAT Documentation

xCAT documentation has been refined and is now hosted at https://xcat-docs.readthedocs.org/2.12.  Please use the new documentation and open any issues on GitHub.  The original documentation is still left around on SourceForge as a reference.

Refine the OFED management doc [[OFED doc](http://xcat-docs.readthedocs.org/en/latest/advanced/networks/infiniband/index.html)]

Refine the MTMS-based Discovery doc [[Discovery doc](http://xcat-docs.readthedocs.org/en/latest/guides/admin-guides/manage_clusters/ppc64le/discovery/mtms/index.html)]

## Download xCAT

* xcat-core  


* xcat-dep 

  * Added ipmitool-xcat-1.8.15 for xxx (We need to give a support list)

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform  | Operation System       | 
|---------------------|------------------------|
| IBM Power S822LC    |   RHELS7.2             |  


## Restrictions and Known Problems

* [Issue #???](https://github.com/xcat2/xcat-core/issues/471): Firmware Update using xCATs ``rflash`` command is not stable enough to select accurate delay time after issuing a ``reset cold`` and starting the firmware update on IBM Power S822LC systems. If ``rflash`` fails, modify the ``rflash_delay`` attribute in site table to adjust the delay time.  The default value is 120 seconds and we suggest setting this value to 70 and retry. 

*[rflash]

*[IB Support]