
[Design_Warning](Design_Warning) 

## Identify the key checkpoint for below kind of node operation
- Provisioning
- Discovery
- Node reboot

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
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Booting from net</td>
    <td>powering-on</td>
    <td>1. Server is powering on 2. And try to boot itself via `bootp` on provision NIC</td>
  </tr>
  <tr>
   <td rowspan=2>OS Provisioning</td> 
   <td>installing</td>
   <td>Operating System is installing</td>
  </tr>
  <tr>
    <td>booting</td>
    <td>After finishing all xCAT Postscript and Operating System is rebooting to firstboot</td>
  </tr>
  <tr>
    <td rowspan=4>xCAT Postsbootcript Processing</td> 
    <td>configuring</td>
    <td>Post Boot Scripts Running</td>
  </tr>
  <tr>
    <td>booted|failed</td>
    <td>xCAT completed all defined configuration and OS is deployed. (If any postbootscript failed, the status will be failed)</td>
  </tr>
</table>

- Diskless installation

In such kind of OS installation, xCAT will generate the corresponding boot configuration files and leverage the OS primitive installer to finish the whole OS installation and configuration. 

<table>
  <tr>
    <td><b>Stage</b></td>
    <td><b>Status</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Booting from net</td>
    <td>powering-on</td>
    <td>1. Server is powering on 2. And try to boot itself via `bootp` on provision NIC</td>
  </tr>
  <tr>
   <td>OS Provisioning</td> 
   <td>netbooting</td>
   <td>Operating System is installing</td>
  </tr>
  <tr>
    <td rowspan=4>xCAT Postsbootcript Processing</td> 
    <td>configuring</td>
    <td>Post Boot Scripts Running</td>
  </tr>
  <tr>
    <td>booted|failed</td>
    <td>xCAT completed all defined configuration and OS is deployed. (If any postbootscript failed, the status will be failed)</td>
  </tr>
</table>

## Other Design Considerations

  * **N/A**
