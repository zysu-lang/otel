# Changelog

## 0.3.1

The first public release. Nothing changes for a program that uses 0.3.0: only the comments, the README and this file are new.

## 0.3.0

It needs zysu 0.5.5.

- Log lines as data: `logs: :sent`, `:printed` or `:both`.
- `Otel.records` sends the events of `Log` with the trace of their request.
- Fields of events are hidden by their name or by `@seen`. `unmarked: :hidden` hides every text without a mark.
- `Span.mark` adds a value to a whole request, and `Masked.text` makes a word for a session or a person.
- `whole:` always sends the requests that fail or are slow.
- `Span.linked`, `Asked.request` and `Fallen.told`.
- `tls:` for a collector with its own certificate, and `headers_from:` for headers that change.
- `Otel.from_env` also reads the certificate, and the address, headers and certificate for logs.
- `queue_bytes` counts more for each field, close to the memory used. Raise it if `full` grows.

## 0.1.0

The first version: traces, by OTLP over HTTP.
