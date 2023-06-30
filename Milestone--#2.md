> Again, the submission can be informal documents describing the team’s current understanding of the items listed below.  The mentors will be meeting with the teams to ask follow up questions.
# Project Plan

> How has the plan changed?<br>
Has the team been **actively assessing risk and updating** the plan accordingly?<br>
Does the team have a plan for any **remaining significant issues/risks**<br>
Does the team have a **reasonable construction plan**?<br>

## Overview
![image](https://github.com/changjurhee/AONE/assets/101427090/efe17c3a-6f3b-4424-a114-dceb0a3063b9)

- Experiment takes time due to environmental factors and more complicated experiment process than initially planned
- Additional experiments and technical analysis were conducted to satisfy the requirements.
- The roles of modules and team members have been rebalanced in the design process.

## Detailed Tasks
- Team 1 changed the process to register individual tasks as issues, share statuses, and update progress using GITHUB Kanban
- Project : https://github.com/users/changjurhee/projects/3/views/1
- Issues : https://github.com/changjurhee/AONE/issues
![image](https://github.com/changjurhee/AONE/assets/101427090/4fbd84e4-c381-4001-a708-9c6130351e67)

## Architecture approach 

- ([Availablity ASR](Milestone-%231#asr--design-decisions)) Apply jitter buffer for network jitter (for audio/video)
- ([Availablity ASR](Milestone-%231#asr--design-decisions)) Apply packet duplication for netwrok packet drop (for audio)
- ([Performance ASR](Milestone-%231#asr--design-decisions)) Apply dynamic video quality change rule for network condition changes 
- ([Technical RISK](https://github.com/changjurhee/AONE/wiki/Milestone-%231#risks)) Use STAR TOPOLOGY that minimizes connection links to ensure performance and availability QA in low bandwidth
- ([Technical RISK](https://github.com/changjurhee/AONE/wiki/Milestone-%231#risks)) Use the proven GStreamer open source for development efficiency, stability, secured data transfer w/ plugin module.

# Experiments/Results
> **What experiments** have been conducted?<br>
Have **the results of the experiments** addressed the open questions/issues?<br>
**What experiments** remain?<br>
Are **the experiments focused on issues relevant** to the overall goals of the system?<br>

## Status
N | Status | Experiments | Risks / QA tracability / Issues
-- | -- | -- | --
1 | **Concluded** | [**Network bandwidth measurement in operating environment**](https://github.com/changjurhee/AONE/wiki/Experiment-%231) | (Technical Risk) Find Video transfer throughput to meet Performance ASR within STAR topology. 
2 | InProgress | [**Find the correlation between network bandwidth and video quality.**](https://github.com/changjurhee/AONE/wiki/Experiment-%232) | (Technical Risk) Find optmal video qualitity to gurantee communiation availability <br>(Performance QA) To make proper video bandwidth resize logics within network & participant condition
3 | InProgress | [**Verify that receiver can improve network jitter problems using the jitter buffer.**](https://github.com/changjurhee/AONE/wiki/Experiment-%233)| (Technical Risk ) How to check and recover network jitter <br>(Availability QA) System maintain call quality under amount of increated network jitter
4 | InProgress | [**Verify that receiver can improve paket loss problems using duplication / reordering.**](https://github.com/changjurhee/AONE/wiki/Experiment-%234) | (Technical Risk ) How to check and recover Data drop <br>(Availability QA) System maintain call quality under amount of increated data drop

## New experiment 
N | Status | Experiments | Risks / QA tracability / Issues
-- | -- | -- | --
5 | **Concluded** | [**Secure session communications using TLS**](https://github.com/changjurhee/AONE/wiki/Experiment-%235) | Milestone #1 feedback (from Paulo)<br>(Functional requirement)System shall transfer data for sessions between server & client in secure way.
6 | **Concluded** | [**Measure Video/Audio latency on Network topology we decide**](https://github.com/changjurhee/AONE/wiki/Experiment-%236) | (Performance QA) Check additional risk for STAR Topology

# Architecture 
> What is the architecture in terms of **the organization of code units and their dependencies**? (The team shall create a **module view** of the architecture.)

## Module View
### Overall

![image](https://github.com/changjurhee/AONE/assets/101427090/9ed22f8d-6241-4bd6-a0cf-219d5f8e77d1)

#### Element catalog
Element | Description
-- | -- | 
[SessionClient](https://github.com/changjurhee/AONE/wiki/Milestone--%232#client-ui--server-ui--sessionclient--sessionserver) | Manage Account, Call/Conference sessions via Network with Server module, Controller behavior for UI
[SessionServer](https://github.com/changjurhee/AONE/wiki/Milestone--%232#client-ui--server-ui--sessionclient--sessionserver) | Manage Account, Call/Conference sessions, Database via Network with Client Module
[Database](https://github.com/changjurhee/AONE/wiki/Milestone--%232#client-ui--server-ui--sessionclient--sessionserver) | Storage for Account and Conference call data 
[MediaClient](https://github.com/changjurhee/AONE/wiki/Milestone--%232#mediaclient--mediaserver) | Transfer & Receive UDP Audio/Video data. Detect network status & change data throughput bandwidth
[MediaServer](https://github.com/changjurhee/AONE/wiki/Milestone--%232#mediaclient--mediaserver) | Same as MediaClient, Composte Audio/Video data and reply to all clients for STAR TOPOLOGY behavior. 
  
### ClientUI, Server UI, SessionClient, SessionServer, Database 

![image](https://github.com/changjurhee/AONE/assets/101427090/3b0d26cb-cf54-4e5b-9fad-a30aba7220bf)

#### Element catalog
Element | Description
-- | -- | 
AccountManager | Account
CallsManager |  Manager client call status and communicate with MediaClient for UDP Trigger / participant management / state notification
TelephonyManager | Manager server call status and communicate with MediaServer for UDP Trigger / participant management / state notification
DataManager | Create and Manage database for Account and Conference

### MediaClient / MediaServer
![image](https://github.com/changjurhee/AONE/assets/3052540/f4d75eb4-f421-41ab-8bcb-b81e8b722918)

#### Element catalog
Element | Description
-- | -- 
MediaManager | Create/Delete MediaPipelines (Video/Audio)
VideoMediaPipeline | Transfer & Receive UDP Video data. Using GSreamerWrapper.
AudioMediaPipeline | Transfer & Receive UDP Audio data. Using GSreamerWrapper.
MediaStatsMonitor | Detect network status. (employ observer pattern)
VideoQualityAdjuster | change data throughput bandwidth. Notify Video Quality, Set Video Quality 
AudioQualityAdjuster | change data throughput bandwidth. Notify Audio Quality, Set Audio Quality

## C&C/runtime view
> What is the architecture in terms of components and connectors (**runtime perspective**)? (The team shall create a **C&C/runtime view** of the architecture.)

### ClientUI / ServerUI / SessionClient / SessionServer / Database
![image](https://github.com/changjurhee/AONE/assets/101427090/59a77109-f117-4f2b-8af8-d1d7d3a77438)

#### Element catalog

Element | Description
-- | -- | 
SessionClient | Manage Account, Call/Conference sessions via Network with Server module, Controller behavior for UI
SessionServer | Manage Account, Call/Conference sessions, Database via Network with Client Module
Database | Storage for Account and Conference call data 
MessageSender | Send TCP data to peer
MessageReceiver | Receive TCP data from peer 

### Media Client / Server
![image](https://github.com/changjurhee/AONE/assets/3052540/99b60c8a-ef14-462f-a6c0-18124ad4f37e)

#### Element catalog
Element | Description
-- | -- | 
TBD | TBD

## Deployment view
> What is the architecture in terms of the supporting infrastructure (**deployment perspective**)? (The team shall create a **deployment view** highlighting component allocation to hardware elements and communication channels.)

![image](https://github.com/changjurhee/AONE/assets/3052540/eba97c08-689b-45f9-bd1d-b59aa2a9f482)

## Behaviors

### Direct Call Sequences
![image](https://github.com/changjurhee/AONE/assets/101427090/d2f2d55e-4366-46a4-ae2f-f53025e67fe8)

### Conference Call Sequences
![image](https://github.com/changjurhee/AONE/assets/101427090/82796797-748d-49a9-8840-89a0eb4fab6e)

### User & Account Sequences
![image](https://github.com/changjurhee/AONE/assets/101427090/3c5686ac-2a85-49df-b556-8a94ac6a50f9)

### Change video quality dynamically considering network bandwidth and number of participants.
- Communication Diagram 
![image](https://github.com/changjurhee/AONE/assets/3052540/a8ccffe2-3a6d-4f99-b3ff-25015e8c120f)

### Reordering & Duplicating Packets
Loss Concealment only applies to Audio

![image](https://github.com/changjurhee/AONE/assets/101427090/1197a270-e492-4b24-9ccf-c2ebda4b3f05)

## ADR
### Use Star Topology 
#### Desicion
- Use STAR topology instead of MESH topology. 
#### Rationale
- We derived Performance QA as an important ASR, and based on this, we want to reduce the network occupancy rate of the entire system by reducing the number of connections based on multiple participants in order to transmit the maximum quality video in a limited bandwidth. 
- We verified this from our planned experiments. ([Experiment #1](https://github.com/changjurhee/AONE/wiki/Experiment-%231), [Experiment #2](https://github.com/changjurhee/AONE/wiki/Experiment-%232))
- We worried about roundtrip latency but it was ok in evaluation environment ([Experiment #6](https://github.com/changjurhee/AONE/wiki/Experiment-%236#experiment-6--measure-videoaudio-latency-on-network-topology-we-decide))
#### Status : 
- **Accepted**
#### Consequences
- System can provide much higher video quality  
 

---
> Have **the experiments** led to **a refinement of the architecture**?<br>
Does **the team understand the architectural approaches** they have/will realize? <br>
Do **the architectural approaches** align with the goals of the system? <br>
Are **there significant concerns** that have not been addressed? <br>
Has **the architecture been evaluated**?
