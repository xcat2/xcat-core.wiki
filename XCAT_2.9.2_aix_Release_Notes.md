**NOTE:** This 2.9.2 release notes is only for AIX version.

## New Functions and Changes in Behavior

* New Hardware Support

  * Support IBM Power 8 server

    For the hardware control, only HMC-based hardware management is supported.

    The hardware control commands rpower/rcons/rinv/rvitals/rspconfig/rflash have been verified.

* New Operating System Support

  * AIX 6.1.9.30 and 7.1.3.45

    Diskful Install

    Verified updatenode command

    Verified syncfile mechanism

* Enabled the **TLSv1** in the connections among the xcat_client<->xcatd<->compute_node. 

~~~~
# lsdef -t site clustersite -i xcatsslversion
Object name: clustersite
    xcatsslversion=TLSv1
~~~~

## Test Environment
###xCAT dependency package verified with this xCAT release: 


### Operating Systems which have been verified:



### Hardware Platform which have been verified:  





## Restrictions and Known Problems

* Sometimes the command ``rspconfig <node> sshcfg`` cannot output correct status of ssh without password configuration.  The work around is you can try to ssh to the hmc to test whether the key has been set correctly. [Issue 352](https://github.com/xcat2/xcat-core/issues/352)