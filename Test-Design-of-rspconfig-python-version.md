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
   ```
   http://xcat-docs.readthedocs.io/en/latest/references/coral/cluster_mgmt/scalability/python/install/rpm.html
   ```

 * enable OpenBMC python version:
   ```
   export XCAT_OPENBMC_PYTHON=YES
   ```
### Test cases

#### Automation cases
We have some rspconfig automation cases in file cases0 under /opt/xcat/share/xcat/tools/autotest/testcase/rspconfig. After you install xcat-test, you will find the file.
```
[root@briggs01 rspconfig]# pwd
/opt/xcat/share/xcat/tools/autotest/testcase/rspconfig
[root@briggs01 rspconfig]# ls
cases0
```

The steps to run automation cases.
1. Install xcat-test on your testing nodes
2. Define node. The node's definition should have bmc's ip. BMC should work correctly.
3. create rspconfig cases bundle file by yourself.
```
[root@briggs01 bundle]# pwd
/opt/xcat/share/xcat/tools/autotest/bundle
[root@briggs01 bundle]# cat rspconfig.bundle
rspconfig_set_ip
rspconfig_ip_invalid
rspconfig_ip_null
rspconfig_set_netmask
rspconfig_netmask_invalid
rspconfig_set_gateway
rspconfig_gateway_invalid
rspconfig_node_invalid
rspconfig_list_all
rspconfig_list_gateway
rspconfig_list_ip
rspconfig_list_netmask
rspconfig_list_vlan
rspconfig_noderange_invalid
rspconfig_set_all_invalid
rspconfig_set_vlan
rspconfig_set_vlan_invalid
rspconfig_set_hostname_equal_star_with_bmc_is_ip
rspconfig_set_hostname_equal_star_with_bmc_is_hostname
rspconfig_get_hostname
rspconfig_hostname_with_error_input
rspconfig_set_hostname
rspconfig_set_admin_passwd_with_error_input
rspconfig_set_admin_passwd_with_error_origin_password
rspconfig_sshcfg_with_error_input
```
4. Run following commands to start your test.
```
[root@briggs01 testcase]# XCATTEST_CN=mid05tor12cn05 xcattest -b rspconfig.bundle
```
5. Check the result under following directory
```
[root@briggs01 result]# pwd
/opt/xcat/share/xcat/tools/autotest/result
[root@briggs01 result]# vi failedcases.20180201192605
```

#### Manually cases 


The test cases is given according to the reventlog' help information for machines managed by openbmc. 

