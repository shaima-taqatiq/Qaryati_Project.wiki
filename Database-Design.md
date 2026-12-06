# Database Design

## Overview

Qaryati uses PostgreSQL as its relational database management system.

TypeORM is used to map application entities to database structures and to manage database operations.

## Data Organization

The database supports the platform's main information domains, including:

- Village information and village names
- Geographical information
- Population information
- Historical records
- Cultural elements
- Economic activities
- Facilities and landmarks
- Information sources
- User accounts and access sessions
- Verification records
- Audit records

## Database Migrations

Database schema changes are managed through TypeORM migrations.

Migrations are not automatically executed during normal application startup by default.

The environment variable `DB_RUN_MIGRATIONS=true` is used by approved isolated workflows when migrations need to run explicitly.

## Data Integrity

The backend applies validation and application-level rules to incoming data.

Database constraints and entity relationships support consistent data management.

## Important Notes

- Database credentials must be configured through local environment variables.
- Do not commit real database passwords or populated environment files.
- Database-changing tests must use approved disposable test databases.
- Do not run isolated test workflows against a shared or production database.
