# ADR-002: Structured Logging with JSON Output

**Status:** Accepted

## Context

Services produce logs consumed by centralised logging infrastructure (e.g. CloudWatch, Datadog, ELK). Approaches considered:

- **Unstructured text logs** — human-readable but difficult to query, alert on, or correlate across services
- **Structured JSON logs** — machine-parseable, queryable, consistent across services

## Decision

All services MUST emit logs as **structured JSON** to stdout/stderr. This applies to application logs, request logs, and error logs across every runtime and language.

**Never use unstructured text logging** (e.g. `fmt.Println`, `console.log` with interpolated strings, `log.info("message: " + val)`). Always use a structured logging library that outputs JSON.

## Constraints

- **Format**: Every log line must be a single JSON object written to stdout or stderr
- **Required fields**: Every log entry must include `timestamp` (ISO 8601), `level` (debug/info/warn/error), `message`, and `service` (the emitting service name)
- **Correlation**: Include `trace_id` and `request_id` fields when available to support distributed tracing
- **No multi-line logs**: Stack traces and error details must be embedded as a single string value, never spread across multiple lines
- **Sensitive data**: Never log secrets, tokens, passwords, or PII. Redact or omit these fields
- **Library choices**: Use `slog` (Go), `structlog` (Python), `pino` (Node.js), or the idiomatic structured logger for your language
- **Log levels**: Use `error` for failures requiring attention, `warn` for degraded but recoverable states, `info` for significant events, `debug` for development diagnostics (disabled in production by default)
