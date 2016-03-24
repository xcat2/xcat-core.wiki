The mini-design of support new values for site.xcatdebugmode
============================================================

Background
----------

Currently, the site.xcatdebugmode support values are 0 and 1. When site.xcatdebugmode=1, the installer will halt for suse and ubuntu. There is a need to add a new value to support logging the operation system installation without halt.

This mini-design support the ``redhat6.7 redhat7`` ``sles11 sles12`` ``ubuntu14 ubuntu15`` and the etc...

Planning Outputs
----------------

xCAT provides a batch of techniques to help user debug problems while using xCAT, especially on OS provision, such as collecting logs of the whole installation process and accessing the installing system via ssh, etc. These techniques will be enabled according to different xCAT debug levels specified by  "xcatdebugmode", currently supported values:

    "0":  disable debug mode
    "1":  enable basic debug mode
    "2":  enalbe expert debug mode

For the details on "basic debug mode" and "expert debug mode", please refer to xCAT documentation.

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
|Forward Log to MN| N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
| Save Log to CN  | N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+-----------------+----+----+----+----+----+----+----+----+----+
```

Forward and Save the Installation logs

```
+------------------+--------------+--------------+--------------+
|**xcatdebugmode** |      0       |       1      |       2      |
+------------------+----+----+----+----+----+----+----+----+----+
|                  |RHEL|SLES|UBT |RHEL|SLES|UBT |RHEL|SLES|UBT |
+=============+====+====+====+====+====+====+====+====+====+====+
| Pre-Install | MN | N  | N  | N  | N  | N  | N  | N  | N  | N  |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+-------------+----+----+----+----+----+----+----+----+----+----+
| Installer   | MN | N  | N  | N  | N  | N  | N  | N  | N  | N  |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | N  | N  | N  | N  | N  | N  | N  | N  | N  |
+-------------+----+----+----+----+----+----+----+----+----+----+
| Post-Install| MN | N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+-------------+----+----+----+----+----+----+----+----+----+----+
| Post-Script | MN | N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+  log        +----+----+----+----+----+----+----+----+----+----+
|             | CN | N  | N  | N  | Y  | Y  | Y  | Y  | Y  | Y  |
+-------------+----+----+----+----+----+----+----+----+----+----+
```


