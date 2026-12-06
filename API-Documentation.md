# API Documentation

## Overview

Qaryati exposes backend functionality through HTTP APIs implemented with NestJS.

The API supports the platform's village information domains, user management, authentication, verification, and audit functionality.

## Swagger UI

When the backend is running locally, interactive API documentation is available at:

```text
http://localhost:3000/api/docs
```

## OpenAPI Specification

The generated OpenAPI document can be accessed locally at:

```text
http://localhost:3000/api/docs/openapi.json
```

The repository also contains checked-in OpenAPI contract files under the `docs/` directory.

The team API reference is available in:

```text
docs/api-reference.md
```

## Main API Areas

- Village management
- Geography and population
- History and cultural information
- Economic activities
- Facilities and landmarks
- Sources
- Authentication
- User management
- Verification
- Audit records

## Authentication

Protected endpoints use the documented authentication mechanism, including Bearer JWT authentication where applicable.

Access permissions depend on the user's role and account status.

## API Testing

The repository includes Postman collections for API testing and regression workflows.

Use the documented isolated test runners and disposable test environments for operations that modify data.

## Contract Validation

The project includes an OpenAPI validation command:

```bash
npm run validate:openapi
```

Refer to the root README for further API details and testing requirements.
