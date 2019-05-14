# Test design of xCAT Terraform Provider (phase 1)

## Upstream documents

* [Source code of xCAT Terraform Provider](https://github.ibm.com/yangsbj/terraform-provider-xcat)
* [xCAT Terraform Provider quick start](https://github.ibm.com/yangsbj/terraform-provider-xcat#xcat-terraform-provider)
* [Minidesign of xcat Terraform Provider](https://github.ibm.com/yangsbj/terraform-provider-xcat/wiki/minidesign-of-xcat-Terraform-Provider(for-xCAT-2.15-release))
* [How to apply and orchestrate compute instances from a xCAT cluster with Terraform](https://github.ibm.com/yangsbj/terraform-provider-xcat/wiki/How-to-apply-and-orchestrate-compute-instances-from-a-xCAT-cluster-with-Terraform%3F)
* [Terraform official portal](https://www.terraform.io/)
* Some attributes definition of node in xCAT DB
    ```
    disksize:       The size of the disks for the node in GB.
    memory:         The size of the memory for the node in MB.
    cputype:        The cpu model name for the node.
    cpucount:       The number of cpus for the node.
    ```

## The prelimit of xCAT Terraform Provider in xCAT 2.15

* Terraform downloading(x86_64 version will download from Terraform offical web, ppcle version will be downloaded from xcat.org)
* xCAT Terraform Provider downloading(Both x86_64 and ppcle version will be downloaded from xcat.org)
* xCAT API service(There are pip and container version finally, But in 2.15, just recommend to use pip version)
* xCAT(There are rpm and container version, in 2.15, just recommend to use rpm version)
* There is no user authentication in 2.15. The terraform user can operate xCAT API service directly for other purpose. Authentication will be covered in later xCAT version.

## Test environment set up (in 2.15)

|product component|location|ip|remark|
|-------|-------|------|------|
|xCAT Terraform provider|node1|10.x.x.1|binary used directly|
|xCAT API provider|node2|10.x.x.2|pip installation|
|xCAT|node3|10.x.x.3|rpm installation|
|nodes poll|2 real nodes|10.x.x.4-5|need to cover provision test|

All configuration about xCAT cluster must be done ahead.

* xCAT installation

* Create the user account in ``password`` table on xCAT MN ahead by admin

```
# chtab key=system passwd.username=xtpu1 passwd.password=cluster token=xxxxx
# chtab key=system passwd.username=xtpu2 passwd.password=cluster token=xxxxx
# chtab key=system passwd.username=xtpu3 passwd.password=cluster token=xxxxx
```

* Define all kinds of node xCAT Terraform Provider supported in xCAT DB ahead. At least there is two real nodes to test provision in parallel. The other else nodes can be bogus nodes.

```
# chdef xtpbogusp9phyn1 groups=free usercomment=",ib=0,gpu=0" mtm=8335-GTC arch=ppc64le disksize=200 memory=256 cputype="POWER9 (raw), altivec supported" cpucount=32 ip=100.50.20.1 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=x.x.x.x.x.x 
# chdef xtpbogusp9phyn2 groups=free usercomment=",ib=0,gpu=0" mtm=8335-GTB arch=ppc64le disksize=200 memory=256 cputype="POWER9 (raw), altivec supported" cpucount=32 ip=100.50.20.2 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=x.x.x.x.x.x 
# chdef xtpbogusp9phyn3 groups=free usercomment=",ib=1,gpu=0" mtm=8335-GTB arch=ppc64le disksize=200 memory=256 cputype="POWER9 (raw), altivec supported" cpucount=32 ip=100.50.20.3 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=mac=E9.83.35.EB.20.03
# chdef xtpbogusp9phyn4 groups=free usercomment=",ib=0,gpu=1" mtm=8335-GTB arch=ppc64le disksize=200 memory=256 cputype="POWER9 (raw), altivec supported" cpucount=32 ip=100.50.20.4 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=mac=E9.83.35.EB.20.04
# chdef xtpbogusp9phyn5 groups=free usercomment=",ib=1,gpu=1" mtm=8335-GTB arch=ppc64le disksize=200 memory=256 cputype="POWER9 (raw), altivec supported" cpucount=32 ip=100.50.20.5 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=mac=E9.83.35.EB.20.05
# chdef xtpbogusp9phyn6 groups=free usercomment=",ib=0,gpu=1" mtm=8335-GTB arch=ppc64le disksize=300 memory=256 cputype="POWER9 (raw), altivec supported" cpucount=32 ip=100.50.20.6 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=mac=E9.83.35.EB.20.06
# chdef xtpbogusp9phyn7 groups=free usercomment=",ib=0,gpu=1" mtm=8335-GTB arch=ppc64le disksize=400 memory=128 cputype="POWER9 (raw), altivec supported" cpucount=32 ip=100.50.20.7 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=E9.83.35.EB.20.07
# chdef xtpbogusp9phyn8 groups=free usercomment=",ib=0,gpu=1" mtm=8335-GTB arch=ppc64le disksize=400 memory=64 cputype="POWER9 (raw), altivec supported" cpucount=32 ip=100.50.20.8 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=E9.83.35.EB.20.08
# chdef xtpbogusp9phyn9 groups=free usercomment=",ib=0,gpu=1" mtm=8335-GTB arch=ppc64le disksize=400 memory=64 cputype="POWER8 (raw), altivec supported" cpucount=20 ip=100.50.20.9 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=E9.83.35.EB.20.09
# chdef xtpbogusp9phyn10 groups=free usercomment=",ib=0,gpu=1" mtm=8335-GTB arch=ppc64le disksize=400 memory=64 cputype="POWER9 (raw), altivec supported" cpucount=16 ip=100.50.20.10 cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=E9.83.35.EB.20.10



# chdef xtpbogusx86phyn1 groups=free usercomment=",ib=0,gpu=0" mtm=7912AC1 arch=x86_64 disksize=400 memory=64 cputype="POWER9 (raw), altivec supported" cpucount=16 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn2 groups=free usercomment=",ib=1,gpu=1" mtm=7912AC1 arch=x86_64  disksize=400 memory=64 cputype="POWER9 (raw), altivec supported" cpucount=16  cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn3 groups=free usercomment=",ib=0,gpu=0" mtm=7912AC2 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn4 groups=free usercomment=",ib=0,gpu=1" mtm=7912AC2 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn5 groups=free usercomment=",ib=1,gpu=0" mtm=7912AC2 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn6 groups=free usercomment=",ib=1,gpu=1" mtm=7912AC2 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 

# chdef xtprealp8vm1 groups=free usercomment=',ib=1,gpu=0" arch=x86_64 cons=kvm mac=x.x.x.x.x.x mgt=kvm netboot=xnba profile=compute vmhost=xxx
# chdef xtprealx86vm1 groups=free usercomment="," arch=x86_64 cons=kvm mac=x.x.x.x.x.x mgt=kvm netboot=xnba profile=compute vmhost=xxx
```


## Test Scope

## Basic Function test

Basic function test include customer apply, update, free compute instance and get configuration of each compute instance. 

### ``apply`` function test

#### case 1 
 
Apply full 

 