# The existing problem of `conserver`

* Cost around 4MiB memory for each compute node. Thus, 8GiB memory consume for 2,000 compute nodes.
* When a configuration change has to be made, the daemon need to be restart. This cause the console connection of all compute nodes get interrupted.
* When a compute node disconnected, the `conserver` keep retry every 3 seconds and generated a great deal of logs.
  - Around 150 bytes/node/3 sec, around 4MiB/node/day. Which will fill up /var file system easily.