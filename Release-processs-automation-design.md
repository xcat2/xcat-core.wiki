# Introduction
This documentation describes to automate some of the release process steps to reduce the manual work when xCAT is released. 

# Thoughts to automate

When we release candidate build,  generally we do preparation work, then run the test, if the test passes, we update some documentation to finish the release process. The automation process will have 2 parts. One is before the test, the other one is after the test. So, the new release process have following steps.

## 1. Review issue list (Manually)
## 2. Prepare release note (Manually)
## 3. Update xCAT2 Release Information (Automatically)
```
[root@nn release]# cat prebuild
#Before do candidate build, update xCAT release information.

#git checkout <new_branch>
#sed -i s/$new_release/$old_release/g docs/source/conf.py
#git add docs/source/conf.py

#add new lines to docs/source/overview/xcat2_release.rst
#git add docs/source/overview/xcat2_release.rst

#git commit docs/source/conf.py docs/source/overview/xcat2_release.rst -m "update for xCAT 2.x.x release "
```
## 4 merge master branch to xCAT 2.X branch (Manually)
## 5 Build xCAT RPM and DEB Package (Manually)
## 6 Overall Test against Relase build (Manually)
## 7 Update xcat.org and all documentation (Automatically)
```
[root@nn release]# cat afterbuild
#Section 1
#To update index and download page in xcat.org

# git checkout <new_branch>
# sed -i s/$current_release/$new_release/g download.html
# sed -i s/$old_release/$current_release/g download.html

# add one line for the next release in about line 43 in index.html
# git add download.html index.html
# git commit download.html index.html -m "update for xCAT 2.x release "

#Section 2
#To promote xCAT GA code to xcat.org

#ssh xcat.org -l xcat
#cd /var/www/xcat.org

//Note: 2.x is current release version
#promote_build.py --type=snap $current_build --link_latest --force

# cd /var/www/xcat.org/files/xcat/xcat-dep/2.x_Linux/

#find the latest xcat-dep package which has been verified
# ln -s xcat-dep-201707281008.tar.bz2 xcat-dep-$current_release-linux.tar.bz2

#cd /var/www/xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/
#ln -s  xcat-dep-ubuntu-201707281008.tar.bz2 xcat-dep-2.13.8-ubuntu.tar.bz2

## Bump version
#git checkout <new branch>
#edit version
#Edit README.rst
#git add Version README.rst -m "update for xCAT XXX release"
#git commit


##tag 
#git checkout 2.14
   #git pull upstream 2.14
   #git push origin 2.14 
   #git tag -a 2.14.<x> -m 'xCAT 2.14.<x> release' -f
   #git push --tags origin 2.14 -f
   #git push --tags upstream 2.14 -f
   #git ls-remote --tags ./.       # list tags in current repo
   #git ls-remote --tags           # list tags in remote repo
 
``

# 8 Sync xcat.org from master branch to stable branch of xcat.org repository (Manually)
# 9 Update xCAT Offical Portal server to obtain the latest pages. (Manually)
```
[root@server]#ssh 10.3.5.10 -l root
[root@ 10.3.5.10]#ssh xcat.org -l xcat
xcat@sense: cd /var/www/xcat.org
xcat@sense: git checkout stable 
xcat@sense: git pull
```

# 10 Edit the sidebar News in the Wiki on xCAT github, to add a new entry for current release.
# 11 Run process on https://github.com/xcat2/xcat-core/releases/new


This is the release process which can be referenced. 

# Release Process

Below are the step by step of release process. For all the automatical process, the parameter is the release number.

# 1 Preparation

* Review the issues list. Dev/Test verify pending Issues then move issues that will not be fixed to the next milestone.  （manually）

* Prepare xCAT Release Notes for the next release in [the Wiki on xCAT github](https://github.com/xcat2/xcat-core/wiki). (manually)

* Update [xCAT2 Release Information](http://xcat-docs.readthedocs.io/en/latest/overview/xcat2_release.html) 
（automatically）
   * Update line 64 of ``xcat-core/docs/source/conf.py`` to the xCAT version planned to release
   * Update ``xcat-core/docs/source/overview/xcat2_release.rst`` to include the latest release information

Notice: As we discussed, we only put release note link in the table, don't put all the details information in the table.
 
# 2 Build Release Candidate (Manually)

## 2.1 Merge all needed code from ``master`` branch to the target branch

* Open [related xCAT public github page](https://github.com/xcat2/xcat-core/compare)
* Modify ``base:xxx`` drop-down box to the target branch(i.e 2.13), and modify ``compare:xxx`` drop-down box to **master**.
* Click ``Create pull request`` buttom to pull a request.
* Set the title of pull request to ``merge from master to X.X branch for X.X.X release. (Y)``. ``Y`` is candidate build number. Taking build 2.13.8 RC2 for example, the title should be ``merge from master to 2.13 branch for 2.13.8 release. (2)``.
* Ask someone to review and merge this pull request.
  
## 2.2 Build xCAT RPM and DEB Package

**Note:We want to execute this in the same "minute" on both build servers so it ends up in the same directory with the same timestamp! If the clocks are off, sync the time in both build server, run** ``ntpdate 10.0.0.101``.

* login build server ``c910f02c07p02`` to trigger RPM build 
```
-bash-4.1$ ssh 10.2.7.2 -l root         //please contact FVT for password
[root@c910f02c07p02 ~]#crontab -e
....
# For release builds
15 7 * * * /media/xcat/build/xcat2_autobuild/dailybuild_linux.sh xcat2 2.13   //enable this line, change the time if needed
....
```

* login build server ``c910f02c07p03`` to trigger DEB build 
```
-bash-4.1$ ssh 10.2.7.3 -l root         //please contact FVT for password
[root@c910f02c07p02 ~]#crontab -e
....
15 7 * * * /media/xcat/build/xcat2_autobuild/dailybuild_debian.sh xcat2 2.13    //enable this line, change the time if needed
....
```
* Make sure generate expected packages in GPFS
```
[root@server]# mount
.....
c910gpfs02:/gpfs/cnfs01/data/xcat on /home/gpfs type nfs (rw,vers=4,addr=10.0.0.122,clientaddr=10.2.2.30)

[root@server]# ls -lrt /home/gpfs/build/xcat2_autobuild_daily_builds
....
drwxr-xr-x 4 root root 512 Oct 24 04:42 20171024.0615
drwxr-xr-x 4 root root 512 Oct 25 04:42 20171025.0715

[root@server]# cat /home/gpfs/build/xcat2_autobuild_daily_builds/20171025.0615/build_status
linux_rpm_master SUCCESS
linux_debian_master SUCCESS
```

# 3 Overall Test against Relase build (Manually)

Please refer to [How to Test a xCAT Efix Snapshot Build](https://github.ibm.com/xcat2/team_process/blob/master/FVT/docs/steps_for_testing_xcat_efix_snap_build.md) to do overall test.

# 4 Update xCAT Offical Portal

## 4.1 Update xcat.org Web pages 

* Update [index](http://xcat.org//) and [download](http://xcat.org//download.html) page of [xCAT Offical Portal](http://xcat.org//) to include the next relese version in [xCAT github xcat.org repository](https://github.com/xcat2/xcat.org) ``master`` branch. (Automatically)

```
[root@xcat.org]# git checkout <new_branch>
[root@xcat.org]# sed -i s/2.13.8/2.13.9/g download.html         //2.13.8 is current release version.   2.13.9 is the next release version
[root@xcat.org]# sed -i s/2.13.7/2.13.8/g download.html         //2.13.7 is the last release version
[root@xcat.org]# vi index.html
# add one line for the next release in about line 43
[root@xcat.org]# git add download.html index.html
[root@xcat.org]# git commit download.html index.html -m "update for xCAT 2.13.8 release "
 ....
```
   
**Note: achieve above steps by pulling request to** [xCAT github xcat.org repository](https://github.com/xcat2/xcat.org). Reference example [update for xCAT 2.13.8 release](https://github.com/xcat2/xcat.org/pull/77/files)

* Sync above change from ``master`` branch to ``stable`` branch of ``xcat.org`` repository (Manually)

   * Open [related xcat.org github page](https://github.com/xcat2/xcat.o6天肉4rg/compare)
   * Modify ``base:xxx`` drop-down box to **stable** and modify ``compare:xxx`` drop-down box to **master**.
   * Click ``Create pull request`` buttom to pull a request.
   * Set the title of pull request to ``Merge master to stable branch for 2.13.8 release ``. 
   * Ask someone to review and merge this pull request.

* Update xCAT Offical Portal server to obtain the latest pages.(Manually)

```
[root@server]#ssh 10.3.5.10 -l root
[root@ 10.3.5.10]#ssh xcat.org -l xcat
xcat@sense: cd /var/www/xcat.org
xcat@sense: git checkout stable 
xcat@sense: git pull
```

* Open [index](http://xcat.org//) and [download](http://xcat.org//download.html) page to check if the changes does work.


## 4.2 Promote xCAT GA code to xcat.org

### 4.2.1 Promote xcat-core (Automatically)

Taking promote 2.13.8 GA xcat-core for example:

```
[root@server]#ssh 10.3.5.10 -l root
[root@ 10.3.5.10]#ssh xcat.org -l xcat
xcat@sense: cd /var/www/xcat.org

//Note: 2.13.8 is current release version
xcat@sense:./promote_build.py --debug --type=snap 2.13.8 --link_latest --force
#Verify that it found the correct snap-shot build to promote. 
#If things looks good, rerun the above without the --debug to actually make the promote happen.
#You may need to encounter interactive interface 2 times.

xcat@sense:./promote_build.py --type=snap 2.13.8 --link_latest --force
```

### 4.2.2 Promote xcat-dep (Manually)

Taking promote 2.13.8 GA xcat-dep for example:

* For linux

```
[root@server]#ssh 10.3.5.10 -l root
[root@ 10.3.5.10]#ssh xcat.org -l xcat
xcat@sense: cd /var/www/xcat.org/files/xcat/xcat-dep/2.x_Linux/

#find the latest xcat-dep package which has been verified
xcat@sense: ln -s xcat-dep-201707281008.tar.bz2 xcat-dep-2.13.8-linux.tar.bz2
```
* For ubuntu

```
[root@server]#ssh 10.3.5.10 -l root
[root@ 10.3.5.10]#ssh xcat.org -l xcat
xcat@sense: cd /var/www/xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/

#find the latest xcat-dep package which has been verified
xcat@sense: ln -s  xcat-dep-ubuntu-201707281008.tar.bz2 xcat-dep-2.13.8-ubuntu.tar.bz2
```


**[NOTE] Do steps listed in 7.1 here**

# 5 Update xCAT Official Document Website -- RTD   (removed)

* open page http://readthedocs.org/projects/xcat-docs/versions/

* Find the new release, click on ``Edit`` button and check the ``Active`` checkbox. Save. The new release should be the same as ``stable``.

![xcat release process pic1](https://github.ibm.com/xcat2/team_process/blob/master/FVT/pictures/xcat_release_process_pic1.png)

* Click on the ``Builds`` button at the top of the page and wait for the new version of the documentation to finish building. Should get the ``Passed`` state.

![xcat release process pic2](https://github.ibm.com/xcat2/team_process/blob/master/FVT/pictures/xcat_release_process_pic2.png)


# 6 Update xCAT Github

* Edit the sidebar ``News`` in [the Wiki on xCAT github](https://github.com/xcat2/xcat-core/wiki), to add a new entry for current release. （Manually）

* open https://github.com/xcat2/xcat-core/blob/master/Version, bump the xCAT version number and direct commit this change to master branch. Taking 2.13.8 release for example, change the page from ``2.13.8`` to ``2.13.9``. (Automatically)

* Edit [the README.rst page](https://github.com/xcat2/xcat-core/blob/master/README.rst) to add one line for the latest release. Taking 2.13.8 release for example: (Automatiacally)


```
xCAT
----

xCAT is a toolkit for the deployment and administration of clusters.

Documentation
-------------

Latest xCAT documentation is available at: http://xcat-docs.readthedocs.io/en/latest/

`document for xCAT 2.13.8 <http://xcat-docs.readthedocs.io/en/2.13.8/>`_
```

# 7 Tag for release 

## 7.1 Tag the Release on GitHub Web Page（discuss??）

* open page https://github.com/xcat2/xcat-core/releases/new

* Edit the page. Taking 2.13.8 for example:
 
   * Enter **2.13.8** to ``Tag version`` input box 
   * Choose 2.13 in ``@ target`` dorp-down box
   * Enter **2.13.8** to ``release title`` input box
   * Enter some description in ``Describe this release`` input box. please refer to [2.13.8 release page](https://github.com/xcat2/xcat-core/releases)
   
 ## 7.2 Tag Code on the Release Branch  (Automatically)
 
 Take 2.14.x for example:
 
 ```
    #git checkout 2.14
    #git pull upstream 2.14
    #git push origin 2.14 
    #git tag -a 2.14.<x> -m 'xCAT 2.14.<x> release' -f
    #git push --tags origin 2.14 -f
    #git push --tags upstream 2.14 -f
    #git ls-remote --tags ./.       # list tags in current repo
    #git ls-remote --tags           # list tags in remote repo
 ```

# 8 Precheck for all release process (Already done)

* To check ``Release Page`` in [xCAT github](https://github.com/xcat2/xcat-core/releases) 

* To check ``Release News`` in [xCAT github WIKI Page](https://github.com/xcat2/xcat-core/wiki) 

* To check ``Release News`` in [xCAT org](http://xcat.org//) 

* To check ``xcat-core`` and ``xcat-dep`` in [xCAT org download page](http://xcat.org//download.html) ``Release Builds (Stable)`` section
  * To check ``Release Builds (Stable)`` section was switched to the current release version
  * Try to down load ``xcat-core`` in ``Linux - RPM Packages`` section, untar the build, open ``buildinfo`` file to check if the pachage is correct.
  * Try to down load ``xcat-core`` in ``Linux - Debian Packages`` section, untar the build, open ``buildinfo`` file to check if the pachage is correct.
  * To check ``Development Builds`` section was switched to the next release version
  * To check ``xcat-dep-2.13.x-linux.tar.bz2`` in [xCAT dependency package download page for linux](https://xcat.org/files/xcat/xcat-dep/2.x_Linux/?C=M;O=D) is correct
  * To check ``xcat-dep-2.13.x-ubuntu.tar.bz2`` in [xCAT dependency package download page for ubuntu](https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/?C=M;O=D) is correct
  
* To check [release information page](http://xcat-docs.readthedocs.io/en/latest/overview/xcat2_release.html) in xCAT Offical Documents Web site.

* To check below 3 links in xCAT RTD, to make sure including correct documents
   * http://xcat-docs.readthedocs.io/en/latest/overview/xcat2_release.html
   * http://xcat-docs.readthedocs.io/en/<current_release_version>/overview/xcat2_release.html
   * http://xcat-docs.readthedocs.io/en/<the_last_release_version>/overview/xcat2_release.html

* To check the [Readme page](https://github.com/xcat2/xcat-core/blob/master/README.rst) in xCAT github. This page may not be updated very quickly.

* To check the xCAT installation packages download links in xCAT release Notes is correct.

# 9 Send Email to Announce Release (Manually)

There are 2 mails need to send to announce release, one for ``xCAT Users Mailing list`` and one for some important people.

* The mail template sent to  ``xCAT Users Mailing list``

```
title :  xCAT 2.13.7 is released

To :  xCAT Users Mailing list <xcat-user@lists.sourceforge.net>

Hi All
 
xCAT 2.13.4 has been released today, for details see: https://github.com/xcat2/xcat-core/wiki/XCAT_2.13.4_Release_Notes
Thanks.

xCAT Team
```

* The mail template sent to  important people

```
title :  xCAT 2.13.7 is released

To : Mark Perez <markprez@us.ibm.com>, Janet Ellsworth, Tom Liebsch <tliebsc@us.ibm.com>, Jayesh Patel, Mike Trantow, David Shapiro <deshap@us.ibm.com>, John Lemek, Ralph Bellofatto

cc: xCAT ALL, Jerry Malgieri <gmalgier@us.ibm.com>, Xiao Peng Wang <wxp@cn.ibm.com>, Victor Hu <vhu@us.ibm.com>

Hi All,
 
We released xCAT 2.13.4 today. Thank you very much for your great support!
 
Please see the release note for the details.
https://github.com/xcat2/xcat-core/wiki/XCAT_2.13.4_Release_Notes

Best Regards!

xCAT Team
```