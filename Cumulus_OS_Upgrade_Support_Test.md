# Test design for Cumulus OS Upgrade Support

## The original test environment:

xcat version:

xcat MN: briggs01 (7.4 Beta Pegas)

Cumulus switch <mid05tor12>:  os version < 3.4.1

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

