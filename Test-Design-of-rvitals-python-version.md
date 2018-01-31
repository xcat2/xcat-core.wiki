# Test Design of `rvitals` python version

## Introduction

This document provides an overview of test of command rvitals that is conducted on the IBM Witherspoon Physical Machine. This test plan is intended for the use of xCAT FVT team.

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
The test cases is given according to the rvitals' help information for machines managed by openbmc.

｀｀｀
OpenPOWER (OpenBMC) specific:
      rvitals noderange [temp|voltage|wattage|fanspeed|power|leds|altitude|all]
｀｀｀
#### Test case 1
  Check if rvitals -h or --help could display help information for openbmc.
  1. Run rvitals -h or rvitals --help 
  2. Expected output should be help information.

#### Test case 2
  Check if  rvitals noderange temp could display the machine's temperature.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange temp 
  3. Expected output should be the node's temperature information.

#### Test case 3
  Check if  rvitals noderange temp could display the machine's temperature.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange temp 
  3. Expected output should be the node's temperature information.

#### Test case 4
  Check if  rvitals noderange voltage could display the machine's voltage.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange voltage 
  3. Expected output should be the node's power supply and VRM voltage readings.

#### Test case 5
  Check if  rvitals noderange wattage could display the machine's wattage information.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange wattage 
  3. Expected output should be the node's wattage information.

#### Test case 6
  Check if  rvitals noderange fanspeed could display the machine's fanspeed information.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange fanspeed 
  3. Expected output should be the node's fanspeed information.

#### Test case 7
  Check if  rvitals noderange power could display the machine's power information.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange power 
  3. Expected output should be the node's power information.

#### Test case 8
  Check if  rvitals noderange leds could display the machine's leds information.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange leds 
  3. Expected output should be the node's leds information.

#### Test case 9
  Check if  rvitals noderange altitude could display the machine's altitude information.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange altitude 
  3. Expected output should be the node's altitude information.

#### Test case 10
  Check if  rvitals noderange all could display the machine's all information.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange all
  3. Expected output should be the node's all information includes power, voltage ...etc.

#### Test case 11
  Check if  rvitals noderange false_value could give warning message.
  1. Define node. The node's definition should have bmc's ip. BMC should work correctly.
  2. Run rvitals noderange false_value.
  3. Expected output should be warning message.

