- Reference :
  - LG Arch 2023 Project Description.pdf
  - LG May 2023 Lecture Architecture Project Intro V1.0.pdf
  - LG Architecture Project Introduction.mp4

## Function Requirements
|No|Function Requirement|Descriptions|Link|
|--|--|--|--|
|1|User registration and contact identifier assignment. | Register each user’s e-mail address and password. The system shall ensure that the user’s password is secure.||
|2|Change user information|||
|3|Recover password|||
|4|The ability to request a conference call identifier (like a contact identifier) for a particular date, time and duration from the server that is then distributed to participants via user application in an upcoming conference meeting list or via e-mail. |||
|5|The ability to create a contacts list. |To add a contact to the list the user can search users by last name, first name, address, e-mail, or contact identifier. When a contact is associated with a contact identifier the VoIP application shall display the contact’s name instead of the contact identifier.||
|6|Receive call with application minimized|||
|7|The ability to initiate a call using a contact identifier or the contacts list.  |During the call initiation, the user shall be presented with call status and outcome (answered, busy or rejected). During call initiation the user shall have the ability to end the call at any time.||
|8|Provide the ability to accept or reject calls while not in a call. | Application shall show the caller’s contact identifier or contact name during an incoming call.|| 
|13|Adding and modifying user contacts|||
|14|Initiate call using contact identifier and contacts list|||
|15|The server shall provide a directory services capability that maps a device’s contact identifier to its current IP address.|Server||
|16|Ability to schedule and support video conference calls. Conference calls shall be scheduled with participants via a conference identifier. |Server||
|17|The ability for the administrator to view user accounts and disable, enable, and delete user accounts. |Server||
|18|Application shall be brought to the foreground during an incoming call. |||
|19|Notify the directory services component of the backend server of IP changes. |||
|20|Provide the ability to terminate a call at any time while in a call. If a call is terminated by one user, the other caller shall be notified.|||
|21|Provide acoustic echo cancellation (AEC). |||
|22|Provide voice activation detection (VAD). |The user application shall not send voice data during periods of silence when the user is not speaking. ||

## Quality Attributes
|No|Function Requirement|Descriptions|Link|
|--|--|--|--|
|1|performance|Provide high quality low latency with strategies for dealing with packet or data loss and jitter.||
|2|performance|Adjust bandwidth use as necessary to maintain communication quality. |||
|3|availability|Notify users of lost connections. ||
|4|availability|Provide reliable signaling for both inbound and outbound calls including dropped call detection. ||
|5|security|Provide secure communication. ||
|6|capacity|Support a video call if there is enough available bandwidth.||
|7|testability|||
|8|Modifiability|[Server Application] Provide the ability for the developer/maintainer to easily add or replace codecs and/or encryption algorithms.||
|9|Modifiability|[Window Application] Provide the ability for the developer/maintainer to easily add or replace codecs and/or encryption algorithms.||

## Design Constraint
|No|Function Requirement|Descriptions|Link|
|--|--|--|--|
|1|The system shall run on Microsoft Windows 10 or 11 platforms.|||
|2|The system shall be implemented using Visual C++.|||

## Design Decision
|Priority|Quality Attributes|Design Decision|Link|
|--|--|--|--|
||||https://github.com/changjurhee/AONE/discussions/2#discussion-5289330|
