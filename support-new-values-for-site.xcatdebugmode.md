The mini-design of support new values for site.xcatdebugmode
============================================================

Background
----------

Currently, the site.xcatdebugmode support values are 0 and 1. When site.xcatdebugmode=1, the installer will halt for suse and ubuntu. There is a need to add a new value to support logging the operation system installation without halt.

This mini-design support the ``redhat6.7 redhat7`` ``sles11 sles12`` ``ubuntu14 ubuntu15`` and the etc...

Planning Outputs
----------------

A new attribute is provided in the site table called xcatdebugmode.
0 = off(default)
1 = on(debug level 1)
2 = on(debug level 2)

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

Code Logic and Process
----------------------

For scripts

Using [ "$XCATDEBUGMODE" = "on" ] or [ "$XCATDEBUGMODE" = "off" ] instead of [ "$XCATDEBUGMODE" = "0" ] or [ "$XCATDEBUGMODE" = "1" ] to turn on or turn off xcatdebugmode.

For pm files

Enable ssh when site.xcatdebugmode=2 according to the kernel cmdline.



