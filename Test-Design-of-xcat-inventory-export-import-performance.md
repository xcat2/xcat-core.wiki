# Test Design of xcat-inventory export/import performance

## Test steps:

1. Install xCAT
2. Install xcat-inventory
3. Create multipl nodes
4. Export configuration to *.yaml file, record time spent
5. Delete all nodes
6. Import configuration file, record time spent

## Scenario

* Number of test nodes

100/200/500/1000/2000/5000/10000

* Nodes types:

OpenBMC controlled PowerLE servers, IPMI controlled Power servers(commented out)

PowerKVM based VM nodes