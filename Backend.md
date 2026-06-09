# Backend

## Purpose

The WatchTower backend receives telemetry from the browser SDK, validates project API keys, stores data in Cloudflare D1, and provides API endpoints for the Dashboard.

The backend currently supports:

- Project creation and API key generation
- Error, log, and performance ingestion
- Error storage and filtering
- Error detail lookup
- Marking errors as resolved

Currently, only error events are stored. Log and performance events are validated but not yet persisted.

## Location

- Entry point: `/backend/src/index.js`
- Routes: `/backend/src/routes`
- Authentication: `/backend/src/middleware/auth.js`
- Database functions: `/backend/src/storage/d1.js`
- Database schema: `/backend/schema.sql`
- Tests: `/backend/test`

## Technology

The backend uses:

- Cloudflare Workers
- Cloudflare D1
- JavaScript
- Wrangler
- Vitest

## Local Setup

From the repository root:

```bash
cd backend
npm install
npx wrangler d1 execute watchtower-db --local --file=schema.sql
npx wrangler dev
```

Wrangler displays the local Worker URL after starting.

Run the backend tests with:

```bash
npm test
```

## Authentication

Each project has an API key beginning with `wt_`.

- Ingestion requests include `api_key` in the JSON body.
- Error-list requests include `api_key` as a query parameter.
- Authentication headers are not currently used.

Keep API keys private. Do not include real keys in public documentation, screenshots, commits, or issues.

## Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/key_generate` | Create a project and API key |
| `POST` | `/ingest/error` | Submit error events |
| `POST` | `/ingest/log` | Submit log events |
| `POST` | `/ingest/performance` | Submit performance events |
| `GET` | `/api/errors` | List project errors |
| `GET` | `/api/errors/:id` | Retrieve one error |
| `PATCH` | `/api/errors/:id` | Mark an error as resolved |

## Project Creation

`POST /api/key_generate` creates a project and returns its project ID and API key.

The request must include a project name:

```json
{
  "name": "Example Project"
}
```

## Ingestion

All ingestion endpoints expect:

- A valid project API key
- A service name
- An environment
- One or more events

The backend validates every event before storing the batch.

### Errors

Error events include information such as:

- Message
- Error type
- Severity
- Stack trace
- Source file
- Line and column numbers
- Client timestamp

The backend adds a unique ID, server timestamp, and initial `unresolved` status.

### Logs

Log events require a message, level, and timestamp.

Logs are currently validated but not stored.

### Performance

Performance events require a name, start time, end time, and duration.

Performance events are currently validated but not stored.

## Error Monitoring

`GET /api/errors` returns errors for a project.

The list can be filtered by:

- Time
- Severity
- Resolution status
- Page
- Results per page

Results are ordered from newest to oldest.

`GET /api/errors/:id` returns the details of one error.

`PATCH /api/errors/:id` changes an error's status to `resolved`.

## Database

The backend uses the `watchtower_db` Cloudflare D1 binding.

The `projects` table stores project names, IDs, API keys, and creation timestamps.

The `errors` table stores:

- Project, service, and environment information
- Error details and source location
- Original event payload
- Client and server timestamps
- Resolution status

Tables for logs and performance events have not yet been implemented.

## Testing

The backend uses Vitest with the Cloudflare Workers test pool.

Current tests cover:

- Project and API key creation
- Missing project-name validation
- Invalid JSON handling
- CORS preflight handling

When changing the database schema, keep `/backend/schema.sql` and `/backend/test/helpers/d1.js` synchronized.

## Deployment

Changes under `/backend` are deployed from the `main` branch through GitHub Actions and Wrangler.

Manual deployment can be run from the backend directory:

```bash
npx wrangler deploy
```

## Current Limitations

- Only error events are persisted.
- Error detail and resolution do not currently validate an API key.
- Browser CORS configuration does not currently allow `PATCH`.
- Project listing, renaming, and deletion endpoints are not implemented.
- Logs, performance, alerts, and feedback read APIs are not implemented.

## Troubleshooting

If an API key is rejected:

- Confirm the project was created successfully.
- Confirm the complete `wt_` key is being used.
- Put the key in the request body for ingestion.
- Put the key in the query string for the error list.

If D1 reports a missing table, apply the local schema:

```bash
npx wrangler d1 execute watchtower-db --local --file=schema.sql
```

If an event returns success but does not appear, confirm that it is an error event. Logs and performance events are not stored yet.
