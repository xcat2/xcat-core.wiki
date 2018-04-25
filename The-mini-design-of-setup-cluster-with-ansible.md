# User case:
As a xCAT user, I want to setup a xCAT cluster rapidly. 

## The summary of the user case:

   1. install ansible

   2. download xCAT ansible playbooks, manually customize target hosts and playbooks variables if needed, such as NFS server, OS image ISO name, software URL etc.

   3. download xcat-inventory cluster templates to local. 

   4. manually customize the object in the templates, including site object, network object, passwd object and node object.

   5. run ansible command to setup xCAT cluster using main playbook, xCAT cluster is ready.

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

   7. OS provision (rinstall) ------(Not Done)

# The stucture of the playbooks
