# User case:
As a xCAT user, I want to setup a xCAT cluster rapidly. 

## The summary of the user case:

   1. install ansible on host, if xCAT MN is another host, make sure password-less between ansible host and xCAT MN host. 

   2. download xCAT ansible playbooks, manually customize target hosts and playbooks variables if needed, such as NFS server, OS image ISO name, software URL etc.

   3. download xcat-inventory cluster templates to local. 

   4. manually customize the object in the templates, including site object, network object, passwd object and node object.

   5. run ansible-playbook command to setup xCAT cluster using main playbook in target xcat MN, xCAT cluster is ready.

# Setup a xCAT cluster playbook workflow:

   1. download xCAT from xcat.org, and install xCAT on target MN ------(Done)

   2. configure xCAT MN using xcat-inventory templates ------(#task55)
      * configure site object
      * configure passwd object
      * configure networks object
      * configure route object
      *configure policy object

   3. switch Database (Mysql or Postgresql) ------(Not Done) 

   4. OS image management ------(half Done, osimage template is not ready in xcat-inventory )
      * generate basic osimage definition ----- extract and define osimage
      * customize osimage with other application -------mellanox and cuda etc
   
   5. Define xCAT nodes using xcat-inventory templates ------(Not Done)
      * compute nodes ------(#task55)
      * service nodes ------(service node template is not ready in xcat-inventory)

   6. xCAT network service management ------(Not Done)
      * DNS
      * DHCP

   7. OS provision ------(Half Done)
      * diskfull provision (rinstall)
      * diskless provision (genimage,packimage,rinstall)

# The stucture of the playbooks design:

   1. xcat-automation is the playbooks top directory name. It contains hosts, 6 yaml files and 3 directories (group_vars, host_vars and roles).
   2. hosts is inventory file for production servers.
   3. fast_cluster.yaml is the main playbook, it runs the whole cluster setup process. It calls install_xcat.yaml, configure_xcat.yaml, osimage.yaml and provison.yaml. All the install_xcat.yaml, configure_xcat.yaml, osimage.yaml and provison.yaml can also run separately.
      * install_xcat.yaml is to install xCAT on MN
      * configure_xcat.yaml is to configure xCAT MN
      * osimage.yaml is to generate osimage
      * provison.yaml is to configure DNS/DHCP, rinstall the nodes 
      * xcat_inventory_template.yaml is customized xcat-inventory template yaml file
   4. group_vars directory stores variables for particular groups
   5. host_vars directory stores variables for particular systems
```
xcat-automation
├── hosts
├── fast_cluster.yaml
├── install_xcat.yaml
├── configure_xcat.yaml
├── osimage.yaml
├── provision.yaml
├── xcat_inventory_template.yaml
│ 
├── group_vars
│    ├── group1
│    └── group2
│ 
├── host_vars
│   ├── hostname1
│   └── hostname2
│ 
└── roles
    ├── common
    │   ├── nfs.mount
    │   └── nfs.umount   
    │  
    └── xcat
        ├── configure.xcat
        ├── install.xcat   
        ├── network.service
        │   ├── DHCP
        │   └── DNS
        ├── nodes
        │   ├── compute.nodes
        │   └── service.nodes
        ├── osimage
        │   ├── copycds
        │   ├── genimage
        │   ├── osimage.list
        │   └── software
        │       ├── mellanox.ofed
        │       └── nvidia.cuda
        └── provision
```