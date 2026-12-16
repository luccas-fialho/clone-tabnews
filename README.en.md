# clone-tabnews

[Português](README.md) · **English**

A [TabNews](https://www.tabnews.com.br) clone built from scratch in the [curso.dev](https://curso.dev) course, writing everything by hand to understand every layer: database, migrations, authentication, tests, CI and infrastructure.

This project has a second version, built with AI agents: [clone-tabnews-ia](https://github.com/luccas-fialho/clone-tabnews-ia). Both are featured together in my [portfolio](https://luccasfialho.vercel.app/en/projects/clone-tabnews).

🔗 **Demo:** [clone-tabnews-luccas.vercel.app](https://clone-tabnews-luccas.vercel.app)

## What's inside

- **Versioned API** in Next.js (`/api/v1`): status, migrations, users and sessions
- **PostgreSQL** running in Docker Compose, with migrations run through the API itself (node-pg-migrate)
- **Users** with sign-up, editing and hashed passwords (bcrypt)
- **Session-based authentication** with cookies
- **Custom controller and error layers**, with standardized responses
- **Integration tests** with Jest for every endpoint, running against a real database. An orchestrator starts the services and clears the database before the tests
- **CI on GitHub Actions**, running linting and tests on every push
- **Commit quality:** Conventional Commits enforced by commitlint, Commitizen, Husky, secretlint to keep credentials out of the repository, ESLint and Prettier

## Stack

Next.js · Node.js · PostgreSQL · Docker · Jest · GitHub Actions

## Running locally

Requires Node.js (version in `.nvmrc`) and Docker.

```bash
npm install
npm run dev     # starts Postgres, runs the migrations and starts Next.js
npm test        # starts the services and runs the integration tests
```

## Endpoints

| Method     | Route                      | What it does                      |
| ---------- | -------------------------- | --------------------------------- |
| GET        | `/api/v1/status`           | App and database status           |
| GET, POST  | `/api/v1/migrations`       | Lists and runs pending migrations |
| POST       | `/api/v1/users`            | Creates a user                    |
| GET, PATCH | `/api/v1/users/[username]` | Fetches and edits a user          |
| POST       | `/api/v1/sessions`         | Logs in and creates a session     |
