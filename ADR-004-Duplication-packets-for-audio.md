# ADR 004: Use duplication packets for audio

## Decision 
Using the packet loss detection method, the system can dynamically compensate (e.g. duplicate packets) according to the degree of packet loss to maintain call quality.

## Rationale 
There are good reasons to employ;
- This element decodes a OPUS stream to raw integer audio. 
- Verifying this from our planned experiments. ([Experiment #4](https://github.com/changjurhee/AONE/wiki/Experiment-%234))

## Status
- Proposed

## Consequences
- Use rtp jitter buffer and optimize appropriate jitter buffer size of the receiver to resist network jitter by testing under real network environment where the system is will be used.