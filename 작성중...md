***
1. Requirement 를 도출하고. 
2. Requirement 중에서 AD / ASR 를 도출하고  
3. 그 ASR 을 달성하기 위한 Design decision 을 정하고
4. 이 Design desicion 의 유효성을 확인하기 위한 Experiments 를 설계하고 기대결과만들기 
5. Experiments와 role deifne을 포함한 전체적인 Project Plan 수립 
***


# Requirements
## Functional Requirements

![image](https://github.com/BrunoYoo/SAT/assets/101427090/a07570d3-aeba-4be4-8e57-60ad25878f1f)

Function | Description
-- | --
User management | System shall provide to register/ store user account with Email and password
User management | System shall provide to update / change user account for Email and password
User management | System shall provide to add / update user information such as Name, First Name, Address
User management | System shall provide the ability for the administrator to view user accounts and disable, enable, and delete user accounts.

## Constraints

Type | Description
-- | --
Constraint | NOT allowed to use any Session Initiation Protocols (SIP) or any VoIP libraries in source code or library form
Constraint | Operating system should be Microsoft Windows 10 or 11.
Constraint | Developer tool should be Microsoft Visual Studio Community 2022 (64-bit) Version 17.5.5 or later

## QA 

N | Type | Description | QA Scenario (Stimulus / Source of stiulus / Artifact / Environment / Response / Response measure) | Priority
-- | -- | -- | -- | --
1 | Performance | System shall adjust video quality as necessary to maintain communication quality (latency) as possible | When network condition changed (Jitter / Network Bandwidth) for system operation, system will change video transmission quality within 1 second to keep communication latency to the defined threshold. | 3
2 | Performance | System shall support audio only call mode for poor network condition | When network condition changed (Jitter / Network Bandwidth) to the minimum threshold for the video transmission, system will detect the condition within 1 second and change to audio only mode. | 1
3 | Availability | System shall check unexpected call drop and notify user of proper information | When active call dropped by user or unexpected network conditions, System will detect this condition within 1 seconds and notify user proper message. | 2
4 | Security | System shall save user password in secure way not to expored by attackers who extract user data from server | When attackers extract user data from server in any cases, user password data should not be identified. | 4

# ASR & Design decisions 
- Key QA requirement, Tactics, Design decision, Experiments plan, Risk assessment

N | Type | Description | Tactics | Design Decision | Experiments
-- | -- | -- | -- | -- | --
1 | Performance | System shall adjust video quality as necessary to maintain communication quality (latency) as possible | Manage work requests | Use dynamic video quality change logics by detecting realtime network conditions | #E1 Dynamic video quality changes
2 | Performance | System shall support audio only call mode for poor network condition | Manage work requests | Use dynamic video quality change logics by detecting realtime network conditions | #E1 Dynamic video quality changes
3 | Availability | System shall check unexpected call drop and notify user of proper information | Monitor Tactics | Use / Check Hearbeat signal to check condition of participant and determine call drop condition | #E2 Call drop experiments

## Experiment #1 : Dynamic video quality changes (QA : Performance)

### Objective
- To find the optimal video quality considering environmental factors that can affect network conditions using test PI router. 
- Team will find best possible video quality to meet low latency
- Team will define lowest possible video quality for audio only mode. 

### Expected outcome
- Video quality and error esult to find optimal video quality variables in 3 users conference call condition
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

## Experiment #2 : Detecting Call drop (QA : Performance)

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

