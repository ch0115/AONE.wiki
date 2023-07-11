

# Experiment #5 : Secure session communication using TLS . 
## Results and recommendations
> It is recommended to use the TLS protocol as it can enhance the security of communication between the client and server through confidentiality, integrity, and mutual authentication between the client and server.
We compared and tested the version with general TCP communication and TLS protocol applied. Wireshark tool was used for analysis. 

### NON TLS Communication
#### [Normal TCP]<br/>
<img src="https://github.com/changjurhee/AONE/assets/101652051/13620412-69c1-426b-81de-db78a6b42f1c" width="1000px" height="565px"></img><br/><br/>

### TLS Communication
#### [TLS - Client Hello]<br/>
<img src="https://github.com/changjurhee/AONE/assets/101652051/466ff8cb-b6de-406d-b60a-53bd1ff30b73" width="1000px" height="513px"></img><br/><br/>

#### [TLS - Server Hello]<br/>
<img src="https://github.com/changjurhee/AONE/assets/101652051/fe974808-f454-4e3b-b6b4-1ea3af48db3e" width="1000px" height="515px"></img><br/><br/>

#### [TLS - Application Data]<br/>
<img src="https://github.com/changjurhee/AONE/assets/101652051/e3836e72-665d-43d4-90aa-1b6cc5ad5d58" width="1000px" height="513px"></img><br/><br/>

#### Implement code
https://github.com/changjurhee/AONE/commit/329b96509381731cdac8c4a1728dc4899f3ef7d3

## Objective
 - Use TLS transfer security method for session communication between Server and Client
 
## Status
**Concluded**


## Expected outcomes
 - Data between sessions is encrypted using the TLS protocol.

## Resource required
 - openSSL openSource library.
 - laptop 1 (server, client)
 - WireShark for packet analysis.

## Experiment description
 1. Implement basic session communication logic
 2. Send RAW text data from client to server without any security method.
 3. Apply openSSL library and update session communiation logic.
 4. Send RAW text data from client to server with TLS integrations. 
 5. Check network data if RAW text data been encrypted using WireShark application
 6. Check TLS handshake message.

## Duration
 - 3D

## Links and references
 - https://en.wikipedia.org/wiki/Transport_Layer_Security
 - https://eunhyee.tistory.com/205