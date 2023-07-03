# C&C view for video quality adjustment AND improve audio & audio quality by applying jitterbuffer

This is a C&C view for
 : the video quality adjustment function according to the network condition
 : improve video & audio quality by applying jitterbuffer


![image](https://github.com/changjurhee/AONE/assets/48505133/52019819-7aef-43a3-b2f6-baf052d630bc)

## Element Catalog 
<html>
<body>
<!--StartFragment-->

Element | Description
-- | --
Client/ServerMediaManager | Responsible for the client's media functions. Provides a media function interface to the session manager.
VideoStatsMonitor | Monitors and collects statistics related to video playback and provides an interface for notifications.
ClientVideoQualityAdjuster(VQA) | VideoStatsMonitor provides an interface to subscribe to Video Quality information and provide notifications when problems occur. Provides an interface for setting the video quality so that the bandwidth used for video transmission can be adjusted.
Compositor | Video frames received from each client are merged into one frame. Depending on the setting, the client focusing function is performed.
ServerVideoQualityAdjuster(VQA) | Based on the video quality information received from the client, the size of the merged image is determined and the video quality change request is made to each client.
PipelineManager | Provides media sending and receiving functions using gstreamer (external library). It is the only module that depends on gstreamer and provides interfaces for sending/receiving media, checking RTP packet transmission status, and setting video quality.
rtpjitterbuffer | This is a filter that performs a response mechanism for jitter and lost errors for RTP packets received through buffer operation. When an audio packet is lost, an event is sent to the concealment filter and RTP packet reception information is collected.
videoscaler | This is a filter that adjusts the video resolution.
H.264Encoder | Performs video encoding and adjusts the content bitrate according to settings.

<!--EndFragment-->
</body>
</html>

## Behavior 
**Behavior-1 : the video quality adjustment function according to the network condition**
![image](https://github.com/changjurhee/AONE/assets/48505133/c5e3cf65-349e-4a48-a8e9-23996d0bd0d6)

**Behavior-2 : improve video & audio quality by applying jitterbuffer**
![image](https://github.com/changjurhee/AONE/assets/48505133/0d21d77a-8ea6-4817-84d6-e39eae40a141)

## Related ADR
- [Star-topology](https://github.com/changjurhee/AONE/wiki/ADR001-Star-Topology)
- [GStreamer-as-framework](https://github.com/changjurhee/AONE/wiki/ADR002-GStreamer-as-framework)
- [jitter-buffer-for-buffering](https://github.com/changjurhee/AONE/wiki/ADR003-jitter-buffer-for-buffering)
- [duplication packets for audio](https://github.com/changjurhee/AONE/wiki/ADR-004-Duplication-packets-for-audio)