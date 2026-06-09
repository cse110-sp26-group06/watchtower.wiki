# SDK

## Purpose

  The WatchTower SDK is the browser-side JavaScript library that customer applications install to capture client-side
  telemetry and send it to the WatchTower backend. It is designed to run silently inside another website without
  breaking the host application.

## Location

  - Source: `/sdk/watchtower-sdk/src`
  - Design notes: `/sdk/admin/sdk-design.md`
  - Schemas: `/sdk/watchtower-sdk/src/types`

## Responsibilities

  The SDK is responsible for:

  - Initializing WatchTower with project configuration
  - Capturing browser runtime errors
  - Capturing unhandled promise rejections
  - Capturing console logs through safe console wrapping
  - Normalizing captured signals into event objects
  - Validating event shape before enqueueing
  - Batching events by type
  - Sending batches to the backend ingestion API

  The SDK is not responsible for:

  - Storing events long term
  - Rendering dashboard UI
  - Authenticating dashboard users
  - Querying historical events
  - Resolving errors
  - Owning project or user records

## High-Level Architecture

  Customer Browser
     |
     | initWatchtower(config)
     v
  Signal Capture
     |
     | errors, promise rejections, console calls
     v
  Parsing / Normalization
     |
     | parseError(), parseLog()
     v
  Validation
     |
     | isValidEvent()
     v
  Batching Engine
     |
     | count-based or time-based flush
     v
  Transport Layer
     |
     | POST batch to backend ingestion endpoint
     v
  WatchTower Backend

## Public API

The SDK contains all functions needed for basic usage within the browser. For basic usage, you need only use the initWatchtower method as described in the setup. For contributors or users who desire extended functionality, the following functions may be integrated to your codebase to assist with this.

### Initialization

  /**
   * Initializes the WatchTower SDK and starts the global batching engine.
   *
   * This function must be called once at application startup. It configures
   * authentication, environment metadata, batching thresholds, and starts the
   * background flush timers responsible for sending events to the backend.
   *
   * @param {Object} [config={}] - Optional configuration object.
   * @param {string} config.apiKey - Project API key used to authenticate with the backend.
   * @param {string} [config.service="unknown-service"] - Logical service or app name.
   * @param {string} [config.environment="production"] - Deployment environment name.
   * @param {number} [config.errorMaxTimeMs=1000] - Max delay before flushing errors.
   * @param {number} [config.errorMaxCount=10] - Max queued errors before flush.
   * @param {number} [config.logMaxTimeMs=3000] - Max delay before flushing logs.
   * @param {number} [config.logMaxCount=50] - Max queued logs before flush.
   * @param {number} [config.spanMaxTimeMs=2000] - Max delay before flushing performance/span events.
   * @param {number} [config.spanMaxCount=25] - Max queued performance/span events before flush.
   * @throws {Error} Throws if called more than once or if `apiKey` is missing.
   * @returns {void}
   */
  export function initWatchtower(config = {}) {}

  Example usage:

  /**
   * Example SDK initialization using placeholder values only.
   *
   * @returns {void}
   */
  function initializeObservability() {
    initWatchtower({
      apiKey: "<WATCHTOWER_API_KEY>",
      service: "frontend-app",
      environment: "production"
    });
  }

  ### Error Capturing

  /**
   * Manually captures an error and sends it through the WatchTower batching engine.
   *
   * Use this when the application catches an error but still wants to report it.
   * If WatchTower has not been initialized, the function exits without throwing.
   *
   * @param {Error|any} error - Error object or arbitrary value to capture.
   * @returns {void}
   */
  export function captureError(error) {}

  Example usage:

  /**
   * Example manual error capture with a sanitized placeholder operation.
   *
   * @returns {void}
   */
  function runRiskyOperation() {
    try {
      performApplicationWork();
    } catch (error) {
      captureError(error);
    }
  }

  ### Signal Capture

  The SDK currently captures two main signal categories.

  #### Runtime Errors

  initWatchtower() registers a global window error listener. Captured errors are parsed and enqueued as error events.

  /**
   * Converts an Error, ErrorEvent, PromiseRejectionEvent, string, or unknown value
   * into a normalized WatchTower error event.
   *
   * @param {Error|ErrorEvent|PromiseRejectionEvent|any} input - Captured error-like input.
   * @returns {{event_type: "error", timestamp: string, payload: object}} Normalized error event.
   */
  export function parseError(input) {}

  #### Console Logs

  The SDK wraps selected console methods and forwards the original arguments into the logging pipeline while still
  calling the original console method.

  Wrapped methods:

  - console.log
  - console.warn
  - console.error
  - console.info

  /**
   * Applies WatchTower console overrides.
   *
   * Each override captures log metadata, forwards the event to the batching
   * pipeline, and then calls the original console method so application behavior
   * remains unchanged.
   *
   * @param {Function} captureFn - Function invoked with `(level, args)`.
   * @returns {void}
   */
  export function patchConsole(captureFn) {}

  /**
   * Converts a captured console call into a WatchTower log event.
   *
   * @param {string} level - Console severity level such as "log", "warn", "error", or "info".
   * @param {any[]} [args=[]] - Raw console arguments captured by the wrapper.
   * @returns {{event_type: "log", timestamp: string, payload: object}} Normalized log event.
   */
  export function parseLog(level, args = []) {}

  ### Event Shape

  All SDK events are batched into a shared envelope before transport.

  {
    "api_key": "<WATCHTOWER_API_KEY>",
    "service": "frontend-app",
    "environment": "production",
    "events": [
      {
        "event_type": "error",
        "timestamp": "2026-01-01T00:00:00.000Z",
        "payload": {
          "message": "Example error message",
          "type": "TypeError",
          "stack_trace": "Example stack trace",
          "file": "app.js",
          "lineno": 10,
          "colno": 5
        }
      }
    ]
  }

  Use only placeholder values in public documentation. Do not paste real API keys, customer stack traces, user
  identifiers, or production payloads.

  ### Validation

  Before enqueueing, the SDK validates event structure with isValidEvent().

  /**
   * Validates whether an event object is a supported WatchTower event and is
   * structurally correct for its declared type.
   *
   * Supported event types are currently error, log, and performance.
   *
   * @param {object} event - Event object to validate.
   * @returns {boolean} True if the event is valid.
   */
  export function isValidEvent(event) {}

### Batching

  The BatchingEngine maintains separate queues for supported event types. Events flush when either the count threshold
  or time threshold is reached.

  Default thresholds:

| Event Type   | Max Time | Max Count |
|---|---|---|
| Error | 1000 ms | 10 |
| Log | 3000 ms | 50 |
| Performance/Span | 2000 ms | 25 |

  /**
   * Adds an event to the appropriate queue and triggers flush checks.
   *
   * The event is ignored if the engine is stopped, if validation fails, or if the
   * queue type does not match the event's declared `event_type`.
   *
   * @param {"error"|"log"|"performance"} type - Queue type to enqueue into.
   * @param {object} event - Normalized event payload.
   * @returns {void}
   */
  enqueue(type, event) {}

  /**
   * Flushes a specific event queue and sends its batch to the backend.
   *
   * The method clears any active timer for the event type, creates a batch
   * envelope, sends it through the configured transport function, and resets
   * the queue after sending.
   *
   * @param {"error"|"log"|"performance"} type - Queue type to flush.
   * @returns {Promise<void>}
   */
  async flush(type) {}

  /**
   * Flushes all event queues regardless of thresholds.
   *
   * Useful during shutdown, page unload, or manual draining.
   *
   * @returns {Promise<void>}
   */
  async flushAll() {}

  ### Transport

  The transport layer routes event batches to backend ingestion endpoints.

  /**
   * Routes a batch of events to the correct backend ingestion sender based on
   * event type.
   *
   * @param {"error"|"log"|"span"} type - Event batch type.
   * @param {object} batch - Batch envelope containing metadata and events.
   * @returns {Promise<any>} Result from the underlying sender.
   * @throws {Error} Throws when the event type has no configured sender.
   */
  export const send = async (type, batch) => {};


