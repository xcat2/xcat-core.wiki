# Test design of xCAT Terraform Provider (phase 1)

## Upstream documents

* [Source code of xCAT Terraform Provider](https://github.ibm.com/yangsbj/terraform-provider-xcat)
* [xCAT Terraform Provider quick start](https://github.ibm.com/yangsbj/terraform-provider-xcat#xcat-terraform-provider)
* [Minidesign of xcat Terraform Provider](https://github.ibm.com/yangsbj/terraform-provider-xcat/wiki/minidesign-of-xcat-Terraform-Provider(for-xCAT-2.15-release))
* [How to apply and orchestrate compute instances from a xCAT cluster with Terraform](https://github.ibm.com/yangsbj/terraform-provider-xcat/wiki/How-to-apply-and-orchestrate-compute-instances-from-a-xCAT-cluster-with-Terraform%3F)
* [Terraform official portal](https://www.terraform.io/)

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
# chdef xtpbogusp9phyn1 groups=free usercomment=",ib=0,gpu=0" mtm=8335-GTC arch=ppc64le cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=x.x.x.x.x.x 
# chdef xtpbogusp9phyn2 groups=free usercomment=",ib=1,gpu=0" mtm=8335-GTC arch=ppc64le cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=x.x.x.x.x.x 
# chdef xtpbogusp9phyn3 groups=free usercomment=",ib=0,gpu=0" mtm=8335-GTB arch=ppc64le cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=x.x.x.x.x.x 
# chdef xtpbogusp9phyn4 groups=free usercomment=",ib=1,gpu=0" mtm=8335-GTB arch=ppc64le cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=x.x.x.x.x.x 
# chdef xtpbogusp9phyn5 groups=free usercomment=",ib=0,gpu=1" mtm=8335-GTB arch=ppc64le cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=x.x.x.x.x.x 
# chdef xtpbogusp9phyn6 groups=free usercomment=",ib=1,gpu=1" mtm=8335-GTB arch=ppc64le cons=openbmc mgt=openbmc netboot=petitboot profile=compute bmc=x.x.x.x bmcpassword=xxx bmcusername=xxx mac=x.x.x.x.x.x 

# chdef xtpbogusx86phyn1 groups=free usercomment=",ib=0,gpu=0" mtm=7912AC1 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn2 groups=free usercomment=",ib=1,gpu=1" mtm=7912AC1 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn3 groups=free usercomment=",ib=0,gpu=0" mtm=7912AC2 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn4 groups=free usercomment=",ib=0,gpu=1" mtm=7912AC2 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn5 groups=free usercomment=",ib=1,gpu=0" mtm=7912AC2 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 
# chdef xtpbogusx86phyn6 groups=free usercomment=",ib=1,gpu=1" mtm=7912AC2 arch=x86_64 cons=ipmi mgt=ipmi netboot=xnba profile=compute 


# chdef xtpbogusn1 groups=free usercomment="," arch=x86_64 cons=kvm mac=x.x.x.x.x.x mgt=kvm netboot=xnba profile=compute vmhost=xxx
# chdef xtpbogusn1 groups=free usercomment="," arch=x86_64 cons=kvm mac=x.x.x.x.x.x mgt=kvm netboot=xnba profile=compute vmhost=xxx
# chdef xtpbogusn1 groups=free usercomment="," arch=x86_64 cons=kvm mac=x.x.x.x.x.x mgt=kvm netboot=xnba profile=compute vmhost=xxx
```


## Test Scope

## Basic Function test

Basic function test include customer apply, update, free compute instance and get configuration of each compute instance. 

### ``apply`` function test

#### case 1 
 
Apply full 

 