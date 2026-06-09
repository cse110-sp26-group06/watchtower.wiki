# Dashboard

## Purpose

  The dashboard is where you create projects, get your API key, and monitor errors, logs, performance
  data, and alert settings for a selected project.

  ## Getting Started

  1. Open the Dashboard.
  2. Sign in with an email address and password.
  3. Create a project or select an existing one.
  4. Copy the project API key from Onboarding or Project Settings.
  5. Install and configure the WatchTower SDK in your app.
  6. Return to the Dashboard to view incoming telemetry.

  ## Main Pages
```
   
   Page                What Users Can Do
  ━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Projects            Select, create, rename, or delete local project entries
  ──────────────────  ─────────────────────────────────────────────────────────────────────
   Onboarding          Create a project and generate an API key
  ──────────────────  ─────────────────────────────────────────────────────────────────────
   Error List          View and filter captured errors
  ──────────────────  ─────────────────────────────────────────────────────────────────────
   Error Detail        Inspect one error and mark it resolved
  ──────────────────  ─────────────────────────────────────────────────────────────────────
   Performance         View response timing, page load, slow endpoints, and event totals
  ──────────────────  ─────────────────────────────────────────────────────────────────────
   Logs                Browse logs, filter by level/time, inspect log details, and refresh
  ──────────────────  ─────────────────────────────────────────────────────────────────────
   Alert Settings      Enable or disable daily email error reports
  ──────────────────  ─────────────────────────────────────────────────────────────────────
   Project Settings    Copy SDK install instructions and the selected project API key
```

  ## Sign In

  The sign-in page requires:

  - A valid email address
  - A password with at least 8 characters

  ## Projects

  Projects represent applications or services being monitored.

  You can:

  - Open a project
  - Create a new project
  - Rename a project
  - Delete a local project entry

  A project must be selected before project-specific pages can show useful data.

  ## Onboarding

 You can create a new project and generate an API key with the onboarding key.

  The page provides:

  - Project name input
  - API key generation
  - Copy button for the API key
  - SDK setup instructions
  - Link back into the Dashboard

  Keep the API key private. Do not paste real API keys into public docs, screenshots, or issues.

  ## Error Monitoring

  The error list shows captured errors for the selected project.

  You can filter by:

  - Severity
  - Time range
  - Status: unresolved, resolved, or all

  Opening an error shows the message, severity, service, environment, timestamps, stack trace, and optional
  timeline/deployment context.

  You can mark an error as resolved from the detail page.

  ## Performance

  The Performance page shows project performance data, including:

  - Average response time
  - Page load time
  - Slowest endpoint
  - Total performance events
  - Response time chart
  - Slow endpoint list

  If no data appears, the selected project may not have sent performance events yet.

  ## Logs

  The Logs page shows captured log entries.

 You can:

  - Filter by level: all, info, warn, error
  - Filter by time range
  - Change page size
  - Refresh manually
  - Enable auto-refresh
  - Open a log detail drawer

  ## Alerts

  Alert Settings currently supports email notification preferences for the selected project.

  If no project is selected, the toggle is disabled.

  ## Project Settings

  Project Settings shows setup information for the selected project.

  You can copy:

  - SDK install command
  - Project API key

  ## Troubleshooting

  If no projects appear, create one from Onboarding.

  If errors, logs, or performance data do not load:

  - Make sure a project is selected.
  - Make sure the project has an API key.
  - Make sure the SDK is installed and sending data.
  - Try refreshing the page.

  If Project Settings is empty, return to Projects and open a project first.