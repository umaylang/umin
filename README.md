# Umin

**High-performance, zero-dependency, Gin-inspired web framework for [UMAY](https://github.com/umaylang/umay).**

Built to bring full Go/Gin ergonomics to UMAY with AI-friendly syntax (`fn ... = expr`, grouped param types, `r#"..."#` raw strings, `let ... else`, `#[derive(Json, Default)]`, and `Copy` `Bytes`).

## Features (Full Gin Parity)

- **Engine**: `Umin::new()` (bare) and `Umin::default()` (logger + CORS + security headers + request ID + body limit + panic recovery).
- **Routing**:
  - HTTP helpers: `get`, `post`, `put`, `patch`, `delete`, `options`, `any`, `handle`
  - Path params (`:id`) and catch-all (`*path`)
  - **Priority matching**: exact static > `:param` > `*` catch-all regardless of registration order
  - Automatic `HEAD` → `GET` (empty body, preserving headers & status)
  - Custom `no_route` (404) and `no_method` (405) handlers
  - Prefix-scoped middleware & route groups (`use_mw_prefix`, `group_get`, `group_post`, `group_put`, `group_patch`, `group_delete`, `group_any`)
- **Onion Middleware (`c.next()`)**: before/after hooks for latency, status-aware logging, tracing, and post-handler headers. Legacy flat middlewares keep working automatically.
- **Built-in Middleware**:
  - `umin_logger` — structured JSON access log (`method`, `path`, `pattern`, `status`, `ms`)
  - `umin_trace` — W3C OpenTelemetry `traceparent` propagation
  - `umin_cors` — permissive CORS headers
  - `umin_security_headers` — `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`
  - `umin_no_cache` — `Cache-Control: no-store`
  - `umin_request_id` — propagates or generates `X-Request-Id`
  - `umin_body_limit_64k` — aborts payloads > 64 KiB with HTTP `413` JSON
- **Context (`UminContext`)**:
  - Request: `method`, `path`, `full_path`, `param`, `param_i64`, `query`, `query_i64`, `default_query`, `header`, `header_or`, `form`, `body`, `client_ip`, `cookie`, `bearer_token`, `is_json`, `accepts_json`
  - Per-request KV store: `set_str`, `set_str_lit`, `get_str`, `must_get_str`, `set_i64`, `get_i64`, `has_key`
  - JSON & Multipart: `json_field`, `json_str_field`, `json_i64_field`, `json_bool_field`, `multipart_part`, `multipart_file`, `multipart_count`
  - Response: `status`, `set_header`, `set_header_str`, `set_cookie`, `clear_cookie`, `text`, `html`, `json`, `json_str`, `json_ok`, `json_error`, `data`, `no_content`, `redirect`, `abort`, `abort_with_status`, `abort_with_json`, `is_aborted`
  - WebSocket: `ws_upgrade()` (RFC 6455 `101 Switching Protocols`)
- **Production Runtime**:
  - `r.run(port)` — Linux O(1) `epoll` event loop (automatic `poll()` fallback on macOS/Windows) + in-process panic recovery (`500` JSON, server stays alive) + graceful `SIGTERM`/`SIGINT` shutdown
  - `r.run_poll(port, max_conns)` — non-blocking `poll()` multiplexed loop
  - `r.run_fork(port)` — fork-per-connection loop
  - `r.run_h2(port)` — HTTP/2 HPACK + multiplexed stream server
  - `r.handle_raw(raw)` — zero-socket test helper
- **Ecosystem integration**: Works seamlessly with UMAY's built-in `RedisClient`, `PgClient`/`PgPool` (SCRAM-SHA-256 + prepared statements), `S3Client`, `KafkaClient`, `OtelExporter`, `TlsServer`, and `grpc_*`.

## Quick Start

```umay
mod umin;

fn ping(c: &mut UminContext) = c.json_ok(r#"{"message":"pong"}"#)

fn main() -> i32 {
    let mut r = Umin::default()
    r.get("/ping", ping)
    let rc = r.run(8080u16)
    r.release()
    return rc
}
```

Build & run (with UMAY `feat/ai-syntax` compiler):

```sh
umay build examples/basic.um && ./dist/basic
curl localhost:8080/ping
```

## Run Tests

```sh
umay run tests/umin_test.um
```

## Layout

- `src/umin.um` — Complete Umin web framework
- `examples/basic.um` — Minimal API
- `examples/full_api.um` — Full Gin-parity API showcase
- `examples/websocket.um` — RFC 6455 WebSocket upgrade example
- `tests/umin_test.um` — Comprehensive in-process test suite

## License

Dual-licensed under MIT OR Apache-2.0.
