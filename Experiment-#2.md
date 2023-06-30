# Experiment #2 : Find the correlation between network bandwidth and video quality.
## Results and recommendations
- We measured a correlation between network bandwidth and video quality.
- Determines to dynamically change video quality, taking into account network bandwidth and number of participants.

## Objective
- To ensure that video quality(choppy, distorted) is maintained when reducing video resolution as network bandwidth decreases.

## Status
- **Concluded**

## Expected outcomes
- Result, As network bandwidth decreases, lowering the video resolution preserves video quality (choppy, distortion).
- default : bitrate ?, image resolution 640x480 pixel (laptop camera resolution), 30 fps  

Suggested bitrate settings | Use  | Resolution
-- | -- | --
level 1 (ultra low) 50 kbps | O | 320 x 240 
level 2 (low) 120 kbps | O | 320 x 240 
level 3 (medium) 250 kbps| O | 480 x 360 
level 4 (high) 500 kbps| O | 640 x 480 
level 5 (ultra high) 1 Mbps | O | 640 x 480  

- The table below shows the test results by changing the bandwidth by setting the bit rate for each resolution using the results of the above table.

suggested bitrate | selected image resolution | required target bandwidth ((s. bitrate + 300) * 4) | 3 | 2 | 1 | 0.5
-- | -- | -- | -- | -- | -- | -- 
60 kbps | 320 x 240 | 1440 kbps | OK | OK | OK | OK
120 kbps | 320 x 240 | 1680 kbps | OK | OK | OK | OK
250 kbps | 480 x 360 | 2200 kbps | OK | OK | OK | NG
500 kbps | 640 x 480 | 3200 kbps | OK | OK | NG | NG
1024 kbps | 640 x 480 | 5296 kbps | NG | NG | NG | NG

- required target bandwidth = (suggested bitrate + audio and header data size) x 4
  - where, 4 means star topology

## Resource required
 - 2 laptops installed GStreamer CLI tool
 - Raspberry Pi 4
 - Scripts that can change Pi's the max bandwidth

## Experiment description
 1. [Transmit high quality video data using GStreamer CLI tool](https://github.com/changjurhee/AONE/wiki/Test-Details-for-Media)  
 2. Reduce the available bandwidth on raspberry pi.
 3. Check video quality(choppy, distortion).
 4. Transmit video data with reduced quality using GStreamer.
 5. Check video quality(choppy, distortion).

## Duration
 - 1W

## Links and references
- gstreamer.freedesktop.org
- How to calculate optimal Bitrate from video resolution (https://rasdin.tistory.com/180) 
- [What Is the Best Bitrate Setting for H.264 Encoding](https://www.videoproc.com/media-converter/bitrate-setting-for-h264.htm)
- Reference Table : <br> ![image](https://github.com/changjurhee/AONE/assets/3052540/4f4950ba-0197-4c5d-82c9-fa0021511d15)

## Appendix  
### Current limitation of WeWork Network Environment
- We have to use 5GHz WIFI and 2.4GHz WIFI to utilize Rasberry PI4 Router as evaluation condition. 
<br>But the **current Wework environment is limited to a very low bandwidth due to the congestion of the 2.4GHz band WIFI network.**
- Better to ask mentors about the evaluation environment and get their feedback.

![image](https://github.com/changjurhee/AONE/assets/101427090/6599a92f-697d-4706-abff-1febb9bc65ac)

### Calculation and Margin including Video Header and Audio

![image](https://github.com/changjurhee/AONE/assets/101427090/c00de5c6-6ee8-4069-87a4-bcf98cc8ad21)
