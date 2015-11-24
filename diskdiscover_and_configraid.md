Overall:
========
This mini-design will support 2 new features for RAID supports, these functions can be shipped in xCAT-genesis-scripts, we can run these functions under xCAT genesis system.

1. Discover disk devices under xcat genesis system;
2. Configure RAID, including creating RAID arrays and deleting RAID arrays;

Part1: Discover disk devices
----------------------------

Command: diskdiscover
`````````````````````

1. Input parameter: PCI_ID or nothing

2. Description: User can use this command to get the overview of disks/RAID from compute node; The output will be useful information for configure RAID support; The input parameter is PCI_ID, PCI_ID includes PCI vender and device ID. For example, We can find power8 SAS adapter info from http://pci-ids.ucw.cz/read/PC/1014/034a; 1014 is vender info, 034a is PCI-E IPR SAS Adapter.

3. The framework process:
    If input parameter PCI_ID is not null:
         diskdiscover read PCI_ID, it can find related PCI_SLOT_NAME;
         use different functions to get disk devices, their Resource_Path,  their status, descriptions and overview of RAID arrays;
         combine these output as a metrix;
    else:
         diskdiscover will find all advanced function disks and its related info, including PCI_ID,PCI_SLOT_NAME.....; It also show the RAID arrays;

4. Work process:

     1). Start xCAT genesis system in  P8 system, let P8 system enter xCAT genesis system shell.
     2). From xcat management node, execute ``xdsh nodename "diskdiscover 1014:034a"`` or ``xdsh nodename "diskdiscover"``.
     3). The format of output will be a metrix; The column can include PCI_ID, PCI_Address, Resource_Path, devices, status, Descriptions.

      Reference example: 

       --------------------------------------------------------------------------
       PCI_ID     PCI_SLOT_NAME  Resource_Path  Device  Description   Status
       ------     -------------  -------------  ------  -----------   ----------------
       1014:034a  0001:08:00.0   0:0:0:0        sg0     10 Array Member Active
       1014:034a  0001:08:00.0   0:0:1:0        sg1     10 Array Member Active
       -------------------------------------------------------------------
       Get ipr RAID arrays by PCI_SLOT_NAME: 0001:08:00.0
       -------------------------------------------------------------------
       Name   PCI/SCSI Location         Description               Status
       ------ ------------------------- ------------------------- -----------------
       sda    0001:08:00.0/0:2:0:0       RAID 10 Disk Array        Optimized

