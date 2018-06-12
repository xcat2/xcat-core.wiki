## Introduction

This document provides an overview of test  environment variables in osimage definition files. This test plan is intended for the use of xCAT FVT team.

The test is against xCAT version 2.14.2. The build of xCAT will be picked up from the xcat.org 

The xcat inventory osimage design is under https://github.com/xcat2/xcat-inventory/pull/45

### Affected attributes
The follow attributes in xcat osimage inventory file might include other files by #INCLUDE:xxxxx# :

    package_selection. pkglist
    package_selection. otherpkglist
    template
    diskpartitionspec
    filestosync
    genimgoptions.postinstall
    genimgoptions. exlist

According to the attributes in osimage inventory file. The attributes in osimage definition could be tested
```
   pkglist
   otherpkglist
   template
   partitionfile
   synclists   
   postinstall
   exlist
```

### Test steps
1. create a yaml file
```
cat test.osimage.yaml
osimage:
  test.osimage:
    basic_attributes:
      arch: ppc64le
      distribution: rhels7.5
      osdistro: rhels7.5-ppc64le
      osname: Linux
    filestosync: {{GITREPO}}/synclist
    deprecated:
      comments: rhels7.5,ist,cida-396.27,mofed-3-2.2.2.5
    genimgoptions:
      permission: '755'
      postinstall: {{GITREPO}}/MOFED.postinstall,{{GITREPO}}/CSM.postinstall,{{GITREPO}}/compute.postinstall
      rootimgdir: /install/custom/test.osimage
    imagetype: linux
    package_selection:
      otherpkgdir: {{SWDIR}}/otherpkgdir/
      otherpkglist: {{GITREPO}}/otherpkglist/test1.otherpkglist,{{GITREPO}}/otherpkglist/test2.otherpkglist,
      pkgdir: {{SWDIR}}/pkgdir/
      pkglist: {{GITREPO}}/pkglist/test1.pkglist,{{GITREPO}}/pkglist/test2.pkglist
    provision_mode: netboot
    role: compute
schema_version: '1.0'


```