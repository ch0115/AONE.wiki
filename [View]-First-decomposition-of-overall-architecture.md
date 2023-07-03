# First Decomposition of **overall** architecutre

![image](https://github.com/changjurhee/AONE/assets/101427090/9ed22f8d-6241-4bd6-a0cf-219d5f8e77d1)

## Element catalog
Element | Description
-- | -- | 
SessionClient | Manage Account, Call/Conference sessions via Network with Server module, Controller behavior for UI
SessionServer | Manage Account, Call/Conference sessions, Database via Network with Client Module
Database | Storage for Account and Conference call data 
MediaClient | Transfer & Receive UDP Audio/Video data. Detect network status & change data throughput bandwidth
MediaServer | Same as MediaClient, Composte Audio/Video data and reply to all clients for STAR TOPOLOGY behavior. 

## Behaviors
N/A

## Related ADR
N/A  