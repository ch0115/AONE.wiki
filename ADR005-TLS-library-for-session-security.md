# ADR 005: TLS library for session security

## Decision 
Client server session communication should be done in secure way. 

## Rationale 
- We need proper security integration method for windows development environment. 
- Limited usage of TLS without certificates and CA access. 
- We did experiments to check implementatio feasibility <br> [Experiment #5](https://github.com/changjurhee/AONE/wiki/Experiment-%235)

## Status
Accepted

## Consequences
- Sessions between servers and clients should communicate securely using the TLS library.