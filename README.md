# TalentBridge — Job Portal

Job portal candidate workspace with a browser-local demo UI and a separately testable Node.js REST API.

## Browser UI
- Browse sample job listings
- Search by role/location
- Save jobs and track application status locally

The browser UI currently stores demo state in localStorage; it is **not yet wired to the REST API**.

## REST API
- `GET /api/health`
- `GET /api/jobs?q=keyword`
- `GET /api/jobs/:id`
- `POST /api/jobs` — `{"title":"Web Developer","location":"Remote","company":"Example Co","salary":"Negotiable"}`
- `PATCH /api/jobs/:id`
- `DELETE /api/jobs/:id`
- Optional bearer-token authentication via `/api/auth/register`, `/api/auth/login`, and `/api/auth/me`
- SQLite persistence and request validation

## Run and test
Requirements: Node.js 20+ and npm.

```bash
npm install
npm test
npm start
```

Open http://localhost:3000.

To require authentication, set a random `SESSION_SECRET` of at least 32 characters and enable `AUTH_REQUIRED=true`.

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

Credentials are stored in `data/users.json`; job records use SQLite in `data/app.sqlite`.

## Limitations
The UI and API are separate; authentication is optional unless enabled. This is a portfolio MVP, not a production job marketplace.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite

## License
MIT
