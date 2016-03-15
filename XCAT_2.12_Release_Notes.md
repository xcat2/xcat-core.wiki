**Note: This doc is under editing and not ready for using.**

## New Functions and Changes in Behavior
### New Operating System Support
* RHEL 7.3 LE
  * Diskful / Diskless OS deployment
  * Install CUDA for NVIDIA GPUs
  * Install Drivers and Configure Mellanox Infiniband adapters

* Ubuntu 14.04.04
  * Diskful / Diskless OS deployment
  * Install CUDA for NVIDIA GPUs
  * Install Drivers and Configure Mellanox Infiniband adapters

### New Hardware Support

### New Features
* 

## NEW xCAT Documentation

xCAT documentation has been refined and is now hosted at https://xcat-docs.readthedocs.org/2.12.  Please use the new documentation and open any issues on GitHub.  The original documentation is still left around on SourceForge as a reference.

## Download xCAT

* xcat-core  


* xcat-dep 


## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform  | Operation System       | 
|---------------------|------------------------|
| IBM Power S822LC    |   RHELS7.2             |  


## Restrictions and Known Problems

* [Issue #???](https://github.com/xcat2/xcat-core/issues/471): Firmware Update using xCATs ``rflash`` command is not stable enough to select accurate delay time after issuing a ``reset cold`` and starting the firmware update on IBM Power S822LC systems. If ``rflash`` fails, modify the ``rflash_delay`` attribute in site table to adjust the delay time.  The default value is 120 seconds and we suggest setting this value to 70 and retry. 
