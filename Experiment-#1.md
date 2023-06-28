
## Experiment #1 : Network bandwidth measurement in operating environment
### Results and recommendations 
- Max Bandwidth measured at **30Mbps** in Idle state. 
- Result of Measurement by iPerf : [**30 Mbps**](https://github.com/changjurhee/AONE/issues/28#issuecomment-1608803131)

![image](https://github.com/changjurhee/AONE/assets/85091738/e4ac357b-8d38-4334-a793-9445cffa7a22) 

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









































