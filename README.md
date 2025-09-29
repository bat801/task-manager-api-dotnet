# Task Manager API

Simple REST API built with ASP.NET Core (C#) and PostgreSQL — demonstration pet project for junior backend roles.

## What it is
A minimal task management API that supports CRUD operations for tasks. Purpose: show working knowledge of
ASP.NET Core Web API, EF Core migrations, Docker Compose, and PostgreSQL.

## Tech stack
- C# / .NET 9, ASP.NET Core Web API
- Entity Framework Core (Npgsql)
- PostgreSQL (Docker)
- Docker Compose
- Swagger / OpenAPI
- Git / GitHub

## Quickstart (local)
1. Clone:
```bash
git clone https://github.com/yourusername/task-manager-api-dotnet.git
cd task-manager-api-dotnet/TaskManagerApi/
```

2. Start PostgreSQL (Docker):
```bash
docker compose up -d
```

3. Apply EF Core migrations:
```bash
dotnet tool install --global dotnet-ef # only once
dotnet ef database update
```

4. Run the app:
```bash
dotnet run
```

5. Open Swagger UI in browser:
```bash
http://localhost:{PORT}/swagger
```
(or use the URL from dotnet run output)

## API Endpoints

GET /api/tasks — list tasks

GET /api/tasks/{id} — get task by id

POST /api/tasks — create task (JSON: { "title": "...", "description": "..." })

PUT /api/tasks/{id} — update task

DELETE /api/tasks/{id} — delete task

## How it works (brief)

Controllers receive HTTP requests.

EF Core (AppDbContext) maps models to database tables.

Migrations create and update DB schema.

PostgreSQL stores tasks; Docker makes DB reproducible.

![Swagger UI Screenshot](screenshot.png)

![Swagger UI Screenshot2](screenshot2.png)

## Notes for reviewers

Default DB connection: appsettings.json (Host=localhost; Database=taskdb; Username=postgres; Password=postgres) — for local dev only.

For production, move secrets into environment variables or secret manager.

## Next steps / improvements

Add unit/integration tests (xUnit)

Add CI (GitHub Actions) for build/test

Add Dockerfile and multi-container compose to run API + DB together

Add authentication (JWT) for protected endpoints

## License

MIT
