# Auth Service

A dedicated authentication microservice built with Spring Boot 4 and Spring Security 7. Handles user registration, login, and JWT issuance using RS256 asymmetric signing.

## What it does

- Registers and stores users in its own MySQL database
- Issues RS256-signed JWTs using a private RSA key
- Exposes a JWKS endpoint so other services can verify tokens without sharing secrets
- Acts as the identity provider in the banking microservice architecture

## Tech Stack

- Java 25, Spring Boot 4.0.7
- Spring Security 7
- Spring Data JPA + Flyway + MySQL 8
- Nimbus JOSE+JWT for RS256 signing

## Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/register | None | Register a new user |
| POST | /api/auth/login | None | Login and get JWT |
| GET | /.well-known/jwks.json | None | Public key for token verification |
| GET | /actuator/health | None | Health check |

## Architecture

This service is one half of a two-service banking system:

```
Client → POST /api/auth/register → auth-service → auth-db (MySQL)
Client ← RS256 JWT (signed with private key)

Client → GET /api/v1/accounts (with JWT) → banking-service
banking-service → GET /.well-known/jwks.json → auth-service
banking-service ← public key → validates JWT signature
```

The banking-service never sees the private key. Trust is established entirely through the JWT signature and the published public key.

## Running locally

This service is designed to run as part of the full system via docker-compose at the workspace root:

```bash
docker compose up --build
```

Auth-service will be available at `http://localhost:8081`.

## Key design decisions

- **RS256 over HS256** — asymmetric signing means banking-service can verify tokens without knowing the secret
- **JWKS endpoint** follows RFC 8615 and matches the pattern used by Auth0, Keycloak, and AWS Cognito
- **JWT subject is the user's numeric ID**, not their username — IDs are stable, usernames can change
- **Flyway manages the schema** — no ddl-auto, migrations are versioned and immutable

## Related

- [Banking Service](https://github.com/ayesham35/banking-and-transfer-REST-API/tree/docker-microservices) — the banking API that consumes tokens from this service
