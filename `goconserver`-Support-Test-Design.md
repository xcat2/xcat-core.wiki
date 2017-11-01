# The existing problem of `conserver`

* Cost around 4MiB memory for each compute node. Thus, 8GiB memory consume for 2,000 compute nodes.
* When a configuration change has to be made, the daemon need to be restart. This cause the console connection of all compute nodes get interrupted.
* 