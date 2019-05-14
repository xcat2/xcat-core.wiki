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

## Test environment set up

|product component|location|ip|remark|
|-------|-------|------|------|
|xCAT Terraform provider|node1|10.x.x.1|binary used directly|
|xCAT API provider|node2|10.x.x.2|pip installation|
|xCAT|node3|10.x.x.3|rpm installation|

## Test Scope

## Basic Function test

Basic function test include customer apply, update, free compute instance and get configuration of each compute instance. 

### 
 