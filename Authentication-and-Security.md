# Authentication and Security

## Overview

Security is an important part of the Qaryati backend.

The application includes authentication, role-based authorization, account status enforcement, session management, request validation, and audit logging.

## Authentication

The backend supports Bearer JWT authentication.

Passwords are protected using Argon2id password hashing.

JWT signature and expiration checks are applied during authentication.

## Authorization

Role-Based Access Control (RBAC) is used to restrict access to protected operations.

Authorization checks consider the user's role and account status.

## Session Management

The backend supports PostgreSQL-backed access sessions and session revocation.

An optional browser authentication flow is also available. It is disabled by default and includes security controls such as:

- HttpOnly cookies
- Trusted Origin validation
- CSRF protection
- Database-backed session validation

## Rate Limiting

Login requests are rate-limited to reduce automated authentication attempts.

The documented default is five requests per 60,000 milliseconds per client IP address and backend process.

The current implementation is process-local; distributed rate limiting has not been implemented.

## Audit Logging

Important system activities are recorded through the audit functionality.

Access to the audit viewer is restricted to authorized administrators.

## Security Testing

The repository includes dedicated authentication, authorization, session, request ID, rate-limiting, and audit tests.

See [Testing and Validation](Testing-and-Validation) for documented test results and their scope.

## Security Notes

- Never publish real credentials, JWTs, signing secrets, or populated environment files.
- Use HTTPS and secure environment configuration in deployments.
- Production deployment security has not been fully validated.
