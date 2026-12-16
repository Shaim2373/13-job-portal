# TalentBridge — Job Portal

A job portal portfolio application with a browser interface and Node.js REST API.

## Features
- Browse and search sample job listings
- Save jobs and track application status in the browser
- REST API for job record CRUD and search
- SQLite persistence for API records
- Register/login interface with bearer-token storage
- Optional API authentication enforcement

## Run locally
Requirements: Node.js 20+ and npm.

```bash
npm install
npm test
npm start
```

Open http://localhost:3000.

## API
- `GET /api/health`
- `GET /api/jobs?q=keyword`
- `GET /api/jobs/:id`
- `POST /api/jobs` — `{"title":"Web Developer","location":"Remote","company":"Example Co","salary":"Negotiable"}`
- `PATCH /api/jobs/:id`
- `DELETE /api/jobs/:id`
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`

## Authentication and storage
Authentication is optional by default. To require a valid bearer token for job API routes, set `AUTH_REQUIRED=true` and provide a random `SESSION_SECRET` of at least 32 characters.

Bash:
```bash
AUTH_REQUIRED=true SESSION_SECRET="replace-with-a-random-secret-at-least-32-chars" npm start
```

PowerShell:
```powershell
$env:AUTH_REQUIRED="true"
$env:SESSION_SECRET="replace-with-a-random-secret-at-least-32-chars"
npm start
```

Job records use SQLite in `data/app.sqlite`; account hashes are stored in `data/users.json`.

## Scope
Authenticated accounts currently share the same application workspace; per-user tenant/record ownership isolation is not implemented. This is a portfolio job portal MVP, not a production recruitment marketplace. Add employer/candidate roles, applications workflow, moderation, HTTPS, backups and monitoring before public deployment.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
