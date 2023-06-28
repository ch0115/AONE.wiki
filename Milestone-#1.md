***
**Team 1 / Milestone #1 Approach**
1. Derive [**Requirements**](Milestone-%231#requirements) (FR, QA, Design constraint) 
2. Derive [**Architectural drivers** (ASR)](Milestone-%231#quality-attribute) from requirements  
3. Determine proper [**Tactics & Design decision**](Milestone-%231#asr--design-decisions) to satisfy Arhitectural drivers
4. Derive [**Risks**](Milestone-%231#risks) in technical / non-technical aspect. 
5. Plan [**Experiments**](Milestone-%231#experiments) to confirm our design decisions from ASR and to address risks. 
6. Make overall [**Project plan**](Milestone-%231#project-plan) including role, task, milestone (schedule).  
7. [QnA](Milestone-%231#qna)
***

# Requirements
## Functional Requirements

**Use-case analyze**
![image](https://github.com/changjurhee/AONE/assets/101427090/63075722-ebf6-4612-8e94-82d13d3307ad)
**UI worflow analysis** 
![image](https://github.com/changjurhee/AONE/assets/101427090/c0cfeb74-08c8-4fae-9912-7a00bc0149ce)

N | Category | Description
-- | -- | --
1 | User account | System shall allow user to register account with email and password If there is no user who has already registered with the same email
2 | User account | System shall allow user to change user information.
3 | User account | System shall provide user to log in using the previously registered email and password and server ID address in order to acquire the permission to use the system
4 | User account | System shall allow administrator to view / enable / disable / delete user accounts
5 | User account | System shall allow user to create own contact list by searching other registered user accounts using Email or Name
6 | User account | System shall allow user to add / remove contact item from own contact list.
7 | User account | System shall save user password in secure way not to expored by attackers who extract user data from server
8 | User Interface | System shall brought application to the foreground when incoming call alerts while application is minimized or another app is in foreground
9 | Direct call | System shall allow user to initiate direct call using previously created contacts list
10 | Direct call | System shall allow user to cancel direct call during call initiation
11 | Direct call | System shall allow user to end direct call while direct call is in active state
12 | Direct call | System shall show user outgoing status after call initiation until receiving user takes an action
13 | Direct call | System shall show user rejected information from remote user during direct call initiation
14 | Direct call | System shall show user state informations (User Busy, Dropped, Network error) during direct call initiation.
15 | Direct call | System shall show user incoming direct call notification during idle status.
16 | Direct call | System shall allow user to answer or reject incoming call via incoming direct call notification
17 | Conference call | System shall allow user to register(schedule) Conference call with participant's information and date, time, and duration.
18 | Conference call | System shall notify all participants of the conference call about the conference started when the registered conference start time of conference arrived
19 | Conference call | System shall allow user to join conference sessions that include users when the current time is the same as the Conference's time
20 | Conference call | System shall allow user to quit conference session during active conference call status
21 | Call session | System shall show video of every participants during active call / conference status
22 | Call session | System shall show contact information of every participants during active call / conference status
23 | Call session | System shall play audio of every participaints during active call / conference status
24 | Call session | System shall provide user acoustic echo cancellation (AEC) during active call / conference status
25 | Call session | System shall provide user voice activation detection (VAD) during active call / conference status
26 | Call session | System shall provides a graphical highlight to identify which participant is currently speaking during active call / conference status
27 | Call session | System shall transfer data for sessions, video data, audio streaming data between server & client in secure way.

## Design Constraint

N | Description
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
1 | System shall maintains call quality without causing noticeable delay or degradation of audio and lag of video, If the capacity of network reduced, | Performance | When network capacity changed for system in normal operation condition, system will maintain call quality without user noticeable lag or delay | 9 | 8 | 8.6
2 | System shall maintains call quality without causing noticeable delay or degradation of audio and lag of video, If the amount of network jitter increases, | Availability | When amount of network jitter increased for system in normal operation condition, system will maintain call quality without user noticeable lag or delay | 8 | 8 | 8
3 | System shall maintains call quality without causing noticeable delay or degradation of audio and lag of video If the amount of packet/data loss increases in network | Availability | When amount of packet/data loss increased for system in normal operation condition, system will detect this abnormal condition and recover to maintain call quality | 8 | 8 | 8
4 | System shall check unexpected call drop and notify user of proper information | Availability | When active call dropped by unexpected conditions, System will detect this condition and notify user proper message within 3 seconds | 5 | 4 | 4.6
5 | System shall provide the ability for the developer/maintainer to easily add or replace codecs | Modifiability | When customer requested to change video transmission codec in design/implementation phase, developer should change / validate software within 5 hours. | 2 | 4 | 2.8
6 | System shall provide the ability for the developer/maintainer to easily add or replace encryption algorithms. | Modifiability | When customer requested to change encryption algorithm in design/implementation phase, developer should change / validate software within 5 hours. | 2 | 4 | 2.8
7 | System shall respond user and notify quickly as possible to user for every user requests. | Performance | The status (Pass / Fail / InProgress, etc.) should be displayed within 1 seconds for every user's feature request. (Login, Request/End/Reject call, Search contact, Reserve/Join conference...) | 3 | 3 | 3
8 | System shall respond and notify quickly as possible to user for every external events | Performance | The status (Pass / Fail / InProgress, etc.) should be displayed within 1 seconds for every external events. (Incoming/Remote reject/Drop call, conference notification) | 2 | 3 | 2.4
9 | The system must be able to store a sufficient number of contacts. | Performance | When a user requests contact registration, the system must be able to register up to 100 contacts. | 2 | 2 | 2
10 | The system must be able to store a sufficient number of conference call reservations. | Performance | When a user requests conference call reservation, the system must be able to register up to 30. | 2 | 2 | 2


# ASR & Design decisions 
- Key QA requirement, Tactics, Design decision, Experiments plan, Risk assessment

N | Type | Description | Tactics | Design Decision | Experiments to verify design decisions.
-- | -- | -- | -- | -- | --
1 | Performance | System shall maintains call quality without causing noticeable delay or degradation of audio and lag of video, If the capacity of network reduced, | Manage work requests | 1. Use STAR topology for efficient communication in multiple users within a limited bandwidth.<br>2. Change video quality dynamically considering network bandwidth and number of participants. | [Experiment #2](Milestone-%231-(2023-6-20)#experiment-2) : Find the correlation between network bandwidth and video quality.
2 | Availability  | System shall maintains call quality without causing noticeable delay or degradation of audio and lag of video, If the amount of network jitter increases, | Monitor | Detect network jitter and change receiving buffer in UDP receiver module | [Experiment #3](Milestone-%231-(2023-6-20)#experiment-3) : Verify that receiver can improve network jitter problems using the jitter buffer.
3 | Availability | System shall maintains call quality without causing noticeable delay or degradation of audio and lag of video If the amount of packet/data loss increases in network | Monitor | Detect packet loss and improve/recover that loss by duplicating previously received packet. | [Experiment #4](Milestone-%231-(2023-6-20)#experiment-4) : Verify that receiver can improve paket loss problems using duplication / reordering.


# Risks

N | Type | Risk | Risck control action.
-- | -- | -- | --
1 | Non-technical risks | Technical background & experiences of Team members to meet project schedule | - Study Windows / C++ demo implementation and background domains. 
2 | Technical Risks | Find proper video transmission method that supports quality configurations (Configuable codec, bitrate, etc) | - Check reference and study materials to choose proper video transmission method to meet our QA requirements. <br>- The current plan is to use the GStreamer Library. (Easy to change compression codec and apply encryption method plugin
3 | Technical Risks | Find feasibility for client-server topology for overall video conference transmission | [Experiment #1](Milestone-%231#experiment-1) : Network bandwidth measurement in operating environment
4 | Technical Risks | Find way for client to check current network qualities (Bandwidth) | [Experiment #1](Milestone-%231#experiment-1) : Network bandwidth measurement in operating environment
5 | Technical Risks | Find optimal video quality to gurantee communiation availability. | [Experiment #2](Milestone-%231#experiment-2) : Find the correlation between network bandwidth and video quality.
6 | Technical Risks | Find way for client to maintain current video receiving qualities (Rendering Jitter, Frame drop) | [Experiment #3](Milestone-%231#experiment-3) : Verify that receiver can improve network jitter problems using the jitter buffer.<br>[Experiment #4](Milestone-%231#experiment-4) : Verify that receiver can improve paket loss problems using duplication / reordering


# Experiments

N | Experiments | Traceability
-- | -- | --
[1](Milestone-%231#experiment-1) | Network bandwidth measurement in operating environment | Technical Risk, ASR
[2](Milestone-%231#experiment-2) | Find the correlation between network bandwidth and video quality. | Technical Risk, ASR
[3](Milestone-%231#experiment-3) | Verify that receiver can improve network jitter problems using the jitter buffer.| Technical Risk, ASR
[4](Milestone-%231#experiment-4) | Verify that receiver can improve paket loss problems using duplication / reordering. | Technical Risk, ASR

## Experiment #1 
### Network bandwidth measurement in operating environment
### Results and recommendations 
- Max Bandwidth measured at **30Mbps** in Idle state. 
- Result of Measurement by iPerf : [**30 Mbps**](https://github.com/changjurhee/AONE/issues/28#issuecomment-1608803131)
  - ![image](https://github.com/changjurhee/AONE/assets/85091738/e4ac357b-8d38-4334-a793-9445cffa7a22) 
- We determine **star topology** for efficient communication in multiple users within a limited bandwidth. 

### Objective
 - To measure the network environment in which the service will be launched.
 - To determine which topology strategy to adopt based on the measured network environment.
## Status
- **Concluded**

### Expected outcomes
- Maximum available bandwidth in a network environment using a Raspberry Pi as an AP.
- Precondition : 1Mbps for Video transfer (x2 for inbound + outbound)
- Total Bandwidth : Participation * connection per person

|| Mesh || MCU ||
-- | -- | -- | -- | --
Participation | connection per person | Total bandwidth (Mbps) | connection per person | Total bandwidth (Mbps)
2 | 1 | 2 | 2 | 4
3 | 2 | 6 | 2 | 6
4 | 3 | 12 | 2 | 8
5 | 4 | 20 | 2 | 10
6 | 5 | 30 | 2 | 12
7 | 6 | 42 | 2 | 14
8 | 7 | 56 | 2 | 16
9 | 8 | 72 | 2 | 18
10 | 9 | 90 | 2 | 20

### Resource required
 - 2 laptops installed iPerf software
 - Raspberry Pi 4 using AP

### Experiment description
- [x] Prepare two laptops with iPerf installed.
- [x] set up the raspberry pi as an AP environment.
- [x] Connect the wireless of the two laptops to the raspberry pi.
- [x] Measure the bandwidth using iPerf.

### Duration
 - 1W
### Links and references
- https://appia.tistory.com/606
- https://www.geeksforgeeks.org/difference-between-star-and-mesh-topology/
- https://www.linkedin.com/advice/1/what-pros-cons-mesh-vs-star-topology-terms

## Experiment #2 
### Find the correlation between network bandwidth and video quality.
### Objective
- To ensure that video quality(choppy, distorted) is maintained when reducing video resolution as network bandwidth decreases.

## Status
- **In progress**

### Expected outcomes
- Result, As network bandwidth decreases, lowering the video resolution preserves video quality (choppy, distortion).
- default : bitrate ?, image resolution 640x480 pixel (노트북 카메라 사양), 30 fps  

Suggested bitrate settings | Use  | Resolution
-- | -- | --
level 1 (ultra low) 50 kbps | O | 320 x 240 
level 2 (low) 120 kbps | O  | 320 x 240 
level 3 (medium) 250 kbps|  O |  480 x 360 
level 4 (high) 500 kbps| O  | 640 x 480 
level 5 (ultra high) 1 Mbps |  O | 640 x 480  

- 상기 테이블의 결과를 가지고 개별 해상도의 bit rate로 설정해서 대여폭을 변경하여 테스트를 진행 한다. 

suggested bitrate | selected image resolution | required target bandwidth ((s. bitrate + 300) * 4) | 3 | 2 | 1 | 0.5
-- | -- | -- | -- | -- | -- | -- 
60 kbps | 320 x 240 | 1440 kbps | TBD | TBD | TBD | TBD
120 kbps | 320 x 240 | 1680 kbps | TBD | TBD | TBD | TBD
250 kbps | 480 x 360 | 2200 kbps | TBD | TBD | TBD | TBD
500 kbps | 640 x 480 | 3200 kbps | TBD | TBD | TBD | TBD
1024 kbps | 640 x 480 | 5296 kbps | TBD | TBD | TBD | TBD

- required target bandwidth = (suggested bitrate + audio and header data size) x 4
  - where, 4 means star topology

### Resource required
 - 2 laptops installed GStreamer CLI tool
 - Raspberry Pi 4
 - Scripts that can change Pi's the max bandwidth
### Experiment description
 1. Transmit high quality video data using GStreamer CLI tool
 2. Reduce the available bandwidth on raspberry pi.
 3. Check video quality(choppy, distortion).
 4. Transmit video data with reduced quality using GStreamer.
 5. Check video quality(choppy, distortion).
### Duration
 - 1W
### Links and references
- gstreamer.freedesktop.org
- [동영상 해상도별 적정 비트레이트 계산법](https://rasdin.tistory.com/180) 
- [What Is the Best Bitrate Setting for H.264 Encoding](https://www.videoproc.com/media-converter/bitrate-setting-for-h264.htm)
  - ![image](https://github.com/changjurhee/AONE/assets/3052540/4f4950ba-0197-4c5d-82c9-fa0021511d15)

## Experiment #3
### Verify that receiver can improve network jitter problems using the jitter buffer. 
### Objective
 - Using the jitter detection method, the system dynamically adjusts or reorder the size of the receiving buffer according to the degree of jitter so that call quality can be maintained.
## Status
[ Planned | **In progress** | Suspended | Canceled | Concluded]
- checking jitter detection method 
- Implemented GStreamer CLI Tool by Mr. Baek

### Expected outcomes
 - Appropriate jitter buffer size of the receiver to resist network jitter
### Resource required
 - Make some changes for creating jitter buffer and test it.
### Experiment description
 1. Make some jitter on network.
 2. Check if the receiver can detect the jitter.
 3. Observe receiver’s behavior for one minute as the buffer size changes.
### Duration
 - 1W
### Links and references
 - https://kb.smartvox.co.uk/voip-sip/rtp-jitter-audio-quality-voip/

## Experiment #4
### Verify that receiver can improve paket loss problems using duplication / reordering. 
### Objective
 - Using the packet loss detection method, the system can dynamically compensate (e.g. duplicate packets, reordering) according to the degree of packet loss to maintain call quality.

## Status
[ Planned | **In progress** | Suspended | Canceled | Concluded]

### Expected outcomes
 - Method to detect network packet loss from the data receiving module's point of view.
 - Voice quality when applying compensating mechanism.
### Resource required
 - GStreamer sample code & CLI tool.  
### Experiment description
 1. Make some loss on network.
 2. Make some changes for numbering packets and recovery mechanism to handle packet loss.
 3. Check if the receiver can detect and recovery(duplicate packets and reordering) packet loss.
### Duration
 - 1W
### Links and references
 - https://kb.smartvox.co.uk/voip-sip/rtp-jitter-audio-quality-voip/

# Project Plan

### Overall Approach 

- Apply **STAR TOPOLOGY** that minimizes connection links to ensure performance and availability even in low bandwidth
- By using the proven **GStreamer** open source, development efficiency, product performance and stability, and ease of change are secured. (Apply appropriate compression codec/video settings, secure transmission method)
- Apply jitter buffer, replication, compression methods, etc. as a response strategy for jitter and drop.

_MESH vs STAR for project_

Type | Peer-to-Peer | [STAR topology] 
-- | -- | --
Overview | ![image](https://github.com/changjurhee/AONE/assets/101427090/5a2ae806-5f10-4103-a61b-3c50921c3f21) | ![image](https://github.com/changjurhee/AONE/assets/101427090/b80a028a-aa08-467e-9831-33f105b30261)
Benifits | - Use less server resource | - **More users & Higher picture quality on limited bandwidth**. <br>- Less Session management cost 
Challenges | - **Use more network bandwidth than STAR**<br>- More session management cost | - Use more server resources (Can cause roundtrip latency)

_Media server behavior on STAR Topology_

![image](https://github.com/changjurhee/AONE/assets/101427090/5a1da3c8-5f6e-4a0f-ac0f-ab4e1225fcc1)

### Basic structure and role distribution

- **Session Manager**: A module for managing user accounts and sessions
- **Media Server / Client** : GStreamer-based STAR TOPOLOGY (server-centered) application, module with availability guarantee strategy applied
- **Application**: A module that includes business logic that manages workflow, UX, and session 

## Module View
![image](https://github.com/changjurhee/AONE/assets/101427090/997f44b6-6f67-4ae7-8b86-a07eeb64198e)

## Roles

Category | Module | Role of module | Technical approach in Milestone #1 | LEAD | Support
-- | -- | -- | -- | -- | --
Client | Client application | - UX, Workflow | - Windows App / MFC | Changju.Rhee | Byungwook.Yoo
Client | Media Client (Video) | - Transmission : Start, Send, Receive, End- Detection : Jitter, Packet Drop | - Understanding TCP sample - Integrating GStreamer | Junsoo.Park | Jiung Choi
Client | Media Client (Audio) | - Transmission : Start, Send, Receive, End- Features : VAD AEC- Detection : Jitter, Packet Drop | - Understanding UDP sample code- Integrating GStreamer (TBD) | Junsoo.Park | Doosan.Baek
Client | Client Session Mananger | - Sessions : Login, Conference session, Direct Call, Contact managements | - Implement new session TCP connection. - Define & implement required session and database scheme | Kiseok Kwon | Chanho. Kim
Server | Server application | - UX, Workflow | - Windows App / MFC / ETC | Changju.Rhee | Byungwook.Yoo
Server | Media Server (Video) | - Transmission : Start, Send, Receive, End- Detection : Jitter, Packet Drop | - Understanding TCP sample - Integrating GStreamer | Junsoo.Park | Jiung Choi
Server | Media Server (Audio) | - Transmission : Start, Send, Receive, End- Detection : Jitter, Packet Drop | - Understanding UDP sample code- Integrating GStreamer (TBD) | Doosan.Baek | Doosan.Baek
Server | Server Session Manager | - Sessions : Login, Conference session, Direct Call, Contact managements | - Implement new session TCP connection. | Kiseok Kwon | Chanho. Kim
Server | Data Manager | - Database for account and conference data- Database interface for Session Manager | - Define & implement required session interface and database scheme | Kiseok Kwon | Chanho. Kim

## Roadmap

![image](https://github.com/changjurhee/AONE/assets/101427090/c815512d-44b2-4d04-a800-1c5e48de0ec8)

  - **W1 : Analysis & Design**
    - [x] Analysis requirement and define architecture drivers. 
    - [x] Define overall architecture and roles
    - [x] Understand system's technical aspect w/ Sample code
  - **W2 : Design & Implementation**
    - [x] Overall architecture 
    - [x] Experiment #1 
    - [ ] Experiment #2 
    - [ ] Experiment #3
    - [ ] Milestone #1 presentation
  - **W3 : Implementation** 
    - [ ] Refine architecture.      
    - [ ] Implement Client application. (eg. Log console and several buttons for test)
    - [ ] Impelment Server applications. (eg. Log console and several buttons for test) 
    - [ ] Implement Server Session module (Check feasibility)
    - [ ] Experiment #4
    - [ ] Implement UX workflows for client and server
    - [ ] Implement Database for session management
    - [ ] Implement video server / client
    - [ ] Implement audio server / client
    - [ ] Milestone #2 presentation
  - **W4 : Implementation & Integration**
    - [ ] Implement video server / client (cont).
    - [ ] Implement audio server / client (cont.)
    - [ ] Impelment server session logics
    - [ ] Integrate session interactions between server and clients. 
    - [ ] Integrate video / audio / session management logics
  - **W5 : System / Integration test**
    - [ ] Debug & improve system quality
    - [ ] Milestone #3 Presentation
## QnA
- 전송량을 실제 측정한 결과 (우리가 E1에서 도출하려는거) 빨리 내보아라.
- Session 을 위한 TCP 연결시 Security 보장방안은 마련했는가?
- Video 전송 대역폭이 나오지 않을때 Audio 만 전송되는것 고려해보았는가?
- Jitter나 Packet drop 을 복구할수 있는 방법은 "정확히" 어떤것인가? (하겠다는 말만 있음)
- Expeirment 에 현재 진행 상황이 없다.