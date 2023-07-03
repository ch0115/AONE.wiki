# ADR 003: Use jitter buffer for network jitter (for audio/video)

## Decision 
Use jitter buffer for network jitter (for audio/video)

## Rationale 
There are good reasons to employ;
- This element reorders out-of-order RTP packets and compensates network jitter using a buffer as they are received from a network source.
- Verifying this from our planned experiments. ([Experiment #3](https://github.com/changjurhee/AONE/wiki/Experiment-%233))

## Status
- Proposed

## Consequences
- Use rtp jitter buffer and optimize appropriate jitter buffer size of the receiver to resist network jitter by testing under real network environment where the system is will be used.