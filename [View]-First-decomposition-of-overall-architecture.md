### First Decomposition of **overall** architecutre

![image](https://github.com/changjurhee/AONE/assets/101427090/9ed22f8d-6241-4bd6-a0cf-219d5f8e77d1)

#### Element catalog
Element | Description
-- | -- | 
[SessionClient](https://github.com/changjurhee/AONE/wiki/Milestone--%232#client-ui--server-ui--sessionclient--sessionserver) | Manage Account, Call/Conference sessions via Network with Server module, Controller behavior for UI
[SessionServer](https://github.com/changjurhee/AONE/wiki/Milestone--%232#client-ui--server-ui--sessionclient--sessionserver) | Manage Account, Call/Conference sessions, Database via Network with Client Module
[Database](https://github.com/changjurhee/AONE/wiki/Milestone--%232#client-ui--server-ui--sessionclient--sessionserver) | Storage for Account and Conference call data 
[MediaClient](https://github.com/changjurhee/AONE/wiki/Milestone--%232#mediaclient--mediaserver) | Transfer & Receive UDP Audio/Video data. Detect network status & change data throughput bandwidth
[MediaServer](https://github.com/changjurhee/AONE/wiki/Milestone--%232#mediaclient--mediaserver) | Same as MediaClient, Composte Audio/Video data and reply to all clients for STAR TOPOLOGY behavior. 

#### Behaviors
TBD

#### Related rationale
N/A  