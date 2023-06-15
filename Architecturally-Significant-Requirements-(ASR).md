- Reference :
  - LG Arch 2023 Project Description.pdf
  - LG May 2023 Lecture Architecture Project Intro V1.0.pdf
  - LG Architecture Project Introduction.mp4

## Function Requirements

Type | Category | Description
-- | -- | --
FR | User management | System shall provide to register/ store user account with Email and password
FR | User management | System shall provide to update / change user account for Email and password
FR | User management | System shall provide to add / update user information such as Name, First Name, Address
FR | User management | System shall provide the ability for the administrator to view user accounts and disable, enable, and delete user accounts.
FR | User management | System shall assign the user a unique contact identification name (contact identifier) for each user account using e-mail address or some other name chosen by the user if it does not conflict with other user’s contact identifiers already in the system.
FR | User management | System shall provide a directory services capability that maps a device’s contact identifier to its current IP address.
FR | User management | System shall notify the directory services component of the backend server of IP changes.
FR | User management | System shall provide to create contact list by searching users by name, first name, address, email or contact identifier
FR | User management | System shall provide to show contact list that user created
FR | User Interface | Application shall be brought to the foreground during an incoming call.
FR | User Interface | System shall allow user to input server IP address for interactions.
FR | Device driver (Video) | System shall capture video from Laptop's camera for direct call & video conference
FR | Device driver (Video) | System shall show direct call / video conference participants streaming video clip transferred via WiFi Network
FR | Device driver (Audio) | System shall capture audio from Laptop's microphone for direct call & video conference
FR | Device driver (Audio) | System shall play direct call / video conference audio transferred via WiFi Network
FR | Device driver (Audio) | System shall provide acoustic echo cancellation (AEC) while captureing audio
FR | Device driver (Audio) | System shall provide voice activation detection (VAD) while capturing audio and the user application shall not send voice data during periods of silence when the user is not speaking.
FR | Direct call | System shall provide user to request Direct call with one participant contact identifier
FR | Direct call | System shall provide user to request Direct call using using contacts list
FR | Direct call | System shall show user of Direct call status and outcome (answered, busy or rejected) during the call initiation
FR | Direct call | System shall notify user of Direct call status (Termination, Lost connection, conference status) during the active call status
FR | Direct call | System shall show Direct call participant with their contact data with Name instead of contact identifier
FR | Direct call | System shall notify users of lost Direct call connection
FR | Direct call | System shall provide user to end the Direct call at any time.
FR | Conference call | System shall provide to request/schedule Conference call with participant contact identifiers for particular date, time, and duration.
FR | Conference call | System shall manage conference call IDs and distribute to participant via user application in an upcoming conference meeting list or via email
FR | Conference call | System shall show Conference call participants info with their contact data with Name instead of contact identifier
FR | Conference call | System shall notify user of Conference call status (Connection, Termination, Lost connection, conference status) with UX (Graphic / Text Notification) to user
FR | Conference call | System shall provide user to end the Conference call at any time.
FR | Conference call | System shall provides a graphical highlight to identify which participant is currently speaking.

## Quality Attributes

Type | Description | QA Scenario (Stimulus / Source of stiulus / Artifact / Environment / Response / Response measure) | Tatics
 -- | -- | -- | --
Security | System shall handle the user’s password in secure way | Even if the server data is leaked to the outside by an insider, it must be encrypted and stored so that the password is not exposed. <br>- **Stimulus:** Data is leaked to the outside<br>- **Source:** Insider<br>- **Artifact:** User's password<br>- **Environment:**  All<br>- **Response:** Store user's password encrypted<br>- **Response measure:** Unknown raw user's password | encrypt data
Security | System shall transfer data for sessions, video data, audio streaming data between server & client in secure way. | Even if communication data between server and client is leaked by an outsider, communication must be encrypted so that security information is not exposed.<br>- Data is leaked to the outside <br>- Outsider<br>- Security information<br>- All<br>- Communication data encryption<br>- Unknown raw security information | encrypt data
Availability | Provide reliable signaling for both inbound and outbound calls including dropped call detection. | When a user makes or terminates a direct call using the system in the runtime environment, the frequency of accurately responding to the call / end call attempt must be 99.9% or higher.<br>- Make or Terminate call<br>- User<br>- Call service<br>- Runtime<br>- Respond normally<br>- More than 99% normal response rate | Monitor
Performance | Provide high quality low latency with strategies for dealing with packet or data loss and jitter. | Jitter is introduced by the gateway, so the call should operate without a delay of more than one second.<br>- Jitter occurs<br>- Gateway<br>- Call service<br>- Runtime<br>- It works with no more than a certain latency<br>- end-to-end Latency is less than 1 (?) second, frame rate is dropped less than 10 (?) %. resolution content bitrate | Manage work requests
Performance | Adjust bandwidth use as necessary to maintain communication quality. (Latency) | Even if the network status of the gateway deteriorates, video communication is turned off so that voice communication operates without delay of more than 1 second.<br>- Deteriorating network conditions<br>- Gateway<br>- Call service<br>- Runtime<br>- Turn off video communication so that voice communication is maintained<br>- Latency is less than 1 second | Manage work requests
Modifiability | Provide the ability for the developer/maintainer to easily add or replace codecs | Changing the codec for video transmission by customer request should be possible within 5 hours.<br>- Video codec change request<br>- Customer<br>- Video codec related software components<br>- During video codec change<br>- System supports the changed video codec<br>- It takes less than 5 hours to change the video codec | restrict dependencies, Plug-in (Microkernel) Pattern
Modifiability | Provide the ability for the developer/maintainer to easily add or replace encryption algorithms. | Upon customer request, encryption algorithm change for data communication must be possible within 5 hours.<br>- Encryption algorithm change request<br>- Customer<br>- Encryption algorithm related software components<br>- During encryption algorithm change<br>- System supports the changed encryption algorithm<br>- It takes less than 5 hours to change the encryption algorithm | restrict dependencies, Plug-in (Microkernel) Pattern

## Design Constraint

Type | Description
-- | --
Constraint | NOT allowed to use any Session Initiation Protocols (SIP) or any VoIP libraries in source code or library form
Constraint | Operating system should be Microsoft Windows 10 or 11.
Constraint | Developer tool should be Microsoft Visual Studio Community 2022 (64-bit) Version 17.5.5 or later
Constraint | Utilize LG’s Wi-Fi network for normal application development, testing and demonstrations.  If desired, LG may provide teams with individual Wi-Fi routers.
Constraint | Use their own laptops for software development and to execute the user application and server software.
Constraint | Video is captured using Laptop's camera
Constraint | Audio is captured using Laptop's microphone
Constraint | The system must be completed and verified before the end of the training course.

## Architecturally Significant Requirements (ASR)
| Requirements | Description |
|--|--|
| ?? | ?? | 

## Design Decision
| Quality Requirements | Design Decision | Impact | Priority|
|--|--|--|--|
| Availability | Use MESH architecture to provide high quality for Peer-to-peer calls. and We would like to use Star topology architecture for conference calls. however, To implement within the end of the training course, We may consider Mesh architecture for both case. | | |
| Modifiability  | Employ Plug-in (Microkernel) Pattern to modify Video codec & Encryption algorithm |||
| Security | Use GStreamer framework module (plugin) for Secure Real-time Video Transport (SRTP, RTCP) - ** If possible ** | | |
