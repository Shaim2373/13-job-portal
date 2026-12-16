# 13-job-portal

## REST API

Base URL: `http://localhost:3000`

- `GET /api/health` — service health
- `GET /api/jobs?q=term` — list/search records
- `GET /api/jobs/:id` — retrieve a record
- `POST /api/jobs` — create; required fields: `title`, `location`, `company`, `salary`
- `PATCH /api/jobs/:id` — partial update
- `DELETE /api/jobs/:id` — delete

## Run and test

Requires Node.js 20 or newer.

```bash
npm install
npm start
npm test
```

Data is persisted in a local JSON file under `data/` for development. This is not yet a production deployment: authentication, role-based authorization, rate limiting, backups and a production database must be added before exposing it publicly. Use fictional sample data only.
