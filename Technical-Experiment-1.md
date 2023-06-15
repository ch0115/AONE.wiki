# Experiment 1: Evaluation to check video transmission quality in a demo environment 
 
## Results and recommendations 
TO-DO: record here the partial or final conclusions and results of the technical experiment. 

## Objective 
(QA-P2) Provide high quality low latency with strategies for dealing with packet or data loss and jitter.
- To find the optimal quality of the Client's Video transmission quality by considering factors that can be set in the system and external environment w/ test PI router

## Status
[ **Planned** | In progress | Suspended | Canceled | Concluded]

*Add different statuses as you see fit.* 

## Expected outcomes
TO-DO: list the deliverables that the experiment is expected to produce. Examples: 
 - presentation to the team
 - report/table comparing 2+ technologies/products/design alternatives

| No. | Sender | Environment | Receiver | Result | 
| ---- | -----  | ----- | ---- | ---- |
|  1   | bit rate / fps (Target, query for customer) | drop, jitter, bandwidth, users (query for customer) | buffer size (latency, query for customer) | rendering jitter, drop |
 
![image](https://github.com/changjurhee/AONE/assets/3052540/725faf14-8bf4-4b92-bfeb-780ba0d6e7c7)

## Resources required
TO-DO: list the resources that are required to execute the experiment. They may include, for example: 
 - gstreamer software tools
 - Notebook 5 ea, 라즈베리파이 (Wi-Fi)
 - effort in person-days : 4M Day
 
## Experiment description
TO-DO: describe how do you intend to execute the experiment. It can be, for example, a sequence of activities to perform.
Activities may include, for example:
 - research on the Internet for alternatives
 - studying the documentation of a tool/framework
 - planning the experiments
 - writing script code for testing
 - running tests/benchmarks

**Example**

![image](https://github.com/changjurhee/AONE/assets/101427090/b3f152d3-6c28-4c2f-aba4-d618316cd524)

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


## Duration
TO-DO: indicate the deadline for concluding the experiment. Be realistic and make meeting the deadline a goal. If appropriate, 
indicate intermediary milestones. 
 - research on the Internet for alternatives : ~ 2023.06.16
 - studying the documentation of a tool/framework : ~ 2023.06.16
 - planning the experiments : ~ 2023.06.20
 - writing script code for testing : ~ 2023.06.21
 - running tests/benchm : ~ 2023.06.22

## Links and references
TO-DO: list here publications, web pages, etc. that contain information relevant to the experiment. 
- https://gstreamer.freedesktop.org/download/