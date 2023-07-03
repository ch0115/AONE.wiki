### Second decompositions for MediaClient / MediaServer
### ![image](https://github.com/changjurhee/AONE/assets/3052540/557df8f1-77b5-401c-ac17-1efe80184079)

#### Element catalog
Element | Description
-- | -- 
MediaManager (Client/Server) | Responsible for the client/server media functions. Provides a media function interface to the session manager.
MediaStatsMonitor | Monitors and collects statistics related to video/audio playback and provides an interface for notifications.
MediaPipelineManager (Video/Audio) | Provides media sending and receiving functions using gstreamer (external library). It is the only module that depends on gstreamer and provides interfaces for sending/receiving media, checking RTP packet transmission status, and setting video/audio quality.
MediaClient::VideoQualityAdjuster(VQA) | _MediaStatsMonitor_ provides an interface to subscribe to Video Quality information and provide notifications when problems occur. Provides an interface for setting the video quality so that the bandwidth used for video transmission can be adjusted.
MediaServer::VideoQualityAdjuster(VQA) | Based on the video quality information received from the client, the size of the merged image is determined and the video quality change request is made to each client.

#### Behaviors
TBD

#### Related rationale
[ADR002 GStreamer as framework](https://github.com/changjurhee/AONE/wiki/ADR002-GStreamer-as-framework)