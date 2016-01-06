# Overview

The docker technology is very hot those days, xCAT as a system management tool have the natural advantage to support docker. Such as multiple OS, multiple archs and large scale clusters for docker hosts supported. So xCAT plan to support docker.

This doc provide more detailed info for basic docker container management with fixed docker host.

# The interfaces

## The docker instance definition

The docker instance will be treat as a normal node in xCAT, the definition can be like this:

    #lsdef host1c1 -z
    host1c1:
        objtype=node
        dockerflag=xx
        dockerhost=host1
        dockercpus=xx                                      
        dockermemory=xx
        groups=docker
        ip=10.0.0.1
        mac=xx:xx:xx:xx:xx:xx
        mgt=docker
        provmethod=<image:command>
        status=<create|running|stop|…>

Notes: The dockerflag is a JSON string which will be used as parameters to create a docker, it will map to vm.othersettings
       The dockerhost is the host on which the docker run, it will map to vm.host.
       The dockercpus is the CPUs in which to allow a container execution, it will map to vm.cpus
       The dockermemory means the size of memory available to a container, it will map to vm.memory.

##  The docker instance management commands

### Create a docker instance
    mkdocker <node> [image=<image_name>  [command=<command>] [addkcmdline=<docker_flags>]]

This command can be used to create a docker instance with the image and command specified. 
If addkcmdline is used, its parameter will also be included in the request to create docker instance.
For more information about the parameters can be specified for “addkcmdline”, please reference https://docs.docker.com/engine/reference/api/docker_remote_api_v1.21/.

Note:  You can also use *def command to modify the image, command, addkcmdline attribute for a docker node. 

For example, to have the docker node “host1c1” running “ubuntu” image and with “date” command:  

    chdef host1c1 provmethod=ubuntu:date

### Remove a docker instance
    rmdocker <node>

### List docker information
    lsdocker <node> [-l|—logs]

The command will output the docker info in JSON format. If the node is a docker host, all the running containers will be returned. 

If option -l or —logs specified, the docker logs will be returned.

### Operate docker

    rpower <node>  on/off/restart/pause/unpause/state

 For rpower on, it can be used to start a docker container.\
 For rpower off, it can be used to stop a docker container.\
 For rpower restart, it can be used to restart a docker container.\
 For rpower pause, it can be used to pause all processes within a docker container.\
 For rpower unpause, it can be used to unpause all processes within a docker container. \
 For rpower state, it can be used to check the container status, running/stop/exited/created.…

## The commands internal interfaces

Basically, the commands above are done through a series of RESTAPI operations. The interfaces are:

### For mkdocker
    POST  /containers/create

### For rmdocker
    DELETE /containers/(docker_name)

### For lsdocker

If the destination node is a docker host: 

    GET /containers/json

If the destination node is a docker container:

    GET /containers/(docker_name)/json

To get docker logs:

    GET /containers/(docker_name)/logs?stderr=1&stdout=1

### For rpower
#### rpower on:
    POST /containers/(docker_name)/start

#### rpower off:
    POST /containers/(docker_name)/stop

#### rpower restart:
    POST /containers/(docker_name)/restart

#### rpower pause:
    POST /containers/(docker_name)/pause

#### rpower unpause:
    POST /containers/(docker_name)/unpause

#### rpower state:
    GET /containers/(docker_name)/json
Note: For rpower state, the State.Status attribute in the response needed to be returned.