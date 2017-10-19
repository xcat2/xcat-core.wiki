# Test design for Cumulus OS Upgrade Support

## The original test environment and resources:

xcat version:

xcat MN: ``briggs01``,  OS version is Pegas Beta 

Cumulus switch: ``mid05tor25``, OS version is 3.2.1

Cumulus switch binary OS iso:  The binaries are saved in ``c910gpfs02:/gpfs/cnfs01/data/xcat/iso/cumulus``

Reference links:

* [Cumulus OS upgrade](http://xcat-docs.readthedocs.io/en/latest/advanced/networks/onie_switches/os_cumulus/upgrade.html)
* [Cumulus discovery/define/setup](https://github.ibm.com/vhu/c910env/blob/master/notes/coral/end2end/edge_switch.md)

## Test Case 1

Upgrade Cumulus switch on line.

* Download OS repo to MN(briggs01).
* install mid05tor12 by binary image which version is less than 3.4.1. 
* configure mid05tor12 by specific attributes
* Follow "Cumulus OS upgrade" the first method to upgrade mid05tor12
* check mid05tor12, should be 3.4.1
* original attributes should work

## Test Case 2

Upgrade Cumulus switch by image

* Download cumulus switch binary image 3.4.1 to MN(briggs01).
* install mid05tor12 by binary image which version is less than 3.4.1. 
* configure mid05tor12 by specific attributes
* Follow "Cumulus OS upgrade" the second method to upgrade mid05tor12.
* check mid05tor12, should be 3.4.1
* original attributes should work

## Test Case 3

Switch discovery base on 3.4.1

* upgrade target switch to 3.4.1
* do switch based switch discovery 
* the target switch should be discovered 

