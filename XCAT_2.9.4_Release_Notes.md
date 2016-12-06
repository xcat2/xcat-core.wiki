# xCAT 2.9.4 is ONLY released for AIX 

## New Functions and Changes in Behavior

#### Dropped Arguments

xCAT 2.9.4 is just an update of xCAT 2.9.3 to remove hard coded password for HMC/FSP for security reasons. Based on that, there is 2 options are dropped. For more information, please reference [security notices for xCAT 2.9 AIX build](http://xcat-docs.readthedocs.io/en/2.9/security/2016/20161130_hard_code_password.html).

* The "dev" and "celogin1" options of `rspconfig` are dropped.

#### For more functions about xCAT 2.9.4, please reference [xCAT 2.9.3 Release Notes](https://github.com/xcat2/xcat-core/wiki/XCAT_2.9.3_Release_Notes)

## Test Environment
###xCAT core packages tar ball: 
* [core-aix-2.9.4.tar.gz](http://xcat.org/files/xcat/xcat-core/2.9.x_AIX/xcat-core/core-aix-2.9.4.tar.gz)

###xCAT dependency package verified with this xCAT release 
* [dep-aix-2.9.3.tar.gz](http://xcat.org/files/xcat/xcat-dep/2.x_AIX/dep-aix-2.9.3.tar.gz)

    Note: All the updates are done in xCAT core, no update for xCAT dependency package, so the 2.9.3 xCAT dependency package was used.