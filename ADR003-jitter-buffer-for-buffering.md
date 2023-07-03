# ADR 003: Use jitter buffer for network jitter (for audio/video)

## Decision 
Use jitter buffer for network jitter (for audio/video)

## Rationale 
There are good reasons to employ;
- This element reorders and removes duplicate RTP packets as they are received from a network source.
- Verifying this from our planned experiments. ([Experiment #3](https://github.com/changjurhee/AONE/wiki/Experiment-%233))

## Status
Proposed

## Consequences
Describe here the resulting context, after applying the decision. All consequences should be listed, not just the "positive" ones. 