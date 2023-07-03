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
2 | **Concluded**| [**Find the correlation between network bandwidth and video quality.**](https://github.com/changjurhee/AONE/wiki/Experiment-%232) | (Technical Risk) Find optmal video qualitity to gurantee communiation availability <br>(Performance QA) To make proper video bandwidth resize logics within network & participant condition
3 | InProgress | [**Verify that receiver can improve network jitter problems using the jitter buffer.**](https://github.com/changjurhee/AONE/wiki/Experiment-%233)| (Technical Risk ) How to check and recover network jitter <br>(Availability QA) System maintain call quality under amount of increated network jitter
4 | InProgress | [**Verify that receiver can improve paket loss problems using duplication / reordering.**](https://github.com/changjurhee/AONE/wiki/Experiment-%234) | (Technical Risk ) How to check and recover Data drop <br>(Availability QA) System maintain call quality under amount of increated data drop

## New experiment 
N | Status | Experiments | Risks / QA tracability / Issues
-- | -- | -- | --
5 | **Concluded** | [**Secure session communications using TLS**](https://github.com/changjurhee/AONE/wiki/Experiment-%235) | Milestone #1 feedback (from Paulo)<br>(Functional requirement)System shall transfer data for sessions between server & client in secure way.
6 | **Concluded** | [**Measure Video/Audio latency on Network topology we decide**](https://github.com/changjurhee/AONE/wiki/Experiment-%236) | (Performance QA) Check additional risk for STAR Topology

# Architecture Views

## Module View
> What is the architecture in terms of **the organization of code units and their dependencies**? (The team shall create a **module view** of the architecture.)

Link | Snapshot
-- | --
[**First decomposition of overall architecture**](https://github.com/changjurhee/AONE/wiki/%5BView%5D-First-decomposition-of-overall-architecture) | ![image](https://github.com/changjurhee/AONE/assets/101427090/4d6ad1ce-6ff4-4fb3-9fdc-838b8e08291d)
[**Second decompositions for ClientUI, Server UI, SessionClient, SessionServer, Database**](https://github.com/changjurhee/AONE/wiki/%5BView%5D-Decomposition-of-ClientUI-ServerUI-SessionClient-SessionServer-Database) | ![image](https://github.com/changjurhee/AONE/assets/101427090/4ef93f24-8e75-4710-ae14-1981d7cb91af)
[**Second decompoeitions for MediaClient, MediaServer**](https://github.com/changjurhee/AONE/wiki/%5BView%5D-Second-decompositions-for-MediaClient---MediaServer) | ![image](https://github.com/changjurhee/AONE/assets/101427090/c86c469b-01f1-42a7-926d-c1fd31a988c1)


## C&C View
> What is the architecture in terms of components and connectors (**runtime perspective**)? (The team shall create a **C&C/runtime view** of the architecture.)

Link | Snapshot
-- | --
[**C&C view for Media Client / Media Server**](https://github.com/changjurhee/AONE/wiki/%5BView%5D-Runtime-view-for-ClientUI---ServerUI---SessionClient---SessionServer---Database) | ![image](https://github.com/changjurhee/AONE/assets/101427090/d746e6a8-5670-4e87-93fd-c808442a61bf)
[**C&C view for video quality adjistment based on network conditions**](https://github.com/changjurhee/AONE/wiki/%5BView%5D-C&C-view-for-video-quality-adjustment-AND-improve-audio-&-audio-quality-by-applying-jitterbuffer) | ![image](https://github.com/changjurhee/AONE/assets/101427090/a70e39ee-c97b-4ca6-bb42-6e41add7ae34)

## Deployment view
> What is the architecture in terms of the supporting infrastructure (**deployment perspective**)? (The team shall create a **deployment view** highlighting component allocation to hardware elements and communication channels.)

Link | Snapshot
-- | --
[**Overall Deployment View**](https://github.com/changjurhee/AONE/wiki/%5BView%5D-Overall-Deployment-View) | ![image](https://github.com/changjurhee/AONE/assets/101427090/7a3abedf-2054-4713-a75d-11d54f48fdd7)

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
