## Introduction

This document provides an overview of test  for support environment variables in osimage inventory file and osimage related files under source control . This test plan is intended for the use of xCAT FVT team.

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