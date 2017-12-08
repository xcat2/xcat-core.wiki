# Mini-design for OpenBMC rspconfig ntpservers

## Background

To provide a command to config ntpservers of OpenBMC for each network.

Set password: # curl c cjar -b cjar -k -H "Content-Type: application/json" -X  PUT  -d '{"data": ["xxxxxx"] }' https://x.x.x.x/xyz/openbmc_project/network/#NIC#/attr/NTPServers

## Interface

rspconfig <noderange> ntpservers

rspconfig <noderange> ntpservers=xxxxxx

## Status Machine

Get NTP Servers information 

LOGIN —> RSPCONFIG_GET

Set NTP Servers information

LOGIN —> RSPCONFIG_GET_(1)_ —> RSPCONFIG_SET_NTPSERVERS_REQUEST —> RSPCONFIG_SET_NTPSERVERS_RESPONSE -> RSPCONFIG_GET

> _(1)_ Get the NIC name that current IP configured on for the request URL.

## Display the result

For single Internet:

```
# rspconfig cn1 ntpservers 
cn1: BMC NTPServers: MN1
```

For multiple Internet:

```
# rspconfig cn1 ntpservers 
cn1: BMC NTPServers for eth0: MN1
cn1: BMC NTPServers for eth0_11: MN2
```