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
 