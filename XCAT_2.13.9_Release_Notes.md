# 2.13.9 Pre Release Notes (GA Date: ~~12/15/17~~ Target: 12/18/17)

## Highlighted Functions and Changes in Behavior

### Features

#### Highlighted Functions

* xCAT configuration data export or import for version control
  * For node definitions, osimage, postscript
  
* goconserver to provide remote access to system consoles
  * an independent tool for accessing system consoles, provide the interface rcons, makegocons...

* OpenBMC support (Alpha level code)  
  * rspconfig to set OpenBMC ip/netmask/gateway/vlan
  * enhance the output of reventlog
  
* performance enhancement
  * deploy the performance test tool to real cluster quickly
  * collect the performance data about updatenode, pping...

* For hardware discovery
  * enhance "xcatprobe clusterstatus" tool to report cluster status
  * enhance xCAT-genesis-base to include all drivers installed on the host

* For cumulus switch
  * culumus switch OS update, license management
  * configuration store and recovery

* makehost/makedns enhancement

* verification cuda 9.1, mellanox OFED 4.2.1 on lastest P9 OpenPOWER server

#### Technical Preview for  **goconserver**(Beta) feature 
If you would like to try with **goconserver**(beta) - the new lightweight console server of xCAT, follow the below steps:

- Stop and disable **conserver** service on MN and all service nodes
    ```
    systemctl stop conserver
    systemctl disable conserver
    ```
- Download the latest **goconserver** package and install it on MN and all service nodes
    ```
    wget https://github.com/chenglch/goconserver/files/1558246/goconserver-0.1.0-snap201712140221.ppc64le.rpm.tar.gz
    tar xvfz goconserver-0.1.0-snap201712140221.ppc64le.rpm.tar.gz
    yum install goconserver-0.1.0-snap201712140221.ppc64le.rpm
    ```
And you could add this package into otherpkgs list of the osimage for service node.

- Define your compute node with as normal, and using **makegocons** to register compute nodes into **goconserver**. Then you could use **rcons** to access the console.
    ```
    # chdef cn01 conserver=sn01
    # makegocons cn01
    cn01: Created
    
    # rcons cn01
    ```

- Unregister the console for compute nodes
    ```
    makegocons -d cn01
    ```

**Known Issue**:
- Failed to start **goconserver** on service node, You could copy the certificate files to serivce node for a workaround.
    ```
    xdcp service /etc/xcat/cert/* /etc/xcat/cert/
    makegocons cn01
    ```

- Failed to register compute node into **goconserver**. 
If you start `goconserver` service before you running `makegocons`, **/etc/goconserver/server.conf** may not be generated successfully.
You can workaround it with below steps:
    ```
    systemctl stop goconserver
    makegocons cn01
    ```
- **conserver** is started on service node when restarting *xcatd* (node reboot, xCAT upgrade, etc), and it will cause duplicate console session for compute nodes. Just to stop *conserver* manually.
    ```
    systemctl stop conserver
    ```

Note: 
To switch back to **conserver**, just follow below steps:

    ```
    makegocons -d
    systemctl stop goconserver
    systemctl start conserver
    systemctl enable conserver
    makeconservercf
    ```


## xCAT Documentation

xCAT documentation is hosted on ReadTheDocs:  http://xcat-docs.readthedocs.io/

## Download xCAT

* xcat-core  

  - RHEL/SLES - [xcat-core-2.13.9-linux.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Linux/xcat-core/xcat-core-2.13.9-linux.tar.bz2)
  - Ubuntu    - [xcat-core-2.13.9-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-core/2.13.x_Ubuntu/xcat-core/xcat-core-2.13.9-ubuntu.tar.bz2)


* xcat-dep 

  - RHEL/SLES - [xcat-dep-2.13.9-linux.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.13.9-linux.tar.bz2)   
  - Ubuntu - [xcat-dep-2.13.9-ubuntu.tar.bz2](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.13.9-ubuntu.tar.bz2) 

## Test Environment
#### Hardware Platform and Operating Systems which have been verified:
| Hardware  Platform          | Operation System       | 
|-----------------------------|------------------------|
| IBM Power S822LC for HPC    |   RHEL 7.4             |  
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


## Restrictions and Known Issues 
[Issue #3513](https://github.com/xcat2/xcat-core/issues/3513) For the latest xCAT-genesis-base, the mlx4_en driver 2.2-1 (Feb 2014) is included, it can not support Mellanox Ethernet NIC that need driver newer than 2.2-1, for more information, please reference [build genesis locally with latest RH MN](https://github.com/xcat2/xcat-core/issues/3513) 

[Issue #3284](https://github.com/xcat2/xcat-core/issues/3284) While selinux on KVM host was reconfigured from `enforcing` to `disabled`, rpower failed to power previous created KVM guest on