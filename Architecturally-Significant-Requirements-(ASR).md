- Reference :
  - LG Arch 2023 Project Description.pdf
  - LG May 2023 Lecture Architecture Project Intro V1.0.pdf
  - LG Architecture Project Introduction.mp4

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
|No|Function Requirement|Descriptions|Link|
|--|--|--|--|
|1|performance|Provide high quality low latency with strategies for dealing with packet or data loss and jitter.||
|2|performance|Adjust bandwidth use as necessary to maintain communication quality. |||
|3|performance|Provide reliable signaling for both inbound and outbound calls including dropped call detection. ||
|4|security|Provide secure communication. ||
|5|security|The system shall ensure that the user’s password is secure.||
|6|capacity|Support a video call if there is enough available bandwidth.||
|7|Modifiability|[Server Application] Provide the ability for the developer/maintainer to easily add or replace codecs and/or encryption algorithms.||
|8|Modifiability|[Window Application] Provide the ability for the developer/maintainer to easily add or replace codecs and/or encryption algorithms.||

## Design Constraint
|No|Function Requirement|Descriptions|Link|
|--|--|--|--|
|1|The system shall run on Microsoft Windows 10 or 11 platforms.|||
|2|The system shall be implemented using Visual C++.|||

## Design Decision
|Priority|Quality Attributes|Design Decision|Link|
|--|--|--|--|
||||https://github.com/changjurhee/AONE/discussions/2#discussion-5289330|
