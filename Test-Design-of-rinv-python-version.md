# Test Design of `rinv` python version

## Introduction

This document provides an overview of test of command rinv that is conducted on the IBM Witherspoon Physical Machine. This test plan is intended for the use of xCAT FVT team.

The test is against xCAT version 2.13.11. The build of xCAT will be picked up from the xcat.org 

## Overview of xCAT FVT

### Test Software Requirements

    Operating System ：Red Hat Enterprise Linux Server release 7.4

### Other Softwares

    xCAT 2.13.11

### Test Hardware Requirements

    MN: any machines with latest xcat installed
    CN: Witherspoon node (p9)

## xCAT Test  Detail Section 

### Test environment preparation
    
 * new OpenBMC python version rpm installation steps:

   * Use yum install gcc and python-devel.ppc64le:
     ```
     yum install -y gcc python-devel.ppc64le 
     ```
   * Install pip refer to https://pip.pypa.io/en/stable/installing/. Use pip to install gevent, greenlet, certifi, chardet, idna, urllib3, requests:
     ```
     pip install gevent greenlet certifi chardet idna urllib3 requests
     ```
   * Download and install xCAT-openbmc-py-2.13.10-snap201801250418.noarch.rpm:
     ```
     wget http://xcat.org/files/xcat/xcat-dep/2.x_Linux/beta/xCAT-openbmc-py-2.13.10-snap201801250418.noarch.rpm
     yum localinstall -y xCAT-openbmc-py-2.13.10-snap201801250418.noarch.rpm
     ```
   * enable OpenBMC python version:
     ```
     export XCAT_OPENBMC_PYTHON=YES
     ```
### Test cases

#### Automation cases
We have rinv automation cases in file cases0, cases2 under /opt/xcat/share/xcat/tools/autotest/testcase/rinv. After you install xcat-test, you will find the file.
```
[root@briggs01 rinv]# pwd
/opt/xcat/share/xcat/tools/autotest/testcase/rinv
[root@briggs01 rinv]# ls
cases0  cases2
```

The steps to run automation cases.
1. Install xcat-test on your testing nodes
2. Define node. The node's definition should have bmc's ip. BMC should work correctly.
3. create rinv cases bundle file by yourself.
```
[root@briggs01 bundle]# pwd
/opt/xcat/share/xcat/tools/autotest/bundle
[root@briggs01 bundle]# cat rinv.bundle
rinv_h
rinv_v
rinv_help
rinv_errorcommand
rinv_serial
rinv_model
rinv_firm
rinv_all
rinv_mixnode
rinv_cpu
rinv_dimm
rinv_check_active_fw_count
rinv_check_active_fw_count_verbose
rinv_wrongbmcpasswd
```
3. Run following commands to start your test.
```
[root@briggs01 testcase]# XCATTEST_CN=mid05tor12cn05 xcattest -b rinv.bundle
```
4. Check the result under following directory
```
[root@briggs01 result]# pwd
/opt/xcat/share/xcat/tools/autotest/result
[root@briggs01 result]# vi xcattest.log.20180204054757
```

#### Manual cases (Notice: by 2.13.11, the automation cases cover all the options in following help information. FVT doesn't need to run manual cases at the moment)
The test cases is given according to the rinv' help information for machines managed by openbmc.

OpenPOWER (OpenBMC) server specific:
       rinv <noderange> [model|serial|firm|cpu|dimm|all] [-V|--verbose]

#### Test case 1
  Check if rinv -h or --help could display help information for openbmc.
  1. Run rinv -h or rinv --help 
  2. Expected output should be help information.

#### Test case 2
  Check if rinv noderange model could retrieves the machine's model number.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rinv nodegrange model 
  3. Expected output should be the node's model information.

#### Test case 3
  Check if rinv noderange serial could retrieves the machine's serial number.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rinv nodegrange serial 
  3. Expected output should be the node's serial information.

#### Test case 4
  Check if rinv noderange firm could retrieves the machine's firmware version.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rinv nodegrange firm 
  3. Expected output should be the node's firmware version.

#### Test case 5
  Check if rinv noderange cpu could retrieves the machine's firmware version.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rinv nodegrange firm 
  3. Expected output should be the node's firmware version.

#### Test case 6
  Check if rinv noderange dimm could retrieves the machine's dual in-line memory module information.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rinv nodegrange dimm
  3. Expected output should be the node's dual in-line memory module information.

#### Test case 7
  Check if rinv noderange all could retrieves the machine's all information include cpu, memory, power etc.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rinv nodegrange all
  3. Expected output should be the node's all information.

#### Test case 8
  Check if rinv noderange all -V / --verbose could retrieves the machine's all information in verbose format.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rinv nodegrange all -V/ --verbose
  3. Expected output should be the node's verbose information.

#### Test case 9
  Check if rinv noderange false_value.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rinv nodegrange false_value
  3. Expected output should be warning message.
