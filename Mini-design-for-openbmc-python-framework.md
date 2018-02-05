This framework is used to develop the plugin in python to interact with the BMC via REST, it depends on python requests and gevent modules, and leverage coroutions to do things in parallel. 

## Components
### Plugin broker in perl (`openbmc2.pm`)
- handle the arguments parsing in `preprocess_request` and `process_request`
- handle dispatching requests to service nodes
- when handling in `process_request`, collect enough nodes information and fork python agent, and send the requests to agent; After that, it acts as a broker between `xcatd` and python agent.

### Python Agent 
Run as a program and listening on UNIX domain socket file, and then to communicate with `openbmc2.pm` to get
requesting commands and send response.

All codes will be packaged in `xCAT-openbmc-py`
Directory layout for package by run `tree xCAT-openbmc-py/lib/python/agent`
```
xCAT-openbmc-py/lib/python/agent
├── agent.py
├── client.py
├── common
│   ├── __init__.py
│   ├── exceptions.py
│   ├── rest.py
│   ├── task.py
│   └── utils.py
├── hwctl
│   ├── __init__.py
│   ├── executor
│   │   ├── __init__.py
│   │   └── openbmc_power.py
│   ├── openbmc_client.py
│   └── power.py
└── xcatagent
    ├── __init__.py
    ├── base.py
    ├── openbmc.py
    ├── openbmc_rest.py
    └── server.py

4 directories, 18 files
```