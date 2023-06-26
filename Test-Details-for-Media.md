This page describes any kinds of test details for the project and the experiments.

* (gst) Basic usage of gstreamer
* (gst) Key gstreamer elements for the QA requirements
* (gst) Demo for M2 with all key features(h.264, opus, RTP over UDP, aes128, scaling, compositor, router, 10 participants)
* (env) Test environment
* (env) Test data
* (env) Scripting of IP Router for controlling bandwidth, jitter and loss.
* (net) Detecting and compensating decreased network bandwidth
* (net) Detecting and compensating network jitter
* (net) Detecting and compensating packet loss
* (lat) Optimizing and measuring latency
* (sec) En/Decrypting audio and video data

# (gst) Basic usage of gstreamer
- [x] 테스트 환경 구축을 위한 점검 https://github.com/changjurhee/AONE/discussions/26

# Key gstreamer elements for the QA requirements

## h264enc
- [X] 사용법 확인

### references
* https://gstreamer.freedesktop.org/documentation/x264/index.html
* https://www.manpagez.com/html/gst-plugins-ugly-plugins-1.0/gst-plugins-ugly-plugins-1.0-1.14.0/gst-plugins-ugly-plugins-x264enc.php
* https://trac.ffmpeg.org/wiki/Encode/H.264
* https://superuser.com/questions/564402/explanation-of-x264-tune
* https://myserena.tistory.com/89
* https://doc-kurento.readthedocs.io/en/latest/knowledge/h264.html


## RTP pay/depayloader

## compositor

## gstrtpjitterbuffer
