# TalentBridge — Job Listing Management MVP

A job listing management portfolio MVP with a browser interface and Node.js REST API.

## Implemented
- Create, edit, delete and search job records
- Title, location, company and salary fields
- SQLite persistence for API records
- Register/login interface with bearer-token storage
- Optional API authentication enforcement
- Responsive interface and safe text rendering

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

## Authentication and data
Authentication is optional by default. Set `AUTH_REQUIRED=true` and a random `SESSION_SECRET` of at least 32 characters to protect job API routes. Job records use `data/app.sqlite`; password hashes use `data/users.json`.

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

## Not included yet
All authenticated users currently share the same dataset; per-user record ownership/isolation is not implemented. Candidate/employer role separation, job applications, saved-job accounts, CV uploads, interview scheduling and application tracking. This is a job listing CRUD MVP, not a complete recruitment marketplace.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
