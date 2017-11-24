
[Design_Warning](Design_Warning) 

## Identify the key checkpoint for below kind of node operation
- Provisioning
- Discovery
- Node reboot (Diskful)

The goal here is to standardize the xCAT status and provide a way for the Admin to better understand the progress of xCAT provisioning on the nodes and the state changes reflected in the status attribute for the node. If the node is stuck at some status, they can easily determine where the error occurred.

Although fine grained status is better for Admin to understand the whole progress, but considering the the less impact to xCAT daemon when provisioning large scale of nodes in the same time, only key status will be reported. Details progress could be got from the log system.

Note: `site.nodestatus` could be set to `N` to disable the node status reporting mechanism during the operations.

### Provisioning 
- Diskful installation
In such kind of OS installation, xCAT will generate the corresponding boot configuration files and leverage the OS primitive installer to finish the whole OS installation and configuration. 

<table>
  <tr>
    <td><b>Stage</b></td>
    <td><b>Status</b></td>
    <td><b>Set by</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Booting from net</td>
    <td>powering-on</td>
    <td>rpower</td>
    <td>1. Server is powering on 2. And try to boot itself via `bootp` on provision NIC</td>
  </tr>
  <tr>
   <td rowspan=2>OS Provisioning</td> 
   <td>installing</td>
   <td>pre-script in kickstart</td>
   <td>Operating System is installing</td>
  </tr>
  <tr>
    <td>booting</td>
    <td>post-script in kickstart</td>
    <td>After finishing all xCAT Postscript and Operating System is rebooting to firstboot</td>
  </tr>
  <tr>
    <td rowspan=4>xCAT Postboot Processing</td> 
    <td>postbooting</td>
    <td>xcatpostinit1->xcatinstallpost</td>
    <td>Post Boot Scripts Running</td>
  </tr>
  <tr>
    <td>booted|failed</td>
    <td>xcatpostinit1->xcatinstallpost</td>
    <td>xCAT completed all defined configuration and OS is deployed. (If any postbootscript failed, the status will be failed)</td>
  </tr>
</table>

- Diskless installation
In this kind of OS installation, xCAT will provision the node with a pre-built images. 

<table>
  <tr>
    <td><b>Stage</b></td>
    <td><b>Status</b></td>
    <td><b>Set by</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Booting from net</td>
    <td>powering-on</td>
    <td>rpower</td>
    <td>1. Server is powering on 2. And try to boot itself via `bootp` on provision NIC</td>
  </tr>
  <tr>
   <td>OS Provisioning</td> 
   <td>netbooting</td>
   <td>script in dracut</td>
   <td>Operating System is installing</td>
  </tr>
  <tr>
    <td rowspan=4>xCAT Postboot Processing</td> 
    <td>postbooting</td>
    <td>xcatpostinit1->xcatdlspost</td>
    <td>Post Boot Scripts Running</td>
  </tr>
  <tr>
    <td>booted|failed</td>
    <td>xcatpostinit1->xcatdlspost</td>
    <td>xCAT completed all defined configuration and OS is deployed. (If any postbootscript failed, the status will be failed)</td>
  </tr>
</table>

### Node reboot 
For diskless node, a reboot means a new installation. So here is only for diskful compute nodes.
<table>
  <tr>
    <td><b>Stage</b></td>
    <td><b>Status</b></td>
    <td><b>Set by</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Shut-down</td>
    <td>powering-off</td>
    <td>rpower</td>
    <td>Server is shutting down</td>
  </tr>
  <tr>
    <td>Rebooting</td>
    <td>powering-on</td>
    <td>rpower</td>
    <td>Server is booting</td>
  </tr>
  <tr>
    <td rowspan=4>xCAT Postboot Processing</td> 
    <td>postbooting</td>
    <td>xcatpostinit1->xcatdlspost</td>
    <td>Post Boot Scripts Running (Only available when `site.runbootscripts=yes`)</td>
  </tr>
  <tr>
    <td>booted|failed</td>
    <td>xcatpostinit1->xcatdlspost</td>
    <td>xCAT completed all defined configuration and OS is deployed. (If any postbootscript failed, the status will be failed)</td>
  </tr>
</table>
Note: if the reboot is triggered from compute node via 'reboot' command, then no 'powering-on' stage, and the 'powering-on'is set by 'xcatpostinit1'

## A convenient tool to check the node status (After discussion, this feature is defered)
Now the status are only in log file, it is planned to have a new `xcatprobe` sub-command to show the status changing history.
```
nodecheck config [-n noderange] [-V|--verbose]
nodecheck status [-n noderange] [-V|--verbose]

Example output:
boston02:
07-07-2017 17:01:27 powering-on
07-07-2017 17:10:26 installing
07-07-2017 17:31:08 booting
07-07-2017 17:38:08 postbooting
07-07-2017 17:39:47 booted
```

The contents in `/var/log/xcat/cluster.log` like below:
```
cluster.log-20170709:Jul  7 17:01:27 c910f02c05p03 xcat: boston02 status: powering-on statustime: 07-07-2017 17:01:27
cluster.log-20170709:Jul  7 17:10:26 c910f02c05p03 xcat: boston02 status: installing statustime: 07-07-2017 17:10:26
cluster.log-20170709:Jul  7 17:31:08 c910f02c05p03 xcat: boston02 status: booting statustime: 07-07-2017 17:31:08
cluster.log-20170709:Jul  7 17:39:47 c910f02c05p03 xcat: boston02 status: booted statustime: 07-07-2017 17:39:47
```

## Q & A document on how to debug the issue
If a node has an intermediate status for a long time, it may mean some issues on it. Here we need provide a Q&A for it.
When the node hang at one status, how to debug and find the root cause.

## Other Design Considerations

  * **N/A**

## Out of Scope
As the status is reported by Compute Nodes, so if there might be potential issue the status cannot be reported to management node successfully. (For example, networking issue)
