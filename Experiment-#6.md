# Experiment #6 : Measure Video/Audio latency on Network topology we decide 
## Results and recommendations

- No noticeable latency both Video & Audio in our evaluation environment. 
- We can proceed to use STAR Topology that was for better video quality (Performance QA)

video | mech | star | without Network
-- | -- | -- | --
Time | 240 ms | 203 ms | 267 ms

audio | mech | star | without Network
-- | -- | -- | --
Time | 299 ms | 376 ms | 295 ms


## Status
**Concluded**

## Expected outcomes
 - Latency and comparision result both for Video and Audio under STAR and MESH topology

## Resource required
- laptop 2 (server, client)
- Use Team #1's test client <br>https://github.com/changjurhee/AONE/issues/38<br>
![image](https://github.com/changjurhee/AONE/assets/101427090/1100e0fb-e720-425f-a7be-dd447dbc01fd)
 
## Experiment description

Compare 2 different topology environment to make sure our architectural decision is OK. 

STAR | MESH
-- | --
![image](https://github.com/changjurhee/AONE/assets/101427090/594834bf-05cf-4ef7-a871-89530cf1af0c) | ![image](https://github.com/changjurhee/AONE/assets/101427090/03d8ee29-4286-4809-af2f-f4cc653607ad)


**<Method for measuring video latency>**

- Run a timer program with a granularity of 10 milliseconds.
- Perform recording using mutually facing cameras.
- Compare the time in the received video with the current time
- By comparing the time when the camera transmits the image and the time when the image is received, it is possible to measure the latency time.
![image](https://github.com/changjurhee/AONE/assets/101427090/1b3d97b8-ccfe-4154-b3a9-83d0c9a9f142)

**<Method for measuring audio latency>**

- Run a microphone capture program.
- Place a microphone and audio output on different PCs side by side.
- Insert sound into the microphone.
- Compare the timing of sound occurrence in the microphone with the timing of sound occurrence in the audio output.
- By comparing the timing of when sound enters the microphone and when it is delivered to the speaker, it is possible to measure the latency time.

![image](https://github.com/changjurhee/AONE/assets/101427090/bc456665-af7b-492e-968a-c4cbb3637d67)

## Duration
 - 2D
