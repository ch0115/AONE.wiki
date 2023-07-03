# Second decompositions for ClientUI, Server UI, SessionClient, SessionServer, Database

![image](https://github.com/changjurhee/AONE/assets/101427090/3b0d26cb-cf54-4e5b-9fad-a30aba7220bf)

## Element catalog
Element | Description
-- | -- | 
AccountManager | Account
CallsManager |  Manager client call status and communicate with MediaClient for UDP Trigger / participant management / state notification
TelephonyManager | Manager server call status and communicate with MediaServer for UDP Trigger / participant management / state notification
DataManager | Create and Manage database for Account and Conference
openSSL | External library for message transfer security
JSON | External library for TCP data transfer

## Behaviors
N/A

## Related ADR
- [ADR 005: TLS library for session security](https://github.com/changjurhee/AONE/wiki/ADR005-TLS-library-for-session-security)
- [ADR 006: Use JSON for TCP message and database](https://github.com/changjurhee/AONE/wiki/ADR-006:-Use-JSON-for-TCP-message--&-Database)