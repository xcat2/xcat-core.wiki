The minidesign of providing a command to generate the predict nicname for RHEL7
===============================================================================

Background
----------

Traditionally, network interfaces in Linux are enumerated as eth[0123…], but these names do not necessarily correspond to actual labels on the chassis. customer need a methods to get consistent and predictable network device name before provision or network configuration.

xCAT plans to provide a tool or solution to help customer to get a consistent and predictable network device name before provision or network configuration.

Limitation
----------
* Up to now, we just know Rhels 7 support this technology, we are not sure it could be used for SLES and Ubunut, we do it for rhels7 **first** and keep investigation for the rest platforms.

* Due to using genesis, so when using getadapter command, it will result in target node reboot.

Planning Outputs
----------------

1. User interface:

  1). **getadapters** --> a new xcat command coded by perl 

        usage :  getadapters <node> [-f]
        -h   Display usage message.
        -f   Force to rerun the whole network adapter's information scanning process by genesis, 
             not get information from adapters.info file already existed.

        Output

        index,  consistent_name,      mac,       location,      remark                             
        "1","eno1","xx:xx:xx:xx:xx:xx","/pci0000:00/0000:00:1c.0/0000:06:00.0","" 
        "2","enp6s0f1","xx:xx:xx:xx:xx:xx","/pci0000:00/0000:00:1c.0/0000:06:00.1",""
        "3","enp0s26u1u5u5","xx:xx:xx:xx:xx:xx","/pci0000:00/0000:00:1a.0/usb1/1-1/1-1.5/1-1.5.5/1-1.5.5:1.0",""
        "4","","","20:00.0","Mellanox Technologies MT27500 Family"

    **[Note]** sometime, there are some network adapter without drivers, just like the 4th item shown above, getadapter will provide limited information.
   
2. Invisible files for user but need to implement:

  1). **getadapter.sh**  --> a new shell script located in genesis. used to scan network adapter's information

  2). **findadapter**    --> a new command issued by getadapter.sh to xcatd. this is a new command and can be handled by xcatd as common command. but this command is invisible for user.

  3). **getadapter.pm**  --> a new xcat plugin file. used to handle **getadapters** and **findadapter** commands.

  4). **adapters.info**  --> a text file located under ``/var/lib/xcat/``. used to save network adapters information.
  
  
Code Logic and Process
----------------------

**getadapter.sh can be triggered by discovery process ahead. if it did, ``adapters.info`` existed before below steps**

**getadapters.pl**
   1. collect and format user input then send to xcatd
   2. wait xcatd's response 
   3. parse response and format output to STDOUT
   
**getadapter.sh**
   1. collect all network adapters information by ``udevadm``
   2. format a **findadapter** command message (XML format) which include all network adapters information
   3. send **findadapter** to xcatd
   
**getadapter.pm**    
   1. handle **getadapters** command from CLI

     1). check if there is ``-f`` option, if yes to step 4, if no to step 2.

     2). check if there already was a ``/var/lib/xcat/adapters.info``, if yes to step 3, if no to step 5.
 
     3). read out the information from ``/var/lib/xcat/adapters.info``, format a successful response include the network information. then skip to 8.

     4). mv ``/var/lib/xcat/adapters.info`` to ``/var/lib/xcat/adapters.bak`` if ``/var/lib/xcat/adapters.info``existed.

     5). issue ``nodeset noderange runcmd="getadapter"`` to xcatd

     6). check if ``/var/lib/xcat/adapters.info`` shows up in loop? if true, break to step 7. if false, sleep a while and check again. if 20 minutes later, ``/var/lib/xcat/adapters.info`` still doesn't show up. mv  ``/var/lib/xcat/adapters.bak`` back to ``/var/lib/xcat/adapters.info``, then format a error response include old network info then skip to 8.

     7). read ``/var/lib/xcat/adapters.info``, format a successful response include the latest network info.

     8). send response to xcatd.

   2. handle **findadapter** command from ``getadapter.sh``

     1). parse request 

     2). extract all network adapters information then save these to ``/var/lib/xcat/adapters.info``

Related key technology
----------------------
Rhels 7 provides methods to calculate consistent network device name. ``udevadm`` can read out all candidate name of a specific adapter. these names include very useful information, such like adapter's mac, physical address(bus+slot...).  xCAT can leverage these information to give a map to customer, let customer know a specific adapter's all predictable name, mac and physical address info ::

    [root@c910f04x35 ~]# ls /sys/class/net/
    eno1  enp0s26u1u5u5  enp6s0f1  ib0  ib1  lo

    [root@c910f04x35 ~]# udevadm info /sys/class/net/eno1 | grep ID_NET_NAME
    E: ID_NET_NAME_MAC=enx3440b5b95c9e
    E: ID_NET_NAME_ONBOARD=eno1
    E: ID_NET_NAME_PATH=enp6s0f0

    [root@c910f04x35 ~]# udevadm info /sys/class/net/enp0s26u1u5u5 | grep ID_NET_NAME
    E: ID_NET_NAME_MAC=enx3640b5b95ca3
    E: ID_NET_NAME_PATH=enp0s26u1u5u5
 
  

