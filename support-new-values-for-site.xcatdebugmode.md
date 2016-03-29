The mini-design of support new values for site.xcatdebugmode
============================================================

Background
----------

Currently, the site.xcatdebugmode support values are 0 1 or null. When site.xcatdebugmode=0 or site.xcatdebugmode value is null, then xcatdebugmode is off. When site.xcatdebugmode=1, the xcatdebugmode is on, the installer will halt for suse and ubuntu. After install xCAT on MN, the default action for xcatdebugmode is off. There is a need to add a new value to support logging the operation system installation without halt.

Planning Outputs
----------------

xCAT provides a batch of techniques to help user debug problems while using xCAT, especially on OS provision, such as collecting logs of the whole installation process and accessing the installing system via ssh, etc. These techniques will be enabled according to different xCAT debug levels specified by  "xcatdebugmode", currently supported values:

    "0":  disable debug mode
    "1":  enable basic debug mode
    "2":  enable expert debug mode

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
| SSH Enable      | N  | N  | N  | N  | N  | N  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
|Debug Port Enable| N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
|Forward Log to MN| Y  | Y  | Y  | Y  | Y  | Y  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
| Save Log to CN  | Y  | Y  | Y  | Y  | Y  | Y  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
```
Y means the behavior is supported by OS at current xcatdebugmode.

N means the opposite meaning.

The log details about Save and Forward to MN or CN are below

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
| Installer   | MN | N  | N  | N  | Y8 | Y8 | N  | Y8 | Y8 | N  |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | Y5 | Y6 | Y7 | Y5 | Y6 | Y7 | Y5 | Y6 | Y7 |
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
Y1 means the installation logs can be saved to the CN in /var/log/xcat/xcat.log file without export to subsequent commands.

Y2 means the installation logs can be saved to the CN in /var/log/xcat/xcat.log file with export to subsequent commands.

Y3 means the installation logs can be forwarded to the logserver in /var/log/xcat/xcat.log file without export to subsequent commands.

Y4 means the error messages can be forwarded to the logserver in /var/log/xcat/xcat.log file only when critical error happens.

Y5 means the installer log can be saved to the CN in /var/log/anaconda directory.

Y6 means the installer log can be saved to the CN in /var/log/YaST2 directory.

Y7 means the installer log can be saved to the CN in /var/log/installer directory.

Y8 means the installer log can be forwarded to the logserver in /var/log/computes.log file.

N means the logs can not be forwarded or saved.