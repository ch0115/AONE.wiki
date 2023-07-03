# ADR 006: Use JSON for TCP data transacion & Database usage

## Decision 
TCP data transfer module (SessionManager) and Database (DatabaseManager) module will use JSON format.

## Rationale 
- We need easy-to-use and effective way to manage TCP data transaction. <br> It's hard to send various types of TCP data for session management
- We need easy-to-use and effective way to manage database data 
-- No much structured database required like MySQL
-- Data management logic can be same as TCP message if we use JSON for database

## Status
Accepted

## Consequences
- We will integrate JSON Library for data management. 
### Database example
![image](https://github.com/changjurhee/AONE/assets/101427090/cf089b02-f737-4733-afae-3178a8071ca8)

### TCP message example
![image](https://github.com/changjurhee/AONE/assets/101427090/d004e4f3-ff33-4988-9e86-b364c72667cb)
