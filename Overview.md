# Authentication microservice

## Scope

Authorizing every API call made by the user

## Responsibilities

- Register a new user (email, password). 
  Data consistency check (i.e. email already taken)

- Authenticate a user by login credentials and provide an authorization token (JWT)

- Verify the JWT integrity

## Optional responsibilities

- Maintain info on logged-in sessions (i.e. user-agent, ip address, etc.)
- Revoke tokens to disable specific sessions (redis blacklist)
