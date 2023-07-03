# ADR 005: TLS library for session security

## Decision 
Client server session communication should be done in secure way. 

https://github.com/changjurhee/AONE/wiki/Experiment-%235

## Rationale 
- We need proper security integration method for windows development environment. 
- Limited usage of TLS without certificates and CA access. 
- We did experiments to check implementatio feasibility <br> [Experiment #5](https://github.com/changjurhee/AONE/wiki/Experiment-%235)

## Status
Accepted

## Consequences
- We should integrate TLS library for session communication