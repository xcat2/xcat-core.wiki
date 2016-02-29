#Mini-design for determining proper install disk

##Background
 
For RedHat/Ubuntu/Sles/PowerKVM, the method to choose installation disk are different, but with similar logic. It is inconvenient for maintenance.
 
The current logic also contain a potential issue that it may choose different installation disk when reinstalling which will cause multiple OS be installed on the sever. 

In the purpose of making maintenance easier and resolving the potential issue, a new single getinstdisk script is needed for all of those 4 OS.

##The current method

###For RedHat and Sles

1. check /dev/vd*

  check disk driver with “edd_id”, if the driver of the disk named as “int13_dev80”, the disk will be treat as install_disk and end checking.

  If No install_disk get, go to step 2. 

2. check /dev/sd*
  
  For each disk

  1. check disk driver with “edd_id”, if the driver of the disk named as “int13_dev80”, the disk will be treat as install_disk and end checking.

  2. if checking disk driver with “edd_id” failed, use “udevadm” to check the device driver, and then classify the drivers into 3 types and record the disk.

    type1: "ata_piix4","PMC MaxRAID”,”ahci”,"megaraid_sas".

    type2: “mptsas”,”mpt2sas”,"mpt3sas".

    type3: others.

  If No install_disk get, go to step 3.

3. If the first disk with driver type1 exist, it will be treat as install_disk.

    Else, if the first disk with driver type2 exists, it will be treat as install_disk.

    Else, if the first disk with driver type3 exists, it will be treat as install_disk.

4. If the install_disk still can not be found, the install_disk will be “/dev/sda”

**The problems are:**

1. There is no edd_id command in RH7.x and Sles 12.x

2. The disk name /dev/sd* may change, the current logic may return another hard disk when reinstalling. 

###For PowerKVM

1. check disks in /proc/partitions

  Use “udevadm info” to check disk attributes, get DEVTYPE and ID_WWN attributes. For the disks with DEVTYPE equal “disk”, the disk with biggest ID_WWN will be choose as the install_disk.
  
  If No install_disk found, go to step 2.

2. check /dev/sd*

For each disk

  use “udevadm info —attribute-walk” to check the disk drivers. The same logic as section 2 of step2 in Redhat and Sles prescript.

3. The same with step3 in Redhat and Sles prescript.

4. The same with step4 in Redhat and Sles prescript.

**The problems are:**

1. If there is OS installed before, it may choose another disk to install OS which may cause multiple OS installed on the server.

2. More steps are same with the script for Redhat and Sles.

###For Ubuntu

1. check partitions that list by “list-devices partition”
  
  For each partition, try to mount it and then check whether there is kernel file in the partition. 
  
  For the first partition have kernel file, choose its hard disk as the install_disk.

  If No install_disk found, go to step 2.

2. check disks list by *list-devices disk*

  For each disk, use *udevadm info —attribute-walk* to check the disk drivers. The same logic as section 2 of step2 in Redhat and Sles prescript.

  For disks with driver type 1(*"ata_piix4","PMC MaxRAID”,”ahci”,"megaraid_sas"*) and type2 (*"mptsas”,”mpt2sas”,"mpt3sas"*), collect their *DEVPATH* attribute with command *udevadm info*. At last, get the first disk (sort by number with *DEVPATH*) as the install_disk.

3. If still No install_disk get, choose */dev/sda*

**The problems are:**

1. The mount command will fail if no filesystem type specified for xfs(used by RH), which mean the step1 doesn’t work if there is RH/Sles have been installed before.
2. Sort disk with DEVPATH will fail if the disk is put to another slot. 


##The final solution

  Based on the analysis above and the fact that each physical disk must have an unique WWN(for more info about WWN, pls reference https://en.wikipedia.org/wiki/World_Wide_Name), the new solution are like this:

1. Check all partitions list in /proc/partitions

  For each partition
  
  1.1. Get its disk(move the num in the partition name out) and check whether the disk file(/tmp/xcat.getinstalldisk/$disk)exists. If exists, it means the disk must had OS installed, go to next partition.

  1.2. If the disk file (/tmp/xcat.getinstalldisk/$disk) of the partition does’t exist:

    1.2.1. Use *udevadm info --query=property —name=/dev/<The partition name> | grep -i ID_FS_TYPE* to check its filesystem type and then mount it to check whether there is kernel file in this partition.

    1.2.2. If the partition have kernel file, write the disk file(/tmp/xcat.getinstalldisk/$disk). Use *udevadm info $disk | grep -i ID_WWN* and *udevadm info $disk | grep -i DEVPATH* to get WWN and PATH for its disk. If there is WWN information, then write the diskname and WWN into disk_array_wwn.  

    1.2.3. If there is PATH information but no WWN information, write the diskname and PATH into disk_array_path.

    1.2.4. If there is no WWN and PATH information, write the diskname into disk_array_other.

    1.2.5. If there is disk_array_wwn, disk_array is disk_array_wwn. If not, check disk_array_path. If there is disk_array_path, disk_array is disk_array_path. If not, disk_array is disk_array_other.

  If there is no disk_array, go to step 2.

  Else, get the disk with the smallest WWN or PATH from disk_array and treat it as the install_disk. It there is no WWN or PATH, get the first one.

2. Check all disks list in /proc/partitions

  For each disk

   2.1. Use *udevadm info $disk| grep -i ID_WWN* to check whether it have WWN. If has, set the variable prefix as "wwn", has_wwn as 1, and disk_data as WWN information, go to 2.3. If not, check variable has_wwn. If it is 1, check next disk. 

   2.2. If has_wwn is 0, use *udevadm info $disk | grep -i DEVPATH* to check whether it have PATH. If has, set the variable prefix as "path", has_path as 1, and disk_data as PATH information, go to 2.3. If not, check variable has_path. If it is 1, check next disk. If it is 0, set prefix as "other" and disk_data as empty.

   2.3. Use *udevadm info --attribute-walk --name /dev/$disk |grep DRIVERS|grep -v '""'|grep -v ‘"sd"'* to get the disk driver and classify it into 3 types:

    **type1: "ata_piix4", "PMC MaxRAID”, ”ahci”, "megaraid_sas"** For the disk whose driver belong to type1, the disk name and disk_data will be write into /tmp/xcat.getinstalldisk/prefix_class1. 
    
    **type2: “mptsas”, ”mpt2sas”, "mpt3sas"** For the disk whose driver belong to type2, the disk name and disk_data will be write into /tmp/xcat.getinstalldisk/prefix_class2.

    **type3: others** For the disk whose driver belong to type3, the disk name and disk_data will be write into /tmp/xcat.getinstalldisk/prefix_class3.

  After disks checking, check the files wrote in the step above.

  If file /tmp/xcat.getinstalldisk/prefix_class1 exists, sort it and choose the disk with smallest disk_data as the install_disk.

  Else, if file /tmp/xcat.getinstalldisk/prefix_class2 exists, sort it and choose the disk with smallest disk_data as the install_disk.

  Else, if file /tmp/xcat.getinstalldisk/prefix_class3 exists, sort it and choose the disk with smallest disk_data as the install_disk.

3. If still no install_disk found, choose “/dev/sda”

4. Write install_disk into /tmp/install_disk in order to be used for the following scripts.