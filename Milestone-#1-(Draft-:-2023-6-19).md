***
**Team 1 / Milestone #1 Approach**
1. Derive **Requirements** (FR, QA, Design constraint) 
2. Derive **Architectural drivers** (ASR) from requirements  
3. Determine proper **Tactics & Design decision** to meet Arhitectural drivers
4. Derive **Risks** in technical / non-technical aspect. 
5. Plan **Experiments** to confirm our design decisions and to address risks. 
6. Make overall **Project plan** including role, task, milestone (schedule).  
***

# Requirements
## Functional Requirements

![image](https://github.com/changjurhee/AONE/assets/101427090/94ac9e19-b2d8-457d-bd3a-ecef44f92df3)

-- | Category | Description
--| -- | --
1 | User account | System shall allow user to register account with email and password If there is no user who has already registered with the same email
2 | User account | System shall allow user to change user information.
3 | User account | System shall provide user to log in using the previously registered email and password and server ID address in order to acquire the permission to use the system
4 | User account | System shall allow administrator to view / enable / disable / delete user accounts
5 | User account | System shall allow user to create own contact list by searching other registered user accounts using Email or Name
6 | User account | System shall allow user to add / remove contact item from own contact list.
7 | User Interface | System shall brought application to the foreground when incoming call alerts while application is minimized or another app is in foreground
8 | Direct call | System shall allow user to initiate direct call using previously created contacts list
9 | Direct call | System shall allow user to cancel direct call during call initiation
10 | Direct call | System shall allow user to end direct call while direct call is in active state
11 | Direct call | System shall show user outgoing status after call initiation until receiving user takes an action
12 | Direct call | System shall show user rejected information from remote user during direct call initiation
13 | Direct call | System shall show user state informations (User Busy, Dropped, Network error) during direct call initiation.
14 | Direct call | System shall show user incoming direct call notification during idle status.
15 | Direct call | System shall allow user to answer or reject incoming call via incoming direct call notification
16 | Conference call | System shall allow user to register(schedule) Conference call with participant's information and date, time, and duration.
17 | Conference call | System shall notify all participants of the conference call about the conference started when the registered conference start time of conference arrived
18 | Conference call | System shall allow user to join conference sessions that include users when the current time is the same as the Conference's time
19 | Conference call | System shall allow user to quit conference session during active conference call status
20 | Call session | System shall show video of every participants during active call / conference status
21 | Call session | System shall show contact information of every participants during active call / conference status
22 | Call session | System shall play audio of every participaints during active call / conference status
23 | Call session | System shall provide user acoustic echo cancellation (AEC) during active call / conference status
24 | Call session | System shall provide user voice activation detection (VAD) during active call / conference status
25 | Call session | System shall provides a graphical highlight to identify which participant is currently speaking during active call / conference status


## Design Constraint

-- | Description
-- | --
1 | System cannot be implemented using source code or libraries of other Session Initiation Protocol (SIP) or other VOIP solutions.
2 | System must operate on Microsoft Windows 10 or 11.
3 | System must be implemented using Microsoft Visual Studio Community 2022 (64-bit) Version 17.5.5 or later.
4 | System must utilize LG’s Wi-Fi network and PI4 test routers for application development, testing and demonstrations.
5 | System must be developed/demonstrated using the personal laptops of the training participants.
6 | System must use the video camera built into the laptop for video transmission of direct call / conference call.
7 | System must use the microphone built into the laptop for audio transmission of direct call / conference call.
8 | System shall support conference calling with maximum 10 participants


## Quality Attribute 
- Impact : How much QA affet architectual decision. 
- Technical difficulty : How difficult the QA is in technical aspect
- Priority = Impact * 0.6 + Technical difficulty * 0.4

N | QA requirement | Type | QA Scenario | Impact | Difficulty | Priority
-- | -- | -- | -- | -- | -- | --
1 | If the capacity of the network reduces, the system will maintain the call connection and there will be no noticeable delay or degradation in the quality of the audio and video connection and no noticeable lag will be introduced. | Performance | When network capability changed for system operation, system will keep call quality as MOS level 3 grade (Fair) | 8 | 8 | 8
2 | System shall support audio only call mode to maintain call session in poor network condition | Availability | When network quality reduced, system will detect the condition and change to audio only mode to maintain call connection. | 7 | 7 | 7
3 | System shall check unexpected call drop and notify user of proper information | Availability | When active call dropped by unexpected conditions, System will detect this condition and notify user proper message within 3 seconds | 5 | 4 | 4.6
4 | System shall save user password in secure way not to expored by attackers who extract user data from server | Security | When attackers extract user data from server in any cases, user password data should not be identified. | 3 | 3 | 3
5 | System shall transfer data for sessions, video data, audio streaming data between server & client in secure way. | Security | Even if communication data between server and client is leaked by an outsider, communication must be encrypted so that original raw data should not be exposed. | 3 | 3 | 3
6 | System shall provide the ability for the developer/maintainer to easily add or replace codecs | Modifiability | When customer requested to change video transmission codec in design/implementation phase, developer should change / validate software within 5 hours. | 2 | 4 | 2.8
7 | System shall provide the ability for the developer/maintainer to easily add or replace encryption algorithms. | Modifiability | When customer requested to change encryption algorithm in design/implementation phase, developer should change / validate software within 5 hours. | 2 | 4 | 2.8
8 | System shall respond user and notify quickly as possible to user for every user requests. | Performance | The status (Pass / Fail / InProgress, etc.) should be displayed within 1 seconds for every user's feature request. (Login, Request/End/Reject call, Search contact, Reserve/Join conference...) | 3 | 3 | 3
9 | System shall respond and notify quickly as possible to user for every external events | Performance | The status (Pass / Fail / InProgress, etc.) should be displayed within 1 seconds for every external events. (Incoming/Remote reject/Drop call, conference notification) | 2 | 3 | 2.4
10 | The system must be able to store a sufficient number of contacts. | Performance | When a user requests contact registration, the system must be able to register up to 100 contacts. | 2 | 2 | 2
11 | The system must be able to store a sufficient number of conference call reservations. | Performance | When a user requests conference call reservation, the system must be able to register up to 30. | 2 | 2 | 2


# ASR & Design decisions 
- Key QA requirement, Tactics, Design decision, Experiments plan, Risk assessment

N | Type | Description | Tactics | Design Decision | Related Experiments
-- | -- | -- | -- | -- | --
1 | Performance | If the capacity of the network reduces, the system will maintain the call connection and there will be no noticeable delay or degradation in the quality of the audio and video connection and no noticeable lag will be introduced. | Manage work requests | Use dynamic video quality change logics by detecting realtime network conditions | 1. Find video transmission method / software<br>2. Check MESH/STAR topology architecture feasibility <br>3. Measurement of network quality <br>4. Measurement of receiving video quality <br>5. Dynamic video quality changes
2 | Availability | System shall support audio only call mode to maintain call session in poor network condition | Monitor, Removal from service | Turn off video capture/transfer by detecting realtime network conditions. | 1. Find video transmission method / software<br>2. Check MESH/STAR topology architecture feasibility <br>3. Measurement of network quality <br>4. Measurement of receiving video quality <br>5. Dynamic video quality changes
3 | Availability | System shall check unexpected call drop and notify user of proper information | Monitor | Use / Check Hearbeat signal to check condition of participant and determine call drop condition | NA


***

# Risks

N | Type | Risk | Related Experiments
-- | -- | -- | --
1 | Non-technical risks | Technical background & experianeces of Team members to meet project schedule | -
2 | Technical Risks | Need reference / open source module for video transmission & quality configurations (Configuable codec, bitrate, etc) | 1. Find video transmission method / software
3 | Technical Risks | Find feasibility for client-server topology for overall video conference transmission | 2. Check MESH/STAR topology architecture feasibility
4 | Technical Risks | Find way for client to check current network qualities (Bandwidth) | 3. Measurement of network quality
5 | Technical Risks | Find way for client to check current video receiving qualities (Rendering Jitter, Frame drop) | 4. Measurement of receiving video quality (Rend. Jitter, Frame drop)
6 | Technical Risks | Find optimal video quality to gurantee communiation availability. | 5. Dynamic video quality changes

# Experiments

N | Experiments |   | Traceability
-- | -- | -- | --
1 | Find video transmission method / software |   | Technical Risk, ASR
2 | Check MESH/STAR topology architecture feasibility |   | Technical Risk, ASR
3 | Measurement of network quality (eg bandwidth) |   | Technical Risk, ASR
4 | Measurement of receiving video quality (eg. Rendering Jitter, Frame drop, Frame rate) |   | Technical Risk, ASR
5 | Dynamic video quality changes |   | Technical Risk, ASR

## Experiment #1 : Find video transmission method / software
### Objective
 - Find an appropriate technical method to transmit video.
### Expected outcomes
 - List of video transmission method / software (e.g. Re-use project sample, integrate GStreamer library)
### Resource required
 - Reference documentation or other reading materials
### Experiment description
 - Research technical information of VOIP, Open Source, ETC
 - (TBD) Check if operation can be verified by CLI or Code Integration of GStreamer library. 
### Duration
 - 1W
### Links and references
 - http://gstreamer.freedesktop.org

## Experiment #2 : Check MESH/STAR topology architecture feasibility 
### Objective
- To verify the feasibility of real-time video transmission between multiple users, receiving the streams, combining them through a media server, and retransmitting them.
### Expected outcomes
- Report/table comparing 2+ technologies/products/design alternatives (MESH and STAR network)
### Resource required
- Reference documentation or other reading materials
### Experiment description
- Research on the Internet for alternatives
- Study the documentation of a tool/framework
- (TBD) If possible, conduct testing through demo SW
### Duration
- 1W
### Links and references
- https://www.geeksforgeeks.org/difference-between-star-and-mesh-topology/
- https://www.linkedin.com/advice/1/what-pros-cons-mesh-vs-star-topology-terms

## Experiment #3 : Measurement of network quality (eg bandwidth) 
### Objective
- Find feasibility of getting real-time network status
### Expected outcomes
- Techical feasibility (Method or reference code) of network quality measurement
### Resource required
- Reading materials (eg. iPerf)
### Experiment description
- Research on the Internet for technical approach
- Study the documentation of a tool/framework
- (TBD) Run tests/benchmarks with reference/sample code
### Duration
- 1W
### Links and references
- https://appia.tistory.com/606

## Experiment #4 : Measurement of receiving video quality (eg. Rendering Jitter, Frame drop, Frame rate)
### Objective
- Find a way for the client to check the quality of the video received from the server/or the other party
### Expected outcomes
- Feasibility (Method or reference code) of receiving video quality measurement 
### Resource required
- Reading materials
- Project Sample code
- GStreamer open source library 
- PI Test router to change network condition
### Experiment description
- Study the documentation of tool/framework
- Transfer video data under poor network condition (using PI4)
- Validate any reference / candidate technology to check incoming video data
### Duration
- 1W
### Links and references

## Experiment #5 : Dynamic video quality changes 

### Objective
- Find the optimal video quality based on network conditions to maintain call quality
- Define lowest possible video quality for audio only mode.
- Implement software to change video quality dynamically depends on network condition. 

### Expected outcome
- Video quality & Network status tables
- Prototype code for dynamic video quality changes

<Example>
No. | Sender | Environment | Receiver | Result
-- | -- | -- | -- | --
1 | bit rate / fps (Target, query for customer) | drop, jitter, bandwidth | buffer size (latency, query for customer) | rendering jitter, drop

  | Sender | Environemnt | Environemnt | Receiver | Result | Result
-- | -- | -- | -- | -- | -- | --
No. | BitRate  | Bandwidth | Jitter | Buffer size | Frame drop | Rendering Jitter
1 | 64kpbs | 100mpbs | 30 | 100 | - | -
2 | 64kpbs | 200mpbs | 30 | 100 | - | -
3 | 64kpbs | 100mpbs | 50 | 100 | - | -
4 | 64kpbs | 200mpbs | 50 | 100 | - | -
5 | 64kpbs | 100mpbs | 30 | 200 | - | -
6 | 64kpbs | 200mpbs | 30 | 200 | - | -
7 | 64kpbs | 100mpbs | 50 | 200 | - | -
8 | 64kpbs | 200mpbs | 50 | 200 | - | -
9 | 128kbps | 100mpbs | 30 | 100 | - | -
10 | 128kbps | 200mpbs | 30 | 100 | - | -
11 | 128kbps | 100mpbs | 50 | 100 | - | -
12 | 128kbps | 200mpbs | 50 | 100 | - | -
13 | 128kbps | 100mpbs | 30 | 200 | - | -
14 | 128kbps | 200mpbs | 30 | 200 | - | -
15 | 128kbps | 100mpbs | 50 | 200 | - | -
16 | 128kbps | 200mpbs | 50 | 200 | - | -
17 | 256kbps | 100mpbs | 30 | 100 | - | -
18 | 256kbps | 200mpbs | 30 | 100 | - | -
19 | 256kbps | 100mpbs | 50 | 100 | - | -
20 | 256kbps | 200mpbs | 50 | 100 | - | -
21 | 256kbps | 100mpbs | 30 | 200 | - | -
22 | 256kbps | 200mpbs | 30 | 200 | - | -
23 | 256kbps | 100mpbs | 50 | 200 | - | -
24 | 256kbps | 200mpbs | 50 | 200 | - | -


![image](https://github.com/BrunoYoo/SAT/assets/101427090/b8ad8ef4-0a5c-46eb-9c83-997a00a99695)

### Resource required
- GSteamer CLI tool
- 5 laptops yo tun GStreamer CLI tool
- Rasbery PI Test router to change network condition (Drop, Jitter, Bandwidth)

### Experiment description
![image](https://github.com/BrunoYoo/SAT/assets/101427090/c8e96709-f64f-40f8-beec-9d2ffb9fc71b)

1. Setup 3 laptops in PI network environment 
2. Change each of 3 laptops variable (Video quality, Buffer size)
3. Change PI router's variable (drop, jitter, bandwidth)
4. Describe Result in the table 
5. Determin optimial video quality for 3 users, Audio only mode conditions

## Experiment #6 : Call drop detection method (QA : Availability)

### Objective
- To find the system can detect various kind of call drop condition and notify user of that information
- Team will find best possible Headbeat signal information & repeat time

### Expected outcome
- Proper heart beat repeat time (TBD)
- Client module for call drop detection

### Resource required
- 2 laptops 
- Intermediate client software which support only 1:1 TCP connection
- Rasbery PI Test router to make local network. 

### Experiment description

![image](https://github.com/BrunoYoo/SAT/assets/101427090/cad885ea-222b-412f-a20a-9e34f9a719db)

1. Setup 2 laptops in PI network environment 
2. Each client have below basic call session features. 
  1. Request call 
  2. Answer call 
  3. End call
  4. Disconnect TCP connection (for engineering purpose)
3. Make active call session between two clients. 
4. Disconnect TCP in one client and check the other clients detects call drop and notify user of that information

# Project Plan (Roadmap)

  - Division of roles
    - Architecture Documentation 
    - System development
      - Client (Window Application)
      - Server (Backend Application)
    - Experiments & Evaluation Test
  - Scheudle
    - **W1 : Analysis & Design**
      - Analysis requirement and define architecture drivers. 
      - Define overall architecture and roles
      - Understand system's technical aspect w/ Sample code
      - Sumission Milestone #1
    - **W2 : Design & Implementation**
      - Design more detailed architecture
      - Experiment #1 : Dynamic video quality changes
      - Experiment #2 : Detecting call drop
      - Implement basic Client application. (eg. Log console and several buttons for test)
      - Impelment basic Server applications. (eg. Log console and several buttons for test) 
      - Implement Client's P2P transaction module for video / audio including device driver interface
    - **W3 : Implementation** 
      - Refine architecture.      
      - Implement Client's Multi-point P2P transaction module for video / audio including device driver interface
      - Implement Client's Session manager. 
      - Implement Server's Session manager. 
      - Implement Server's database scheme & directory service. 
      - Sumission Milestone #2
    - **W4 : Implementation & Integration**
      - Implement Client's User/Contact manager
      - Implement Server's User/Contact manager
      - Refine Client's UX for final evaluation
      - Refine Server's UX for final evaluation
    - **W5 : System / Integration test**
      - Test & Validate overall features. 
      - Debug & improve system quality
      - Prepare presentation. 

