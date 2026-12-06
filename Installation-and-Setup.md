# Installation and Setup

## Prerequisites

Install the following tools before setting up the project:

- Node.js and npm
- Git
- PostgreSQL, or Docker with Docker Compose
- A code editor such as Visual Studio Code

## 1. Clone the Repository

```bash
git clone https://github.com/shaima-taqatiq/Qaryati_Project.git
cd Qaryati_Project
```

## 2. Install Dependencies

```bash
npm ci
```

## 3. Configure Environment Variables

Create a local environment file from the example:

```powershell
Copy-Item .env.example .env
```

Edit `.env` locally and configure the required database connection settings and other environment-specific values.

Do not commit `.env` or publish real credentials, tokens, or secrets.

## 4. Prepare the Database

Make sure PostgreSQL is running and that the database and credentials match your local environment configuration.

Docker Compose configuration is also provided in the repository.

```bash
docker compose up -d
```

Review the repository's README and Docker Compose configuration for the available services and their expected settings.

## 5. Build the Backend

```bash
npm run build
```

## 6. Start the Development Server

```bash
npm run start:dev
```

The API uses port `3000` in the documented local configuration.

## 7. Open API Documentation

When the backend is running, open:

```text
http://localhost:3000/api/docs
```

## Important Database Note

Database migrations are not automatically executed during normal application startup by default.

Use the documented migration workflow and an appropriate database environment. Never enable test migrations against a shared or production database.

For additional commands, see the root `README.md`.
