# WatchTower Wiki

  WatchTower is a lightweight observability tool for developers. It captures browser-side errors and performance signals
  through an injectable JavaScript SDK, stores them through a Cloudflare Worker backend, and displays project-scoped
  data in a vanilla-JS dashboard.

## Current Scope

  WatchTower’s current implementation focus is:

  - Error monitoring end to end
  - Basic performance and log monitoring

## System At A Glance

```
  [Customer's Website]              [Our Infrastructure]              [External Channels]

   ┌──────────────┐    HTTP POST    ┌──────────────────┐    creates    ┌──────────────┐
   │ WatchTower   │ ─────────────►  │ Backend API      │ ────────────► │ GitHub       │
   │ SDK          │   event data    │ (Cloudflare      │   issues      │ Issues       │
   │ (script tag) │                 │  Workers + D1)   │               └──────────────┘
   └──────────────┘                 └──────┬───────────┘
                                           │                           ┌──────────────┐
                                           │ serves data    notifies   │ Email /      │
                                           ▼               ──────────► │ Slack /      │
                                    ┌──────────────────┐               │ Webhooks     │
                                    │ Dashboard        │               └──────┬───────┘
                                    │ (web app)        │                      │
                                    └────────┬─────────┘                      │
                                             ▲                                │
                                             │ logs in              receives  │
                                             │                      alerts    │
                                             │     ┌────────────────┐         │
                                             └─────┤ Developer using├─────────┘
                                                   │ WatchTower     │
                                                   └────────────────┘
```
 
## Main Components
| Component | Folder | Purpose |
|---|---|---|
| SDK | `/sdk` | Browser library installed on customer sites to capture and batch telemetry |
| Backend | `/backend` | Cloudflare Worker API for ingestion, storage, project ownership, and read endpoints |
| Dashboard | `/dashboard` | Developer-facing web app for projects, errors, performance, and settings |

Check the other pages for a more in depth look at each component!

## Current End-To-End Flow

  The integrated workflow is the error pipeline:

  1. A JavaScript error occurs on a customer site.
  2. The SDK captures and normalizes the error.
  3. The SDK batches the event and sends it to the backend.
  4. The backend validates and stores the event.
  5. The dashboard fetches errors.
  6. You view/resolve errors in the dashboard.

## For Contributors
The following are some feature implementations to be upgraded or pursued in the future
- Build signals and notifications
- Feedback widgets
- Live performance dashboard (get updates for performance in real time)
- Resource-specific performance threshold alerts 
- Environment and service filtering on dashboard
