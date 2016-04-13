The mini-design of support new values for site.xcatdebugmode
============================================================

Background
----------

Currently, the site.xcatdebugmode support values are 0 1 or null. When site.xcatdebugmode=0 or site.xcatdebugmode value is null, then xcatdebugmode is off. When site.xcatdebugmode=1, the xcatdebugmode is on, the installer will halt for suse and ubuntu. After install xCAT on MN, the default action for xcatdebugmode is off. There is a need to add a new value to support logging the operation system installation without halt.

Planning Outputs
----------------

1. xCAT provides a batch of techniques to help user debug problems while using xCAT, especially on OS provision, such as collecting logs of the whole installation process and accessing the installing system via ssh, etc. These techniques will be enabled according to different xCAT debug levels specified by  "xcatdebugmode", currently supported values:

    xcatdebugmode=0: Only diagnose Log will be show in corresponding files.
    xcatdebugmode=1: Diagnose Log will be show in corresponding files and debug port will be opened.
    xcatdebugmode=2: SSH is supported while installing also with diagnose log show and debug port enable.

List of Supported OS. ::

    RHEL: 6.7 and above
    SLES: 11.4 and above
    UBT: 14.04.3 and above

For the details on "basic debug mode" and "expert debug mode", please refer to xCAT documentation. (http://10.2.9.4/troubleshooting/index.html)

The following behavior is observed during OS install:

```
+-----------------+--------------+--------------+--------------+
|**xcatdebugmode**|      0       |       1      |       2      |
+-----------------+----+----+----+----+----+----+----+----+----+
|                 |RHEL|SLES|UBT |RHEL|SLES|UBT |RHEL|SLES|UBT |
+=================+====+====+====+====+====+====+====+====+====+
| Diagnose Log    | Y  | Y  | Y  | Y  | Y  | Y  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
|Enable Debug Port| N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
|  Enable SSH     | N  | N  | N  | N  | N  | N  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
```

Y means the behavior is supported by OS at current xcatdebugmode.

N means the opposite meaning.

2. The ability to collect logs during the installation process can be helpful when debugging installation problems.

Pre-Install: This section is useful for functions such as determining the install disk.

Installer: This section is useful for functions such as installing software.

Post-Install: This section is useful for functions such as installing additional software and configuring an additional nameserver. For SLES, this section contains the Chroot-Install.

Post-Script: This section is useful for functions such as updating node status. This section contains the postbootscripts.

The following behavior is observed during OS install:

```
+------------------+--------------+--------------+--------------+
|**xcatdebugmode** |      0       |       1      |       2      |
+------------------+----+----+----+----+----+----+----+----+----+
|                  |RHEL|SLES|UBT |RHEL|SLES|UBT |RHEL|SLES|UBT |
+=============+====+====+====+====+====+====+====+====+====+====+
| Pre-Install | MN | N            | N            | N            |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | Y1           | Y2           | Y2           |
+-------------+----+----+----+----+----+----+----+----+----+----+
| Installer   | MN | N  | N  | N  | Y6 | Y6 | N  | Y6 | Y6 | N  |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | Y5 | Y5 | Y5 | Y5 | Y5 | Y5 | Y5 | Y5 | Y5 |
+-------------+----+----+----+----+----+----+----+----+----+----+
| Post-Install| MN | Y4           | Y3           | Y3           |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | Y1           | Y2           | Y2           |
+-------------+----+----+----+----+----+----+----+----+----+----+
| Post-Script | MN | Y4           | Y3           | Y3           |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | Y1           | Y2           | Y2           |
+-------------+----+----+----+----+----+----+----+----+----+----+
```

Y1 means the installation logs can be saved to the CN in ``/var/log/xcat/xcat.log`` file without export to subsequent commands.

```
For RHEL
Running Kickstart Pre-Installation script...
...
installstatus installing
[get_install_disk]Information from /proc/partitions:
major minor  #blocks  name
...
Running Kickstart Post-Installation script...
...
running /xcatpost/mypostscript.post
...
/xcatpost/mypostscript.post return


For SLES
Running AutoYaST Pre-Installation script...
...
[get_install_disk]Information from /proc/partitions:
installstatus installing
major minor  #blocks  name
...
Running AutoYaST Chroot-Installation script...
ready
done
Running AutoYaST Post-Installation script...
...
running /xcatpost/mypostscript.post
...
/xcatpost/mypostscript.post return


For UBT
Running preseeding early_command Installation script...
...
[get_install_disk]Information from /proc/partitions:
major minor  #blocks  name
...
Running preseeding late_command Installation script...
...
Generating grub configuration file ...
```

Y2 means the installation logs can be saved to the CN in ``/var/log/xcat/xcat.log`` file with export to subsequent commands.

```
For RHEL
Running Kickstart Pre-Installation script...
...
+ /tmp/baz.py 'installstatus installing'
installstatus installing
+ echo '[get_install_disk]Information from /proc/partitions:'
[get_install_disk]Information from /proc/partitions:
major minor  #blocks  name
...
Running Kickstart Post-Installation script...
...
+ echo '/opt/xcat/xcatinfo generated'
/opt/xcat/xcatinfo generated
...
running /xcatpost/mypostscript.post
...
+ echo '/opt/xcat/xcatinstallpost generated'
/opt/xcat/xcatinstallpost generated
...
/xcatpost/mypostscript.post return
service xcatpostinit1 disabled


For SLES
Running AutoYaST Pre-Installation script...
...
+ /tmp/bar.awk 'installstatus installing'
installstatus installing
+ echo '[get_install_disk]Information from /proc/partitions:'
[get_install_disk]Information from /proc/partitions:
major minor  #blocks  name
...
Running AutoYaST Chroot-Installation script...
...
+ /tmp/updateflag.awk
ready
done
...
Running AutoYaST Post-Installation script...
...
running /xcatpost/mypostscript.post
...
+ echo 'finished node installation, reporting status...'
finished node installation, reporting status...
...
/xcatpost/mypostscript.post return
service xcatpostinit1 disabled


For UBT
Running preseeding early_command Installation script...
...
[get_install_disk]Information from /proc/partitions:
major minor  #blocks  name
...
Running preseeding late_command Installation script...
...
+ echo 'postscripts downloaded successfully'
postscripts downloaded successfully
...
+ echo 'mypostscript returned'
mypostscript returned
...
+ echo 'finished node installation, reporting status...'
finished node installation, reporting status...
```

Y3 means the installation logs can be forwarded to the MN in ``/var/log/xcat/computes.log`` file without export to subsequent commands.

```
/opt/xcat/xcatinfo generated
...
postscripts downloaded successfully
...
/xcatpost/mypostscript.post generated
...
/etc/init.d/xcatpostinit1 generated
...
/opt/xcat/xcatinstallpost generated
...
/opt/xcat/xcatdsklspost generated
...
running mypostscript
```

Y4 means the error messages can be forwarded to the MN in ``/var/log/xcat/computes.log`` file only when critical error happens.

```
/usr/bin/openssl does not exist, halt ...
or
/usr/bin/wget does not exist, halt ...
or
failed to download postscripts from...
or
/xcatpost/getpostscript.awk does not exist, halt ...
or
generate mypostscript file failure, halt ...
```

Y5 means the installer log can be saved to the CN in ``/var/log/anaconda`` ``/var/log/YaST2`` ``/var/log/installer`` for RHEL SLES and UBT.

Y6 means the installer log can be forwarded to the MN in ``/var/log/xcat/computes.log`` file.

N means the logs can not be forwarded or saved.

3. Use ssh when site.xcatdebugmode=2

The ssh access to the installer is enabled, the admin can login into the installer through:

1. For RHEL, the installation won’t halt, just login into the installer with ssh root@<node>.

2. For SLES, the installation will halt after the ssh server is started, the console output looks like:
```
***  sshd has been started  ***


***  login using 'ssh -X root@<node>'  ***
***  run 'yast' to start the installation  ***
```
Just as the message above suggests, the admin can open 2 sessions and run ssh -X root@<node> with the configured system password in the passwd table to login into the installer, then run yast to continue installation in one session and inspect the installation process in the installer in the other session.

After the installation is finished, the system requires a reboot. The installation will halt again before the system configuration, the console output looks like:

```
*** Preparing SSH installation for reboot ***
*** NOTE: after reboot, you have to reconnect and call yast.ssh ***
```

For sles11, the console output will looks different but similar:

```
*** Starting YaST2 ***
*** Preparing SSH installation for reboot ***
*** NOTE: after reboot, you have to reconnect and call ***
*** /usr/lib/YaST2/startup/YaST2.ssh ***
```

Just as the message above suggests, the admin should run ssh -X root@<node> to access the installer and run yast.ssh or /usr/lib/YaST2/startup/YaST2.ssh to finish the installation.

3. For UBT, the installation will halt on the following similar message in the console:

```
┌───────────┤ [!!] Continue installation remotely using SSH ├───────────┐
│                                                                       │
│                               Start SSH                               │
│ To continue the installation, please use an SSH client to connect to  │
│ the IP address <node> and log in as the "installer" user. For         │
│ example:                                                              │
│                                                                       │
│    ssh installer@<node>                                               │
│                                                                       │
│ The fingerprint of this SSH server's host key is:                     │
│ <SSH_host_key>                                                        │
│                                                                       │
│ Please check this carefully against the fingerprint reported by your  │
│ SSH client.                                                           │
│                                                                       │
│                              <Continue>                               │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
```

Just as the message show, the admin can run ssh installer@<node> with the password “cluster” to login into the installer, the following message shows on login:

```
┌────────────────────┤ [!!] Configuring d-i ├─────────────────────┐
│                                                                 │
│ This is the network console for the Debian installer. From      │
│ here, you may start the Debian installer, or execute an         │
│ interactive shell.                                              │
│                                                                 │
│ To return to this menu, you will need to log in again.          │
│                                                                 │
│ Network console option:                                         │
│                                                                 │
│                Start installer                                  │
│                Start installer (expert mode)                    │
│                Start shell                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

The admin can open 2 sessions and then select “Start installer” to continue installation in one session and select “Start shell” in the other session to inspect the installation process in the installer.

The xCAT postscript syncfiles does not work while in xcatdebug mode.
