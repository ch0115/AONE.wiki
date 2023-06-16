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

Category | Description
-- | --
User management | System shall provide to register/ store user account with Email and password
User management | System shall provide to update / change user account for Email and password
User management | System shall provide to add / update user information such as Name, First Name, Address
User management | System shall provide the ability for the administrator to view user accounts and disable, enable, and delete user accounts.
User management | System shall assign the user a unique contact identification name (contact identifier) for each user account using e-mail address or some other name chosen by the user if it does not conflict with other user’s contact identifiers already in the system.
User management | System shall provide a directory services capability that maps a device’s contact identifier to its current IP address.
User management | System shall notify the directory services component of the backend server of IP changes.
User management | System shall provide to create contact list by searching users by name, first name, address, email or contact identifier
User management | System shall provide to show contact list that user created
User Interface | Application shall be brought to the foreground during an incoming call.
User Interface | System shall allow user to input server IP address for interactions.
Device driver (Video) | System shall capture video from Laptop's camera for direct call & video conference
Device driver (Video) | System shall show direct call / video conference participants streaming video clip transferred via WiFi Network
Device driver (Audio) | System shall capture audio from Laptop's microphone for direct call & video conference
Device driver (Audio) | System shall play direct call / video conference audio transferred via WiFi Network
Device driver (Audio) | System shall provide acoustic echo cancellation (AEC) while captureing audio
Device driver (Audio) | System shall provide voice activation detection (VAD) while capturing audio and the user application shall not send voice data during periods of silence when the user is not speaking.
Direct call | System shall provide user to request Direct call with one participant contact identifier
Direct call | System shall provide user to request Direct call using using contacts list
Direct call | System shall show user of Direct call status and outcome (answered, busy or rejected) during the call initiation
Direct call | System shall notify user of Direct call status (Termination, Lost connection, conference status) during the active call status
Direct call | System shall show Direct call participant with their contact data with Name instead of contact identifier
Direct call | System shall notify users of lost Direct call connection
Direct call | System shall provide user to end the Direct call at any time.
Conference call | System shall provide to request/schedule Conference call with participant contact identifiers for particular date, time, and duration.
Conference call | System shall manage conference call IDs and distribute to participant via user application in an upcoming conference meeting list or via email
Conference call | System shall show Conference call participants info with their contact data with Name instead of contact identifier
Conference call | System shall notify user of Conference call status (Connection, Termination, Lost connection, conference status) with UX (Graphic / Text Notification) to user
Conference call | System shall provide user to end the Conference call at any time.
Conference call | System shall provides a graphical highlight to identify which participant is currently speaking.

## Design Constraint

Type | Description
-- | --
Constraint | NOT allowed to use any Session Initiation Protocols (SIP) or any VoIP libraries in source code or library form
Constraint | Operating system should be Microsoft Windows 10 or 11.
Constraint | Developer tool should be Microsoft Visual Studio Community 2022 (64-bit) Version 17.5.5 or later
Constraint | Utilize LG’s Wi-Fi network for normal application development, testing and demonstrations.  If desired, LG may provide teams with individual Wi-Fi routers.
Constraint | Use their own laptops for software development and to execute the user application and server software.
Constraint | Video is captured using Laptop's camera
Constraint | Audio is captured using Laptop's microphone
Constraint | The system must be completed and verified before the end of the training course.

## Quality Attribute 
- Impact : How much QA affet architectual decision. 
- Technical difficulty : How difficult the QA is in technical aspect
- Priority = Impact * 0.6 + Technical difficulty * 0.4

N | Type | Description | QA Scenario | Impact | Difficulty | Priority
-- | -- | -- | -- | -- | -- | --
1 | Performance | System shall adjust bandwidth as necessary to maintain communication quality (latency) as possible | When network condition changed (Jitter / Network Bandwidth) for system operation, system will determine & change bandwidth within 1 second to keep communication quality | 6 | 6 | 6
2 | Availability | System shall support audio only call mode to maintain call session in poor network condition | When network condition changed (Jitter / Network Bandwidth) to the minimum threshold for the video transmission, system will detect the condition within 1 second and change to audio only mode. | 6 | 5 | 5.6
3 | Performance | System shall support Conference calling setup & conference calling with at least 4 participants (echo cancel, clear voice, video) | When at least 4 participants joined to conference call session in system under normal network condition, the call (Setup, conferene, echo canel, clear voice, video) should work under 20% of video frame drop rate. | 7 | 5 | 6.2
4 | Availability | System shall check unexpected call drop and notify user of proper information | When active call dropped by unexpected conditions, System will detect this condition and notify user proper message within 3 seconds | 5 | 4 | 4.6
5 | Security | System shall save user password in secure way not to expored by attackers who extract user data from server | When attackers extract user data from server in any cases, user password data should not be identified. | 3 | 3 | 3
6 | Security | System shall transfer data for sessions, video data, audio streaming data between server & client in secure way. | Even if communication data between server and client is leaked by an outsider, communication must be encrypted so that original raw data should not be exposed. | 3 | 3 | 3
7 | Modifiability | Provide the ability for the developer/maintainer to easily add or replace codecs | When customer requested to change video transmission codec in design/implementation phase, developer should change / validate software within 5 hours. | 2 | 4 | 2.8
8 | Modifiability | Provide the ability for the developer/maintainer to easily add or replace encryption algorithms. | When customer requested to change encryption algorithm in design/implementation phase, developer should change / validate software within 5 hours. | 2 | 4 | 2.8

# ASR & Design decisions 
- Key QA requirement, Tactics, Design decision, Experiments plan, Risk assessment

N | Type | Description | Tactics | Design Decision | Experiments
-- | -- | -- | -- | -- | --
1 | Performance | System shall adjust bandwidth as necessary to maintain communication quality (latency) as possible | Manage work requests | Use dynamic video quality change logics by detecting realtime network conditions | #E5 Dynamic video quality changes
2 | Availability | System shall support audio only call mode to maintain call session in poor network condition | Monitor, Removal from service  | Turn off video capture/transfer by detecting realtime network conditions. | #E5 Dynamic video quality changes
3 | Performance | System shall support Conference calling setup & conference calling with at least 4 participants (echo cancel, clear voice, video) | Manage work requests | Use dynamic video quality change logics by detecting realtime network conditions | #E1 Dynamic video quality changes
4 | Availability | System shall check unexpected call drop and notify user of proper information | Monitor | Use / Check Hearbeat signal to check condition of participant and determine call drop condition | #E6 Call drop experiments

***

# Risks

- Non-technical risks (Plan, Effort, etc.)
  - Technical background & experianeces of Team members. 
  - Role assignment and schedule critical
- Technical Risks (Technology availability, etc.)
  - Find proper open source software modules and enough time to reference codes / documents for video transations (#E1)
  - Client to send video data Peer to Peer or to Server.
  - How to judge optimal video quality to gurantee communiation availability. (#E3)
  - How to judge current network quality (Network bandwidth, conditions) (#E4)


# Experiments

N | Experiments | Traceability
-- | -- | --
1 | Find video transmission method / software | Technical Risk
2 | Media server architecture feasibility | Technical Risk
3 | Measurement of receiving video quality (Rend. Jitter, Frame drop) | Technical Risk
4 | Measurement of network quality (bandwidth) | Technical Risk
5 | Dynamic video quality changes | Performance QA
6 | Call drop detection method | Available QA

## Experiment #1 : Find video transmission method / software
### Objective
- To find an appropriate technical method to implement the video transmission function from the implementation point of view.
### Expected outcomes
 - Technical implementation method for video transmission
### Resource required
 - TBD
### Experiment description
 - TBD
### Duration
 - TBD
### Links and references
 - TBD

## Experiment #2 : Media server architecture feasibility
### Objective
- When the server and several clients make a conference call by video transmission, find out how to transfer the video data of the client to the other party. (EG. HESH network, STAR network)
### Expected outcomes
- Multiple video transmission network scheme to be applied to our system
### Resource required
- TBD
### Experiment description
- TBD
### Duration
- TBD
### Links and references

## Experiment #3 : Measurement of receiving video quality 
### Objective
- Technical review to see if there is a way for the client to check the quality of the video received from the server/or the other party
- Software module to quantify the receiving video quality. 
### Expected outcomes
- TBD
### Resource required
- TBD
### Experiment description
- TBD
### Duration
- TBD
### Links and references
- TBD

## Experiment #4 : Measurement of network quality (bandwidth) 
### Objective
- Technical review to see if the client can measure/determine the network bandwidth currently configured
### Expected outcomes
- Software module to quantify the network bandwidth(quality) 
### Resource required
### Experiment description
### Duration
### Links and references

## Experiment #5 : Dynamic video quality changes 

### Objective
- To find the optimal transmission video quality depends on current network and receiving video status 
- Find best video quality to meet low latency in fixed buffer size.
- Define lowest possible video quality for audio only mode.
- Design software to change video quality dynamically using rendering jitter & frame drop. 

### Expected outcome
- Video quality and error esult to find optimal video quality variables in 4 users conference call condition
- Client module for dynamic video quality changes 

No. | Sender | Environment | Receiver | Result
-- | -- | -- | -- | --
1 | bit rate / fps (Target, query for customer) | drop, jitter, bandwidth | buffer size (latency, query for customer) | rendering jitter, drop

  | Sender | Environemnt | Environemnt | Receiver | Result | Result
-- | -- | -- | -- | -- | -- | --
No. | BitRate | Bandwidth | Jitter | Buffer size | Frame drop | Rendering Jitter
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

