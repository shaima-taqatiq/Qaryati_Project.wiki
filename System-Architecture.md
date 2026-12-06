# System Architecture

## Overview

Qaryati follows a modular backend architecture built with NestJS and TypeScript. PostgreSQL is used for persistent data storage, with TypeORM handling database access and migrations.

The frontend is implemented using React and TypeScript.

## Main Components

### Backend

The backend is organized into NestJS modules. Each module groups related functionality and helps keep the application maintainable.

Main functional modules include:

- Villages
- Geography
- Population
- History
- Cultural Elements
- Economic Activities
- Facilities
- Landmarks
- Sources
- Authentication
- Users
- Verification
- Audit
- Geocoding

### Database Layer

PostgreSQL stores application data. TypeORM provides entity mapping and database operations.

Database migrations are available for managing schema changes.

### Frontend

The React frontend provides selected user-facing workflows, including authentication, user administration, verification, and audit-related functionality.

The frontend is not yet a complete interface for every backend module.

### API Layer

The backend exposes HTTP API endpoints and provides OpenAPI documentation.

Swagger UI is available at `/api/docs` when the backend is running locally.

## High-Level Architecture

```text
React Frontend
      |
      | HTTP Requests
      v
NestJS Backend
      |
      +-- Controllers
      |
      +-- Services
      |
      +-- Modules
      |
      v
TypeORM
      |
      v
PostgreSQL Database
```

## Supporting Components

- Docker Compose for containerized development and integration.
- Jest for automated backend testing.
- Newman for Postman collection execution.
- OpenAPI specifications for API contracts.
- Security and validation scripts for selected workflows.
