## Experiment #3 : Verify that receiver can improve network jitter problems using the jitter buffer. 
### Objective
 - Using the jitter detection method, the system dynamically adjusts or reorder the size of the receiving buffer according to the degree of jitter so that call quality can be maintained.
## Status
[ Planned | **In progress** | Suspended | Canceled | Concluded]
- checking jitter detection method 
- Implemented GStreamer CLI Tool by Mr. Baek

### Expected outcomes
 - Appropriate jitter buffer size of the receiver to resist network jitter
### Resource required
 - Make some changes for creating jitter buffer and test it.
### Experiment description
 1. Make some jitter on network.
 2. Check if the receiver can detect the jitter.
 3. Observe receiver’s behavior for one minute as the buffer size changes.
### Duration
 - 1W
### Links and references
 - https://kb.smartvox.co.uk/voip-sip/rtp-jitter-audio-quality-voip/