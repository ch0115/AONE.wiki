# Experiment #4 :Verify that receiver can improve paket loss problems using duplication. 
## Objective
 - Using the packet loss detection method, the system can dynamically compensate (e.g. duplicate packets) according to the degree of packet loss to maintain call quality.

## Status
[Concluded]

## Expected outcomes
- Method to detect network packet loss from the data receiving module's point of view.
- Voice quality when applying compensating mechanism.
- [test environment](https://github.com/changjurhee/AONE/issues/35#issuecomment-1617853872)
- [test result](https://github.com/changjurhee/AONE/issues/35#issuecomment-1617882267)

## Resource required
 - GStreamer sample code & CLI tool.  
## Experiment description
 1. Make some loss on network.
 2. Make some changes for numbering packets and recovery mechanism to handle packet loss.
 3. Check if the receiver can detect and recovery(duplicate packets and reordering) packet loss.
## Duration
 - 1W
## Links and references
 - https://kb.smartvox.co.uk/voip-sip/rtp-jitter-audio-quality-voip/

## Related task
https://github.com/changjurhee/AONE/issues/35