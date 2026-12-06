# Testing and Validation

## Overview

Qaryati includes automated tests and dedicated validation workflows for backend functionality, API behavior, security, frontend integration, and selected Docker scenarios.

Test results below are documented project results, not a guarantee of production readiness.

## Backend Automated Tests

The project README records the following results as of November 28, 2026:

- 2,584 passing Jest tests
- 92 passing test suites
- 90.02% line coverage

Coverage and test results apply to the documented test scope.

## Postman Regression Testing

The repository includes Postman collections executed through Newman.

The documented isolated regression run reported:

- 132 successful requests
- 855 successful Newman assertions
- 228 additional Audit assertions
- 22 correlated Audit records

The isolated runner uses a disposable PostgreSQL database and performs cleanup after execution.

## Frontend Integration

The documented frontend integration run reported:

- 18 successful workflows
- 1 successful restart workflow
- 68 successful Chrome security checks

These results cover selected workflows, not the entire frontend or every backend feature.

## Docker Integration

The README records 146 successful Docker integration checks, including core and extended scenarios.

The documented migration checks also covered 8 migrations.

## Useful Commands

Build the backend:

```bash
npm run build
```

Run Jest tests:

```bash
npm test -- --runInBand
```

Run tests with coverage:

```bash
npm run test:cov -- --runInBand
```

Validate OpenAPI contracts:

```bash
npm run validate:openapi
```

Run local runtime safety tests:

```bash
npm run test:local-safety
```

Run the isolated Postman regression workflow only when its documented prerequisites are satisfied:

```bash
npm run test:postman -- --allow-test-writes
```

## Important Limitations

- Some geography and verification scenarios have partial coverage.
- The external geocoding provider has not been fully validated.
- Distributed rate limiting is not implemented.
- Production deployment has not been validated.
- The frontend does not cover every backend module.
- Further CI and security review work remains.

## Safe Testing

Do not run database-changing tests against a shared or production database.

The legacy `test:e2e` command is not approved as a routine workflow until its database isolation and authentication expectations are established.

Always follow the root README instructions for test safety.
