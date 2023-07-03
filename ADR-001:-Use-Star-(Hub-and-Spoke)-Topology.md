# ADR 001: Use Star (Hub and Spoke) Topology 
## Decision 
Use STAR topology instead of MESH topology. 

## Rationale 
- We derived Performance QA as an important ASR, and based on this, we want to reduce the network occupancy rate of the entire system by reducing the number of connections based on multiple participants in order to transmit the maximum quality video in a limited bandwidth. 
- We verified this from our planned experiments. ([Experiment #1](https://github.com/changjurhee/AONE/wiki/Experiment-%231), [Experiment #2](https://github.com/changjurhee/AONE/wiki/Experiment-%232))
- We worried about roundtrip latency but it was ok in evaluation environment ([Experiment #6](https://github.com/changjurhee/AONE/wiki/Experiment-%236#experiment-6--measure-videoaudio-latency-on-network-topology-we-decide))

## Status
- **Accepted**

## Consequences
- System can provide much higher video quality  
