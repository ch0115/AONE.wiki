- Reference :
  - LG Arch 2023 Project Description.pdf
  - LG May 2023 Lecture Architecture Project Intro V1.0.pdf
  - LG Architecture Project Introduction.mp4

## Use Case Diagram

![image](https://github.com/changjurhee/AONE/assets/101427090/6cd2b985-68e3-439c-9c76-f64c6a90599e)


## Function Requirements

Type | Category | Description
-- | -- | --
FR | User account / Register, update, change | System shall provide to register/ store user account with Email and password
FR | User account / Register, update, change | System shall provide to update / change user account for Email and password
FR | User account / Register, update, change | System shall provide to add / update user information such as Name, First Name, Address
FR | User account / Register, update, change | System shall provide the ability for the administrator to view user accounts and disable, enable, and delete user accounts.
FR | User account / Contact identification | System shall assign the user a unique contact identification name (contact identifier) for each user account using e-mail address or some other name chosen by the user if it does not conflict with other user’s contact identifiers already in the system.
FR | User account / IP Directory service | System shall provide a directory services capability that maps a device’s contact identifier to its current IP address.
FR | User account / IP Directory service | System shall notify the directory services component of the backend server of IP changes.
FR | User account / Contact lists | System shall provide to create contact list by searching users by name, first name, address, email or contact identifier
FR | User account / Contact lists | System shall provide to show contact list that user created
FR | General application | Application shall be brought to the foreground during an incoming call.
FR | Connections | System shall allow user to input server IP address for interactions.
FR | Video | System shall capture video from Laptop's camera for direct call & video conference
FR | Video | System shall show direct call / video conference participants streaming video clip transferred via WiFi Network
FR | Audio | System shall capture audio from Laptop's microphone for direct call & video conference
FR | Audio | System shall play direct call / video conference audio transferred via WiFi Network
FR | Audio | System shall provide acoustic echo cancellation (AEC) while captureing audio
FR | Audio | System shall provide voice activation detection (VAD) while capturing audio and the user application shall not send voice data during periods of silence when the user is not speaking.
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

Type | Type | Description | QA Scenario
-- | -- | -- | --
QA | Security | System shall handle the user’s password in secure way | When the server's user contact list is leaked through an invalid path from outside the system, the origin of the user's password must not be deduced.
QA | Security | System shall transfer data for sessions, video data, audio streaming data between server & client in secure way. | When video and audio data between clients or session data between server and client are leaked through an invalid path from outside the system, the original contents must not be estimated.
QA | Performance | Provide reliable signaling for both inbound and outbound calls including dropped call detection. | When a user makes or terminates a direct call using the system in the runtime environment, the frequency of accurately responding to the call / end call attempt must be 99.9% or higher.
QA | Performance | Provide high quality low latency with strategies for dealing with packet or data loss and jitter. | When a user makes a video call using the system in a runtime environment, real-time video latency should be less than 1 second.
QA | Availability | Support a video call if there is enough available bandwidth. | When a user makes a direct call or conference call using the system in a runtime environment, an error must be notified to the user within 500 ms in a state where not enough bandwidth.
QA | Performance | Adjust bandwidth use as necessary to maintain communication quality. | When a user makes a direct call or conference call using the system in a network transmission speed environment of 100 kbps or less, real-time video latency of less than 1 second must be guaranteed even when sufficient bandwidth is not secured.
QA | Modifiability | Provide the ability for the developer/maintainer to easily add or replace codecs | It should be possible within 5 hours for the system developer to change the codec for video transmission after the initial development.
QA | Modifiability | Provide the ability for the developer/maintainer to easily add or replace encryption algorithms. | It should be possible within 5 hours for the system developer to change the encription algorithm for video transmission after the initial development.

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

## Design Decision
|Priority|Quality Attributes|Design Decision|Link|
|--|--|--|--|
| 1 |  performance | apply MESH architecture | |

|Priority| Functional Requirement |Design Decision|Link|
|--|--|--|--|
| 1 |  TBD | TBD | |

|Priority| Constraints |Design Decision|Link|
|--|--|--|--|
| 1 |  TBD | TBD | |