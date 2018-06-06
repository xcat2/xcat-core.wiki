## Introduction

This document provides an overview of test  for export/import the files included (##INCLUDE##) in osimage customized files in osimage definition. This test plan is intended for the use of xCAT FVT team.

The test is against xCAT version 2.14.2. The build of xCAT will be picked up from the xcat.org 

The xcat inventory osimage design is under https://github.com/xcat2/xcat-core/wiki/the-mini-design-of-xcat-inventory-export-and-import-for-osimage

###The attributes in osimage which might include files.
The follow attributes in xcat osimage inventory file might include other files by #INCLUDE:xxxxx# :

    package_selection. pkglist
    package_selection. otherpkglist
    template
    diskpartitionspec
    filestosync
    genimgoptions.postinstall
    genimgoptions. exlist

The test case will cover following test scenarios for ##INCLUDE## usage in files
####1. A normal file which has one #INCLUDE in the file, the included file is a normal file which has no INCLUDE in the file.
####2. A normal file which has several #INCLUDE in the file, the included files are normal file which has no INCLUDE in the files.
####3. A normal file which has one #INCLUDE in the file, the included file is a normal file which has one INCLUDE in the file, the second included file has one INCLUDE in the file. The last file has no INCLUDE in the file.
####4. A normal file which has one #INCLUDE in the file, the included file is a normal file which has one INCLUDE in the file, the second included file has one INCLUDE in the file. The last INCLUDE includes the first file.
####5. A normal file which has one INCLUDE in the file. The included file is specified by absolute path.
####6. A normal file which has one INCLUDE in the file. The included file is specified by relative path.
####7. A normal file which has one INCLUDE int the file. The included file is under /opt/xcat/share/xcat/install.


## Test Cases 




### Test case 1: export 1 specified osimage
Test steps: 
1. Define a customized osimage defintion.
2. Run "xcat-inventory export -t osimage -o rhels7.4sp1-x86_64-netboot-compute --format yaml --path //opt/inventory/site/osimage/"
3. Check if the yaml file and the files directory tree is created.
```
[root@c910f03c05k21 osimage]# xcat-inventory export -t osimage -o rhels7.4sp1-x86_64-netboot-compute --format yaml --path //opt/inventory/site/osimage/
[root@c910f03c05k21 osimage]# cat /opt/inventory/site/osimage/rhels7.4sp1-x86_64-netboot-compute/definition.yaml
osimage:
  rhels7.4sp1-x86_64-netboot-compute:
    basic_attributes:
      arch: x86_64
      distribution: rhels7.4sp1
      osdistro: rhels7.4sp1-x86_64
    genimgoptions:
      exlist: /opt/inventory/site/osimage/rhels7.4sp1-x86_64-netboot-compute/compute.rhels7.x86_64.exlist
      postinstall: /opt/inventory/site/osimage/rhels7.4sp1-x86_64-netboot-compute/compute.rhels7.x86_64.postinstall
      rootimgdir: /install/netboot/rhels7.4sp1/x86_64/compute
    imagetype: linux
    package_selection:
      otherpkgdir: /install/post/otherpkgs/rhels7.4sp1/x86_64
      otherpkglist: /opt/inventory/site/osimage/rhels7.4sp1-x86_64-netboot-compute/compute.rhels7.x86_64.otherpkglist
      pkgdir: /install/rhels7.4sp1/x86_64
      pkglist: /opt/inventory/site/osimage/rhels7.4sp1-x86_64-netboot-compute/compute.rhels7.x86_64.pkglist
    provision_mode: netboot
    role: compute
    scripts:
      postbootscripts: config_cuda
      postscripts: confignetwork
schema_version: '1.0'

[root@c910f03c05k21 osimage]# tree /opt/inventory/site/osimage/rhels7.4sp1-x86_64-netboot-compute
/opt/inventory/site/osimage/rhels7.4sp1-x86_64-netboot-compute
├── config_cuda
├── confignetwork
├── definition.yaml
└── opt
    └── inventory
        └── site
            └── osimage
                └── rhels7.4sp1-x86_64-netboot-compute
                    ├── compute.rhels7.x86_64.exlist
                    ├── compute.rhels7.x86_64.otherpkglist
                    ├── compute.rhels7.x86_64.pkglist
                    └── compute.rhels7.x86_64.postinstall

5 directories, 7 files
```

### Test case 2: export several specified osimages
Test steps: 