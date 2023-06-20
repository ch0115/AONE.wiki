***
**Team 1 / Milestone #1 Approach**
1. Derive **Requirements** (FR, QA, Design constraint) 
2. Derive **Architectural drivers** (ASR) from requirements  
3. Determine proper **Tactics & Design decision** to satisfy Arhitectural drivers
4. Derive **Risks** in technical / non-technical aspect. 
5. Plan **Experiments** to confirm our design decisions from ASR and to address risks. 
6. Make overall **Project plan** including role, task, milestone (schedule).  
***

# Requirements
## Functional Requirements

![image](https://github.com/changjurhee/AONE/assets/101427090/21b8ecb7-c413-4ca0-92e0-06da920203a7)
![image](https://github.com/changjurhee/AONE/assets/101427090/5260b87a-e91c-406a-8066-8e7c42cb012b)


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

N | Type | Risk | Risck control action.
-- | -- | -- | --
1 | Non-technical risks | Technical background & experianeces of Team members to meet project schedule | Study Windows / C++ implementation and background domains.
2 | Technical Risks | Need reference / open source module for video transmission & quality configurations (Configuable codec, bitrate, etc) | Check reference and study materials to choose proper video transmission method to meet our QA requirements
3 | Technical Risks | Find feasibility for client-server topology for overall video conference transmission | Experiment #1 : Network bandwidth measurement in operating environment
4 | Technical Risks | Find way for client to check current network qualities (Bandwidth) | Experiment #1 : Network bandwidth measurement in operating environment
5 | Technical Risks | Find optimal video quality to gurantee communiation availability. | Experiment #2 : Finding the appropriate uplink / downlink video quality variables based on the operating network capacity and different number of participants,
6 | Technical Risks | Find way for client to check current video receiving qualities (Rendering Jitter, Frame drop) | Experiment #3 : Find an appropriate method to detect network jitter from the data receiving module's point of view when transmitting and receiving video or audio through UDPExperiment #4 : Find an appropriate method to detect packet loss from the data receiving module's point of view when transmitting and receiving video or audio through UDP


# Experiments

N | Experiments | Traceability
-- | -- | --
1 | Network bandwidth measurement in operating environment | Technical Risk, ASR
2 | Finding the appropriate uplink / downlink video quality variables based on the operating network capacity and different number of participants, | Technical Risk, ASR
3 | Find an appropriate method to detect network jitter from the data receiving module's point of view when transmitting and receiving video or audio through UDP | Technical Risk, ASR
4 | Find an appropriate method to detect packet loss from the data receiving module's point of view when transmitting and receiving video or audio through UDP | Technical Risk, ASR


## Experiment #1 : Network bandwidth measurement in operating environment
### Objective
 - Find an appropriate client-server topology based on measurement.
### Expected outcomes
 - List of video transmission method / software (e.g. Re-use project sample, integrate GStreamer library)
### Resource required
 - TBD
### Experiment description
 - TBD
### Duration
 - 1W
### Links and references
 - https://appia.tistory.com/606
 - https://www.geeksforgeeks.org/difference-between-star-and-mesh-topology/
 - https://www.linkedin.com/advice/1/what-pros-cons-mesh-vs-star-topology-terms

## Experiment #2 : Finding the appropriate uplink / downlink video quality variables based on the operating network capacity and different number of participants.
### Objective
 - To maintain the optimal transmission and reception bandwidth by finding the optimal video quality variable based on the network capacity and number of participants.
### Expected outcomes
 - List of optimal video quality configurations based on network conditions and number of participants
### Resource required
 - TBD
### Experiment description
 - TBD
### Duration
 - 1W
### Links and references
 -  gstreamer.freedesktop.org

## Experiment #3 : Find an appropriate method to detect network jitter from the data receiving module's point of view when transmitting and receiving video or audio through UDP 
### Objective
 - Using the jitter detection method, the system dynamically adjusts the size of the receiving buffer according to the degree of jitter so that call quality can be maintained.
### Expected outcomes
 - Method to detect network jitter from the data receiving module's point of view
### Resource required
 - TBD
### Experiment description
 - TBD
### Duration
 - 1W
### Links and references
 - TBD

## Experiment #4 : Find an appropriate method to detect packet loss from the data receiving module's point of view when transmitting and receiving video or audio through UDP
### Objective
 - Using the packet loss detection method, the system can dynamically compensate (e.g. duplicate packets) according to the degree of packet loss to maintain call quality.
### Expected outcomes
 - Method to detect network packet loss from the data receiving module's point of view 
### Resource required
 - TBD
### Experiment description
 - TBD
### Duration
- 1W
### Links and references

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
      - Experiment #1 
      - Experiment #2 
      - Implement basic Client application. (eg. Log console and several buttons for test)
      - Impelment basic Server applications. (eg. Log console and several buttons for test) 
      - Implement Client's P2P transaction module for video / audio including device driver interface
    - **W3 : Implementation** 
      - Refine architecture.      
      - Implement Client's Multi-point P2P transaction module for video / audio including device driver interface
      - Implement Client's Session manager. 
      - Implement Server's Session manager. 
      - Implement Server's database scheme & directory service. 
      - Experiment #3
      - Experiment #4 
      - Sumission Milestone #2
    - **W4 : Implementation & Integration**
      - Implement Client's User/Contact manager
      - Implement Server's User/Contact manager
      - Refine Client's UX for final evaluation
      - Refine Server's UX for final evaluation
      - Experiment #5
    - **W5 : System / Integration test**
      - Test & Validate overall features. 
      - Debug & improve system quality
      - Prepare presentation. 

