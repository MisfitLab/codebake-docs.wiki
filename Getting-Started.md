# Getting Started with CodeBake

This guide will help you get CodeBake up and running quickly using Docker.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) (version 20.10 or later)
- [Docker Compose](https://docs.docker.com/compose/install/) (version 2.0 or later)

No Elixir or Mix installation required! Everything runs in containers.

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/MisfitLab/codebake.git
cd codebake
```

### 2. Start the Application

```bash
docker-compose up app
```

This will:
- Start PostgreSQL database (port 15434)
- Start MinIO S3 storage (API port 14900, Console port 14901)
- Start the Phoenix application (port 4000)
- Automatically set up the database and seed initial data

### 3. Access the Application

Open your browser to [http://localhost:4000](http://localhost:4000)

### 4. Demo Login

To explore the sample project, use these credentials:

- **Email:** `admin@mediastable.com`
- **Password:** Use the "Sign in with magic link" option (no password required)

You'll have access to:
- **Account:** Mediastable
- **Sample Project:** "Reanimation Research Project"
- **Demo Tasks:** Various tasks showing different statuses and project workflow

## What's Running

The Docker setup includes:

- **PostgreSQL Database** (port 15434) - Persistent data storage
- **MinIO S3** (API port 14900, Console port 14901) - File attachment storage emulator
- **Phoenix Application** (port 4000) - The main CodeBake web application

## Development Commands

### View Application Logs
```bash
docker-compose logs -f app
```

### Reset the Database
```bash
docker-compose --profile tools up db-reset
```

### Run Tests
```bash
docker-compose --profile tools up test
```

### Generate ERD Diagram
```bash
docker-compose --profile tools up erd
```

### Seed the Database with Sample Data
```bash
docker-compose --profile tools up seeder
```

## Stopping the Application

### Stop All Services
```bash
docker-compose down
```

### Stop and Remove All Data (Complete Reset)
```bash
docker-compose down -v
```

## Troubleshooting

### Port Conflicts

If you encounter port conflicts:
- PostgreSQL uses port 15434 (not the default 5432)
- MinIO uses ports 14900 (API) and 14901 (Console)
- Phoenix uses port 4000

### App Fails to Start

1. Ensure Docker is running
2. Check that ports 4000, 15434, 14900, and 14901 are available
3. Try a complete reset: `docker-compose down -v && docker-compose up app`

### View Detailed Logs
```bash
docker-compose logs app postgres minio
```

### Access MinIO Console

Open http://localhost:14901 in your browser and login with:
- Username: `minioadmin`
- Password: `minioadmin`

## Next Steps

- Learn about [Core Concepts](Core-Concepts)
- Explore [MCP Tools](MCP-Tools) for AI agent integration
- Start creating your first project!

---

[← Back to Home](Home)
