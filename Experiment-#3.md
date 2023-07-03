# Experiment #3 : Verify that receiver can improve network jitter problems using the jitter buffer. 
## Objective
- Using the jitter detection method, the system reorder out of buffers received within the jitter buffer and play the buffers at constant rate so that call quality can be maintained.
- 허용 가능한 최대한 충분한 버퍼 사이즈를 확인 하여 시스템에 적용하겠다.

## Status
[ Planned | **In progress** | Suspended | Canceled | Concluded]
- checking jitter detection method 
- Implemented GStreamer CLI Tool by Mr. Baek

## Expected outcomes
 - Appropriate jitter buffer size of the receiver to resist network jitter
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
https://github.com/changjurhee/AONE/issues/34