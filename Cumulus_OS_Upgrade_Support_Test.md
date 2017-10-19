# Test design for Cumulus OS Upgrade Support

## The original test environment and resources:

xCAT version:

xCAT MN: ``briggs01``,  OS version is Pegas Beta 

Cumulus switch: ``mid05tor25``, OS version is 3.2.1

Cumulus switch OS binary:  The binaries are saved in ``c910gpfs02:/gpfs/cnfs01/data/xcat/iso/cumulus``

Reference links:

* [Cumulus OS upgrade](http://xcat-docs.readthedocs.io/en/latest/advanced/networks/onie_switches/os_cumulus/upgrade.html)
* [Cumulus discovery/define/setup](https://github.ibm.com/vhu/c910env/blob/master/notes/coral/end2end/edge_switch.md)

## Test Case 1

Upgrade Cumulus switch on line.

* Download OS repo to MN ``briggs01``.
* install ``mid05tor25`` by binary image which version is 3.2.1. 
* configure ``mid05tor25`` (specific ip/login without password/enable SNMP v3).
* Follow the first method of [Cumulus OS upgrade](http://xcat-docs.readthedocs.io/en/latest/advanced/networks/onie_switches/os_cumulus/upgrade.html) to upgrade ``mid05tor25``
* check ``mid05tor25`` os, should be 3.4.1
* original settings(specific ip/login without password/enable SNMP v3) should still work.

## Test Case 2

Reinstall Cumulus switch by image

* reinstall ``mid05tor25`` by cumulus-linux-3.4.1-bcm-armel.bin depending on the second method in [Cumulus OS upgrade](http://xcat-docs.readthedocs.io/en/latest/advanced/networks/onie_switches/os_cumulus/upgrade.html)
* checking ``mid05tor25``, the os version should be 3.4.1

## Test Case 3

Switch discovery base on 3.4.1

* Based on the result of ``Test Case 2`` to do follow test
* Do switch based switch discovery and setup against ``mid05tor25`` which OS was 3.4.1.
* Check the ip, login without password and SNMP v3 work.

