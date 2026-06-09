# SDK

## Purpose

  The WatchTower SDK is the browser-side JavaScript library that customer applications initialize to capture client-side
  telemetry and send it to the WatchTower backend.

  The SDK currently supports:

  - Global JavaScript error capture
  - Unhandled promise rejection capture
  - Manual error capture
  - Console log capture
  - Browser performance capture through PerformanceObserver
  - Event validation
  - Per-type batching
  - Transport to backend ingestion endpoints

## Location

  - Source: `/sdk/watchtower-sdk/src`
  - Design notes: `/sdk/admin/sdk-design.md`
  - Schemas: `/sdk/watchtower-sdk/src/types`

## High-Level Flow

  Customer App
    |
    | initWatchtower(config)
    v
  SDK Signal Capture
    |
    | errors, promise rejections, console calls, performance entries
    v
  Parsers
    |
    | parseError(), parseLog(), parsePerformance()
    v
  Validation
    |
    | isValidEvent()
    v
  BatchingEngine
    |
    | count-based or time-based flush
    v
  Transport
    |
    | send()
    v
  Backend Ingestion API

 ## Initialization

  The SDK should be initialized once when the host application starts.

  /**
   * Initializes WatchTower for a browser application.
   *
   * This example uses placeholder values only. Do not commit real API keys,
   * customer URLs, user identifiers, or local secret values to documentation.
   *
   * @returns {void}
   */
  function initializeWatchTower() {
    initWatchtower({
      apiKey: "<WATCHTOWER_API_KEY>",
      service: "<SERVICE_NAME>",
      environment: "<ENVIRONMENT>",
      errorMaxTimeMs: 1000,
      errorMaxCount: 10,
      logMaxTimeMs: 3000,
      logMaxCount: 50,
      performanceMaxTimeMs: 2000,
      performanceMaxCount: 25
    });
  }

## Public API

The SDK contains all functions needed for basic usage within the browser. For basic usage, you need only use the initWatchtower method as described in the setup. For contributors or users who desire extended functionality, the following functions may be integrated to your codebase to assist with this.

  ### initWatchtower

  /**
   * Initializes the WatchTower SDK and starts the global batching engine.
   *
   * This function must be called once at application startup. It configures
   * authentication, environment metadata, batching thresholds, and starts the
   * background flush timers responsible for sending events to the backend.
   *
   * @function initWatchtower
   * @param {Object} [config={}] - Optional configuration object.
   * @param {string} config.apiKey - API key used to authenticate with the WatchTower backend.
   * @param {string} [config.service="unknown-service"] - Logical service name, such as a frontend app or product area.
   * @param {string} [config.environment="production"] - Deployment environment, such as production, staging, or
   development.
   * @param {number} [config.errorMaxTimeMs=1000] - Maximum time before flushing error events.
   * @param {number} [config.errorMaxCount=10] - Maximum number of queued error events before flushing.
   * @param {number} [config.logMaxTimeMs=3000] - Maximum time before flushing log events.
   * @param {number} [config.logMaxCount=50] - Maximum number of queued log events before flushing.
   * @param {number} [config.performanceMaxTimeMs=2000] - Maximum time before flushing performance events.
   * @param {number} [config.performanceMaxCount=25] - Maximum number of queued performance events before flushing.
   * @throws {Error} Throws if WatchTower is initialized more than once or if `apiKey` is missing.
   * @returns {void}
   */
  export function initWatchtower(config = {}) {}

  ### captureError

  /**
   * Manually captures an error and sends it through the WatchTower batching engine.
   *
   * Use this when application code catches an error but still wants to report it.
   * If WatchTower has not been initialized, this function warns and exits.
   *
   * @param {Error|any} error - Error object or arbitrary error-like value to capture.
   * @returns {void}
   */
  export function captureError(error) {}

  ### capturePerformance

  /**
   * Manually captures a browser performance entry and sends it through the
   * WatchTower batching engine.
   *
   * Most users do not need to call this directly because `initWatchtower()`
   * registers a PerformanceObserver for resource, paint, and navigation entries.
   *
   * @param {PerformanceEntry} entry - Performance entry to capture.
   * @returns {void}
   */
  export function capturePerformance(entry) {}

  ## Automatic Capture

  Calling initWatchtower() enables these capture paths.

|  Signal | Capture Mechanism | Event Type|
|---|---|---|
| Runtime errors  | window.addEventListener("error", ...)  | error |
| Unhandled promises | window.addEventListener("unhandledrejection", ...) | error |
| Console calls  | Wrapped console.log, console.warn, console.error, console.info | log |
| Resource timing | PerformanceObserver | performance |
| Paint timing | PerformanceObserver | performance |
| Navigation timing | PerformanceObserver | performance |
  
  ### Event Parsing

  /**
   * Converts an ErrorEvent, PromiseRejectionEvent, Error object, string, or
   * unknown value into a normalized WatchTower error event.
   *
   * @param {ErrorEvent|PromiseRejectionEvent|Error|any} input - Captured error-like input.
   * @returns {{event_type: "error", timestamp: string, payload: {message: string, type: string, stack_trace: string,
   file: string, lineno: number|string, colno: number|string}}} Normalized error event.
   */
  export function parseError(input) {}

  ### Logs

  /**
   * Converts a captured console call into a normalized WatchTower log event.
   *
   * @param {string} level - Console severity level, such as log, warn, error, or info.
   * @param {any[]} [args=[]] - Raw console arguments captured by the wrapper.
   * @returns {{event_type: "log", timestamp: string, payload: {level: string, timestamp: string, message: string,
   file?: string, lineno?: number, colno?: number}}} Normalized log event.
   */
  export function parseLog(level, args = []) {}

  ### Performance

  /**
   * Converts a captured PerformanceEntry into a normalized WatchTower
   * performance event.
   *
   * Payload fields vary by `entryType`. The current parser handles resource,
   * paint, and navigation entries.
   *
   * @param {PerformanceEntry} entry - Raw entry from PerformanceObserver.
   * @returns {{event_type: "performance", timestamp: string, payload: object}} Normalized performance event.
   */
  export function parsePerformance(entry) {}

  ### Console Wrapping

  The SDK preserves the original console behavior while also forwarding log events into the WatchTower pipeline.

  /**
   * Applies WatchTower console overrides.
   *
   * Each override captures log metadata, forwards the event to the batching
   * pipeline, and then calls the original console method.
   *
   * @param {Function} captureFn - Function invoked with `(level, args)`.
   * @returns {void}
   */
  export function patchConsole(captureFn) {}

  Wrapped methods:

  - console.log
  - console.warn
  - console.error
  - console.info

  ### Batch Envelope

  All event types are sent inside the same batch envelope.

  {
    "api_key": "<WATCHTOWER_API_KEY>",
    "service": "<SERVICE_NAME>",
    "environment": "<ENVIRONMENT>",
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

  ### Batching

  The SDK uses BatchingEngine to maintain separate queues for:

  - error
  - log
  - performance

  Queues flush when either the count threshold or time threshold is reached.

  /**
   * Adds an event to the appropriate queue and triggers flush checks.
   *
   * The event is ignored when the engine is stopped, validation fails, or the
   * queue type does not match the event's declared `event_type`.
   *
   * @param {"error"|"log"|"performance"} type - Event type queue to enqueue into.
   * @param {Object} event - Normalized event payload.
   * @returns {void}
   */
  enqueue(type, event) {}

  /**
   * Flushes a specific event queue and sends its batch to the backend.
   *
   * This clears any active timer for the event type, creates a batch envelope,
   * sends it through the configured transport function, and resets the queue.
   *
   * @param {"error"|"log"|"performance"} type - Event type queue to flush.
   * @returns {Promise<void>}
   */
  async flush(type) {}

  /**
   * Flushes all event queues regardless of thresholds.
   *
   * @returns {Promise<void>}
   */
  async flushAll() {}

  ### Validation

  Events are validated before being accepted into a queue.

  /**
   * Validates whether an event object is a supported WatchTower event and
   * structurally correct.
   *
   * Supported event types are error, log, and performance.
   *
   * @param {object} event - Event object to validate.
   * @returns {boolean} True if the event is valid and matches its declared type.
   */
  export function isValidEvent(event) {}

  ### Transport

  The transport router maps event types to backend sender functions.

  /**
   * Routes a batch of events to the correct API endpoint based on event type.
   *
   * @param {"error"|"log"|"performance"} type - Type of event batch being sent.
   * @param {Object} batch - Batch envelope containing API key, service, environment, and events.
   * @returns {Promise<any>} Result of the underlying API call.
   * @throws {Error} Throws when the event type has no configured sender.
   */
  export const send = async (type, batch) => {};

  ### Error Events

  Used for runtime exceptions and unhandled promise rejections.

  Required payload fields include:

  - message
  - type
  - stack_trace
  - file
  - lineno
  - colno

  ### Log Events

  Used for wrapped console output.

  Common payload fields include:

  - level
  - message
  - timestamp
  - optional source location fields

  ### Performance Events

  Used for browser performance entries.

  Supported entryType values:

  - resource
  - paint
  - navigation

  Resource entries may include network timing fields such as connection, DNS, redirect, request, response, protocol,
  status, and transfer size.