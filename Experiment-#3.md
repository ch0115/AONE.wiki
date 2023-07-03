# Experiment #3 : Verify that receiver can improve network jitter problems using the jitter buffer. 
## Result
- Using jitter buffer is a right approach. The buffer size is the configurable value so that we need to optimize appropriate jitter buffer size of the receiver to resist network jitter by testing under real network environment where the system is will be used.
- Need to optimize an appropriate jitter buffer size of the receiver to resist network jitter

## Objective
- Using the jitter detection method, the system reorder out of buffers received within the jitter buffer and play the buffers at constant rate so that call quality can be maintained.

## Status
Concluded

## Expected outcomes
- Appropriate jitter buffer size of the receiver to resist network jitter
- [test environment](https://github.com/changjurhee/AONE/issues/34#issuecomment-1617692426)
- [test result](https://github.com/changjurhee/AONE/issues/34#issuecomment-1617770007)

## Resource required
 - Make some changes for creating jitter buffer and test it.

## Experiment description
 1. Make some jitter on network.
 2. Check if the receiver can detect the jitter.
 3. Observe receiver’s behavior for one minute as the buffer size changes.

## Duration
 - 1W
## Links and references
 - https://kb.smartvox.co.uk/voip-sip/rtp-jitter-audio-quality-voip/
 - https://gstreamer.freedesktop.org/documentation/netsim/index.html?gi-language=c
 - https://gstreamer.freedesktop.org/documentation/rtpmanager/rtpjitterbuffer.html?gi-language=c

## Related task
- https://github.com/changjurhee/AONE/issues/34