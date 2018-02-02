# Test Design of `rbeacon` python version

## Introduction

This document provides an overview of test of command rbeacon that is conducted on the IBM Witherspoon Physical Machine. This test plan is intended for the use of xCAT FVT team.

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
The test cases are given according to the rbeacon' help information for machines managed by openbmc.

Usage: rbeacon <noderange> [on|off|stat] [-V|--verbose]
       rbeacon [-h|--help|-v|--version]

#### Test case 1
  Check if rbeacon -h or --help could display help information for openbmc.
  1. Run rbeacon -h or rbeacon --help 
  2. Expected output should be help information.

#### Test case 2
  Check if rbeacon -v or --version could display version information for openbmc.
  1. Run rbeacon -v or rbeacon --version 
  2. Expected output should be version information.

#### Test case 3
  Check if rbeacon noderange stat could gives status of a node or noderange.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rbeacon nodegrange stat.
  3. Expected output should be the node's status of a light on the front of the it.

#### Test case 4
  Check if rbeacon noderange on could turn on the light of a node or noderange.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rbeacon nodegrange on.
  3. Expected output should turn on the light on the front of the it.

#### Test case 5
  Check if rbeacon noderange off could turn off the light of a node or noderange.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rbeacon nodegrange off.
  3. Expected output should turn off the light on the front of the it.

#### Test case 6
  Check if rbeacon noderange blink could turn blink the light of a node or noderange.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rbeacon nodegrange blink.
  3. Expected output should turn blink of the light on the front of the it.

#### Test case 7
  Check if rbeacon noderange false_value could give warning message.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rbeacon nodegrange false_value.
  3. Expected output should give warning message.