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

* Make sure ``mid05tor25``'s os is cumulus-linux-3.2.1
* save one physical information about ``mid05tor25``, such like mother board Serial Number
```
root@mid05tor25:/usr/cumulus/bin# dmidecode
        ......
	Serial Number: 11S01FT690YA50YD775ACN
        ......
```
* delete all DHCP configuration about ``mid05tor25`` if needed.
```
[root@briggs01 ~]# makedhcp -d mid05tor25
[root@briggs01 ~]# chdef mid05tor25 mac=
```
* prepare a DHCP dynamic range which will offer ip address for ``mid05tor25`` after it is installed.
```
[root@briggs01 ~]# tabdump networks
#netname,net,mask,mgtifname,gateway,dhcpserver,tftpserver,nameservers,ntpservers,logservers,dynamicrange,staticrange,staticrangeincrement,nodehostname,ddnsdomain,vlanid,domain,mtu,comments,disable
"172_11_0_0-255_255_0_0","172.11.0.0","255.255.0.0","enP34p1s0f1",,"172.11.253.27",,,"172.11.253.27",,"172.11.253.100-172.11.253.200",,,,,,,,,

[root@briggs01 ~]# makedhcp -n
[root@briggs01 ~]# makedhcp -n
```
* reinstall ``mid05tor25`` by cumulus-linux-3.4.1-bcm-armel.bin
```
[root@briggs01 ~]# mkdir -p /install/onie/
[root@briggs01 ~]# cp cumulus-linux-3.4.1-bcm-armel.bin /install/onie/
[root@briggs01 ~]# xdsh mid05tor25 "/usr/cumulus/bin/onie-install -a -f -i http://172.11.253.27/install/onie/cumulus-linux-3.4.1-bcm-armel.bin && reboot"
```
* After 30 minutes, check if there is ip in ``172.11.253.100-172.11.253.200`` pingable and it is `mid05tor25``
```
[root@briggs01 ~]#ping 172.11.253.100 
[root@briggs01 ~]#ssh 172.11.253.100 -l <usrid> 
[root@172.11.253.100  ~]dmidecode
# To check the SN is 11S01FT690YA50YD775ACN
[root@172.11.253.100  ~] cat /etc/*release*
# To check VERSION="Cumulus Linux 3.4.1"
```

## Test Case 3

Switch discovery base on 3.4.1

* Based on the result of ``Test Case 2`` to do follow test
* Do switch based switch discovery and setup against ``mid05tor25`` which OS was 3.4.1.
* Check the ip, login without password and SNMP v3 work.

