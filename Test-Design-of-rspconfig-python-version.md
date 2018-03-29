# Test Design of `rspconfig` python version


## Introduction

This document provides an overview of test of command rspconfig that is conducted on the IBM Witherspoon Physical Machine. This test plan is intended for the use of xCAT FVT team.

The test is against xCAT version 2.14. The build of xCAT will be picked up from the xcat.org 

## Overview of xCAT FVT

### Test Software Requirements

    Operating System ：Red Hat Enterprise Linux Server release 7.5

### Other Softwares

    xCAT 2.14

### Test Hardware Requirements

    MN: any machines with latest xcat installed
    CN: Witherspoon node (p9)

## xCAT Test  Detail Section 

### Test environment preparation
    
 * new OpenBMC python version rpm installation steps:

   Please refer to following link to install python dependency.
   http://xcat-docs.readthedocs.io/en/latest/references/coral/cluster_mgmt/scalability/python/install/rpm.html

   * enable OpenBMC python version:
     ```
     export XCAT_OPENBMC_PYTHON=YES
     ```
### Test cases

#### Automation cases
We have some reventlog automation cases in file cases0 under /opt/xcat/share/xcat/tools/autotest/testcase/rspconfig. After you install xcat-test, you will find the file.
```
[root@briggs01 reventlog]# pwd
/opt/xcat/share/xcat/tools/autotest/testcase/reventlog
[root@briggs01 reventlog]# ls
cases0
```

The steps to run automation cases.
1. Install xcat-test on your testing nodes
2. Define node. The node's definition should have bmc's ip. BMC should work correctly.
3. create reventlog cases bundle file by yourself.
```
[root@briggs01 bundle]# pwd
/opt/xcat/share/xcat/tools/autotest/bundle
[root@briggs01 bundle]# cat reventlog.bundle
[root@briggs01 bundle]# cat reventlog.bundle
reventlog_null
reventlog_all
reventlog_clear
reventlog_numofentries
reventlog_s_openbmc
```
4. Run following commands to start your test.
```
[root@briggs01 testcase]# XCATTEST_CN=mid05tor12cn05 xcattest -b reventlog.bundle
```
5. Check the result under following directory
```
[root@briggs01 result]# pwd
/opt/xcat/share/xcat/tools/autotest/result
[root@briggs01 result]# vi failedcases.20180201192605
```

#### Manually cases 


The test cases is given according to the reventlog' help information for machines managed by openbmc. 