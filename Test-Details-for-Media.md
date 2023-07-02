This page describes any kinds of test details for the project and the experiments.

- 서버가 스타토폴로지 상능을 감당 가능한지 확인
  - (receiving udp + depayloading rtp + decoding h264 + scaling) ×10.
  - compositing (a.conf call에서는 어차피 작은 사이즈로 스케일링 할거면 클라이언트가 첨부터 이미지 사이즈를 줄여서 보낼까? b.클라이언트에서 비디오 출력영역 최대사이즈는 고정되어 있고, 인원수에 따른 개별 비디오 사이즈도 고정되어 있음)
  - http://trac.gateworks.com/wiki/Yocto/gstreamer/compositing
  - encoding h264 + payloading rtp + sending udp
  - 여기에 오디오도 병렬수행 해야함..
- runtime에 video resolution 변경/송신 및 수신/렌더링 가능한지
- resolution, bitrate, fps 변경해가며 h.264 video quality 확인. (mjpeg과 비교)
- x264enc element의 인코딩 tuning가능한 값들 확인 및 영향 파악(latency, 인/디코딩 성능에 영향) 
  - https://trac.ffmpeg.org/wiki/Encode/H.264
  - https://superuser.com/questions/564402/explanation-of-x264-tune
  - https://gstreamer.freedesktop.org/documentation/rtpmanager/rtpjitterbuffer.html?gi-language=c
- 지터버터가 폴트 디텍션 잘 하는지 확인. (디텍션 및 재생품질 관련 metrics 취합)
- 지터버퍼가 loss, drop 폴트를 잘 리커버리 하는지 확인
- loss, drop, bandwidth 조작시 시스템 동작성 확인
- 파이프라인 end to end 레이턴시 확인(gstreamer동작 분석 필요)

--------------------------------------------------------  

* Target Specification of the Voip System
* (gst) Basic usage of gstreamer
* (gst) How to use gst-launch-1.0 for the Voip system
* (gst) Key gstreamer elements
* (gst) Demo for M2 with all key features(h.264, opus, RTP over UDP, aes128, scaling, compositor, router, 10 participants)
  * 4 client 연경 후 jitter or drop을 줘서 품질이 떨어지기 시작하는 설정값을 찾고 그 언저리의 값으로 셋팅해 놓은 상태에서 우리의 택틱 테스트.
* (env) Test environment
  * bandwidth + jitter or drop 설정 후 iperf를 이용해서 네트워크 가용 대역폭 측정
  * mjpeg은 초당 5.5mbps(https://webcamtests.com/), h.264로 할경우 mjpeg과 비슷한 화질을 얻으려면 x264enc의 bitrate속성을 몇으로 설정해야 하는지 눈으로 확인
  * 10명 참여시 필요 대역폭 산술적으로 계산(mesh/star, mjpeg/h.264)
  * Implementatin GStreamer CLI Experiment Tool
  * [#25](https://github.com/changjurhee/AONE/issues/25#issue-1766960248) Update environment for GStreamer and OpenCV
* (env) How to measure QA requirements
* (env) Test data
* (env) Scripting of IP Router for controlling bandwidth, jitter and loss.
* (net) Detecting and compensating decreased network bandwidth
* (net) Detecting and compensating network jitter
  * gstreamer의 rtpjitterbuffer의 사용법 스터디
* (net) Detecting and compensating packet loss
* (lat) Optimizing and measuring latency
  * [x] latency를 줄이기 위해서 마이크 read block size, 네크워크 전송 packet size, 출력 write block size 값 설정 가능한지 확인
  * how to measure the latency https://github.com/changjurhee/AONE/issues/30 
* (sec) En/Decrypting audio and video data

----------------------------------------------

# Target Specification of the Voip System
* Audio Latency : less than 300ms
> https://netbeez.net/blog/impact-of-packet-loss-jitter-and-latency-on-voip/
>
> At 100 ms of latency, the users start talking on top of each other, and at 300 ms, the conversation becomes impossible to follow..

* Video Latency
* Required minimum bandwidth table
* Maximum drop rate and network jitter to maintain communication

# (gst) Basic usage of gstreamer
- [x] 테스트 환경 구축을 위한 점검 https://github.com/changjurhee/AONE/discussions/26

# (gst) How to use gst-launch-1.0 for the Voip system
## Sending Audio on Client
`wasapi2 low-latency=true ! audioconvert ! opusenc frame-size=10 ! rtpopuspay ! udpsink host=x port=y sync=false processing-deadline=0`

* ~~`audioresample ! "audio/x-rae,channels=1,rate=16000" ! opusenc`~~ : ~~오디오 트래픽을 줄이기 위함.~~ 기본 channels=2,rate=48000. 2ch,48000 or 1ch,16000 모두 opus encoding이후의 사이즈는 동일한 것으로 확인됨. 따라서 1ch,16000으로 해도 오디오 트래픽이 줄지 않으므로 그냥 2ch,48000 사용.
* `opusenc frame-size=10`
* `udpsink host=x port=y sync=false processing-deadline=0` : sync=false 함으로써 udpsink에 패킷이 도착하자마자 바로 전송. 스피커 출력이 아니기 때문에 sync를 맞출 필요가 없음. processing-deadline=0을 통해 파이프라인 내부의 latency제거.

## Receiving Audio on Client
`udpsrc port=x ! "application/x-rtp,payload=96,media=audio,encoding-name=OPUS" ! rtpjitterbuffer latency=80 do-lost=true ! rtpopusdepay ! opusdec plc=true min-latency=5000000 ! audioresample ! audioconvert ! wasapi2sink low-latency=true sync=true`
* `rtpjitterbuffer latency=80 do-load=true` : 버퍼사이즈를 80ms로 셋팅하여 80ms내의 네트워크 지터 및 out-of-order는 지터버퍼로 해결 가능. do-lost를 통해 lost packet 발생 시 down stream element로 이벤트 전달
* `opusdec plc=true min-latency=5000000` : plc(Perform packet loss concealment)를 셋팅. output data 사이즈는 5ms단위로 줄여서 latency 개선.

(!) rtpjitterbuffer latency는 sink의 버퍼사이즈까지 고려해서 설정해야함. 안그러면 sink의 버퍼에 버퍼링되어 jitterbuffer는 empty로 유지될 수 있음.

## Sending Video on Client
```
gst-launch-1.0 ksvideosrc device-index=0 !"video/x-raw,width=640,framerate=30/1"! videoconvert!x264enc tune=zerolatency ! rtph264pay !  queue ! udpsink host=192.168.2.2 port=5292 udpsrc port=5322 ! "application/x-rtp, payload=96" ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! queue ! fpsdisplaysink
``` 

## Receiving Video on Client

## Receiving and Compositing and Sending Video on Server
```
gst-launch-1.0 compositor name=mix sink_0::xpos=0 sink_0::ypos=0 sink_0::width=640 sink_1::xpos=0 sink_1::ypos=480 sink_1::width=640 sink_2::xpos=640 sink_2::ypos=0 sink_2::width=640 sink_3::xpos=640 sink_3::ypos=480 sink_3::width=640 ! videoconvert!x264enc tune=zerolatency ! rtph264pay !  tee name=t udpsrc port=5323 ! "application/x-rtp, payload=96" ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! queue ! mix. udpsrc port=5322 ! "application/x-rtp, payload=96" ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! queue ! mix. udpsrc port=5321 ! "application/x-rtp, payload=96" ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! queue ! mix. udpsrc port=5320 ! "application/x-rtp, payload=96" ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! queue ! mix. t. ! queue !   udpsink host=192.168.2.1 port=5291 t. ! queue !   udpsink host=192.168.2.2 port=5292 t. ! queue !   udpsink host=192.168.2.3 port=5293 t. ! queue !   udpsink host=192.168.2.4 port=5294
```

## Receiving and Mixing and Sending Audio on Server

# Key gstreamer elements
## h264enc
- [X] 사용법 확인

### references
* https://gstreamer.freedesktop.org/documentation/x264/index.html
* https://www.manpagez.com/html/gst-plugins-ugly-plugins-1.0/gst-plugins-ugly-plugins-1.0-1.14.0/gst-plugins-ugly-plugins-x264enc.php
* https://trac.ffmpeg.org/wiki/Encode/H.264
* https://superuser.com/questions/564402/explanation-of-x264-tune
* https://myserena.tistory.com/89
* https://doc-kurento.readthedocs.io/en/latest/knowledge/h264.html

### parameters
`x264enc tune=zerolatency key-int-max=30`
* tune=zerolatency : zerolatency is good for fast encoding and low-latency streaming
https://trac.ffmpeg.org/wiki/Encode/H.264#Tune
* key-int-max=30 : Maximal distance between two key-frames (0 for automatic). It will depends on video fps. We'd like to insert key frames every 1 sec in case that packet drop happens.
https://www.manpagez.com/html/gst-plugins-ugly-plugins-1.0/gst-plugins-ugly-plugins-1.0-1.14.0/gst-plugins-ugly-plugins-x264enc.php#GstX264Enc--key-int-max
* bitrate= : under the testing. Bitrate in kbit/sec and default is 2048.
https://www.manpagez.com/html/gst-plugins-ugly-plugins-1.0/gst-plugins-ugly-plugins-1.0-1.14.0/gst-plugins-ugly-plugins-x264enc.php#GstX264Enc--bitrate

## RTP pay/depayloader

## compositor

## gstrtpjitterbuffer

## netsim
https://gstreamer.freedesktop.org/documentation/netsim/index.html?gi-language=c

# (lat) Optimizing and measuring latency

아래의 명령어로 청각적으로 유의미한 latency 단축 확인.  
`gst-launch-1.0 wasapi2src low-latency=true ! wasapi2sink low-latency=true` 
