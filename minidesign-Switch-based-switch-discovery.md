Overview
--------

Currently, xCAT supports switch based hardware discovery, the servers are identified through the switches and switch ports they are directly connected to.  Use same method, this design document will introduce how to discovery switches use switch-based discovery.

Pre-requirement
---------------

In order to do switch-based switch discovery, the admin 

1) Needs to manually setup and configure core-switch, SNMP v3 needs to be enabled in order for xCAT access to it.   

Example of core-switch definition:
````
# lsdef switch-10-5-23-1
Object name: switch-10-5-23-1
    groups=switch
    ip=10.5.23.1
    mac=A8:97:DC:05:2E:00
    mgt=switch
    nodetype=switch
    password=admin
    postbootscripts=otherpkgs
    postscripts=syslog,remoteshell,syncfiles
    protocol=telnet
    snmpauth=sha
    snmppassword=passw0rd
    snmpusername=xcatadmin
    snmpversion=3
    switchtype=BNT
    usercomment=IBM
    username=root
````

2)  Then pre-define all the top-rack switches which connect to core-switch.
````
# lsdef switch-192-168-5-22
switch-192-168-5-22:
    objtype=node
    groups=switch
    ip=192.168.5.22
    mgt=switch
    nodetype=switch
    switch=switch-10-5-23-1
    switchport=45
    switchtype=BNT
````
3) Setup Dynamic ip range to network table for discovery switches to use.


Discover Switches
-----------------

xCAT supports **switchdiscover** command to discover the switches that are attached to the subnets on xCAT management node.  Please refer http://xcat-docs.readthedocs.io/en/latest/advanced/networks/switchdiscover/switches_discovery.html for more info.  

For the switch-based switch discovery, we add ``–setup`` flag:
````
switchdiscover [noderange|--range ip_ranges][-s scan_methods] --setup
````

if ``–setup`` flag is specified, it will process following steps:

1)  Use scan method snmp or nmap find all the switches in the dynamic ip ranges, then write to xCAT DB with hostname, switchtype, vendor info and mac address.  All the switches will be added to ``/etc/hosts`` via **makehosts** command.  

Example of output from **switchdiscover** command:
````
# switchdiscover --range 192.168.5.150-159 -s snmp
Discovering switches using snmpwalk for 192.168.5.157 .....
ip              name                vendor            mac                                      
------------    ------------        ------------      -------------  
192.168.5.157   discover-hostname   RackSwitch G8052  a8:97:dc:02:92:00
````
````
# lsdef discover-hostname
Object name: discover-hostname
    groups=switch
    ip=192.168.5.157
    mac=a8:97:dc:02:92:00
    mgt=switch
nodetype=switch
password=admin
username=root
    postbootscripts=otherpkgs
    postscripts=syslog,remoteshell,syncfiles
    switchtype=BNT
    usercomment=IBM Networking Operating System RackSwitch G8052
````
2)  Use discovered switch’s mac address, call **find_mac** subroutine.   The **find_mac** will go thought each switch port for the switch which defined in the xCAT DB and return hostname if  mac matches.   

Example output from switch-10-5-23-1, port 45:
````
Switch               Port        MAC address         Node
------------------------------------------------------------------
switch-10-5-23-1    Ethernet45  a8:97:dc:02:92:2f   switch-192-168-5-22
switch-10-5-23-1    Ethernet45  a8:97:dc:02:92:00   switch-192-168-5-22
switch-10-5-23-1    Ethernet46  7c:fe:90:2c:b8:f8   c910f05ibsw1mgt
````
now we know, discover-hostname’s mac address is matched switch-192-168-5-22.

3)  Change discovered switch’s dynamic ip address to static ip address from predefine switch.

4)  Set hostname via predefine switch

5)  Remove discovered switch definition from xCAT DB

6)  Add mac address to predefine switch.

Supported Switches
------------------


* BNT
* Mellanox


Configure switches
-------------------

The **switchdiscover** command with ``–setup`` options will set up switches with static ip address and change the hostname from predefine switches.  For other switches configuration, please refer http://xcat-docs.readthedocs.io/en/latest/advanced/networks/ethernet_switches/ethernet_switches.html and http://xcat-docs.readthedocs.io/en/latest/advanced/networks/infiniband/switch_configuration.html

We also provided two sample configure script for user easier to use. 

1)  **configBNT** is for configure BNT switches,  can use it to configure switches’s vlan and setup snmp v3 user name and password.
````
# ./configBNT
Usage:
    configBNT [-?│-h│--help]
    configBNT [--range switchnames] [-p|--port port] [-v|--vlan vlan]
    configBNT [--range switchnames] [-u|--user snmp_user] [-w|--password snmp_password] [-g|--group snmp_group]
````
2)  **configMellanox** is for configure Mellanox switch.   The script will configure ntp service on the switch with xCAT MN  and use rspconfig command to
* enable ssh
* enable snmp function on the switch
* enable the snmp trap
* set logging destination to xCAT MN

````
# ./configMellanox
Usage:
    configMellonax [-?│-h│--help]
configMellonax [--range switchnames] [-u|--user sshusername] [-i|--ip xcatMN_ip_address]
````

Error Cases
-----------
 
If discovery failed, the **otherinterfaces** attribute of discover switch or predefined switch will be updated.	

1) If no predefined switch has matched mac address with discover switch,
````
otherinterfaces=no predefined switch
````
will be updated to discover switch and discover switch definition will not be removed from xcat DB. 

2) if switch type is not **BNT** or **Mellanox**,  the discover switch's dhcp ip address will be updated to predefine switch.
`````
otherinterfaces=switch type is not supported yet, dhcp ip=192.168.5.195
`````

3) if switch failed to set up static ip address or hostname, the dhcp ip address will be update to predefine switch.
````
otherinterfaces=config failed, dhcp ip=192.168.5.195
`````
in this case, try to ping static ip address or dhcp ip address, if static ip address can pingable, there something wrong when we try to use xdsh command to change hostname.  user can manually log into the switch to change the hostname or static ip address if static ip address is not pingable.
