# Pulse

Pulse is an opinionated web framework for Blood. You describe your data and your endpoints, and Pulse supplies the rest: routing, JSON, validation, auth, database access, migrations, caching, logging and shutdown. The defaults are safe and fast, and you only write code for what makes your service different.

Order of priorities when two goals conflict:

1. **Security.** The safe behaviour is the default. Turning it off takes an explicit, visible line.
2. **Performance.** Close to the raw `http` package, and it uses the cores it is given.
3. **Modularity.** Databases, middleware and features plug in without changes to the framework.
4. **Simplicity.** Someone who has never seen Pulse can build a service from the README alone. When a feature needs the user to wire several layers by hand, the design is wrong.

## What to build

| Path | Package | What it is |
|---|---|---|
| `projects/pulse` | `pulse` | The framework, a library |
| `projects/pulse-metrics` | `pulse.metrics` | A plugin in its own package, which proves that plugins work |
| `projects/desk` | `desk` | A task tracker built with Pulse, which proves that the whole thing works |

The three packages exist as stubs. Names, paths and the entry point `desk.main` are fixed. More packages are fine if the design needs them, for example one per database driver.

**The framework's API is yours to design.** This spec says what it must do, not which functions it has. The HTTP behaviour of `desk` is exact, because it's checked from outside against the built binary.

Build on Blood's own packages: `http`, `sql`, `sql.pg`, `sql.sqlite` and `redis` are already in `workspace.blood` with their grants. Don't write another HTTP parser or Postgres client. Packages from anyone else, C code, `Ptr` and `std.Unsafe` are not allowed.

## Framework

### Application

- **F1** A complete service with one JSON endpoint takes at most 15 lines, without imports, comments and blank lines.
- **F2** Handlers are typed. Path, query, header and body values arrive parsed and validated. Returned structs become JSON. Handlers don't touch raw requests unless they want to.
- **F3** Validation rules live next to the field they check. At least: length, range, pattern or format, allowed values, required and optional.
- **F4** A handler fails with a typed error, and Pulse turns it into the response described in [Errors](#errors).
- **F5** Adding a resource with create, read, list, update and delete on a table takes one struct, its rules and its handlers. Each part is written once: no separate copy of the fields for the row, the JSON and the validation, unless they really differ.
- **F6** Configuration comes from environment variables into a typed struct. A missing or invalid value stops the program at startup and names the variable, never its value.
- **F7** OpenAPI 3 is generated from the endpoints. There's no second description to keep in sync.
- **F8** Services can be tested in memory, without sockets, Postgres or Redis, through the same routes and middleware that production uses.

### Data

- **F9** Postgres for production and SQLite in memory for tests, behind one interface. Switching takes one line, and handlers don't change.
- **F10** Redis as the non-SQL store, for sessions, caching and rate limits, behind an interface with an in-memory version.
- **F11** Another SQL or key-value database, such as MySQL or MongoDB, can be added as a package without editing `pulse`. The README says how.
- **F12** Migrations run in order, once, also when two instances start at the same time. A changed migration that already ran stops the program.
- **F13** Transactions roll back on any failure.
- **F14** Connections are pooled and limited. When the pool is full, requests wait for a limited time and then get 503. A database that stops answering doesn't hold a request for more than 10 seconds. If `sql.pg` makes that impossible, write down what you tried.

### Plugins and middleware

- **F15** A plugin can add routes, wrap requests, and run code at startup and shutdown. Enabling one takes one line in the app.
- **F16** Order of middleware is explicit and documented. A plugin can't silently run before authentication or remove a security default.
- **F17** `pulse` doesn't know about `pulse.metrics`. Deleting the plugin's folder and its one line in `desk` leaves everything else working.

### Security defaults

These hold for every Pulse service, without any configuration.

- **F18** Endpoints need a logged-in user unless they're marked public.
- **F19** Unknown JSON fields are refused, so a client can't set fields the endpoint didn't declare.
- **F20** SQL values are always bound. Building SQL from request text isn't possible by accident.
- **F21** Passwords are hashed with Argon2id, at least 19 MiB, 2 iterations and 1 lane, with a random salt per password.
- **F22** Session tokens have at least 256 bits of randomness. Only a hash of the token is stored.
- **F23** Limits on body size, head size, JSON depth, time per request, number of connections and page size.
- **F24** Nothing a client sends can end the process. In Blood a trap, such as an overflow or an index out of range, exits the whole server, so request data needs checked operations.
- **F25** Secrets never reach logs, errors or responses.
- **F26** Each `package.blood` sets `caps` to the least it needs.

### Performance

Measured with the release build over keep-alive connections, with Postgres and Redis on the same machine. The server is pinned to 4 cores unless a rule says otherwise.

- **F27** On one core, `GET /ping` reaches at least 60% of the requests per second of the same reply served with `http.serve` and nothing else.
- **F28** Throughput grows with cores: 4 physical cores give at least 2.5 times the throughput of 1.
- **F29** Slow work, such as hashing a password or a slow query, doesn't hold up other requests. While 8 clients log in continuously, `GET /ping` stays under 50 ms at p99.
- **F30** Memory stays flat under steady load.

### Documentation

- **F31** `projects/pulse/README.md` takes a reader from nothing to a tested service with a database, login and a plugin. Every example compiles.
- **F32** Public functions and types have doc comments that say what they do and how they fail.

## Desk

A task tracker. Users own projects, and projects contain tasks. Users only ever see their own data.

### Running it

`blood build desk.main -o build/desk` produces the server. It reads:

| Variable | Meaning |
|---|---|
| `PORT` | Port on `127.0.0.1`. Required |
| `DATABASE_URL` | `postgres://user:password@host:port/name`. Required |
| `REDIS_URL` | `redis://host:port`. Required |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Optional, set both or neither. Creates this admin at startup if the email isn't registered yet |
| `CORS_ORIGINS` | Optional, comma-separated list of allowed origins |
| `METRICS_TOKEN` | Optional. Turns on `GET /metrics` |

At startup it checks the configuration, runs migrations and starts listening. It's ready within 10 seconds on an empty database. If the configuration is invalid, or Postgres or Redis can't be reached, it exits with a non-zero status within 15 seconds and says why on stderr.

On SIGTERM it stops accepting connections, finishes the requests in progress and exits with 0 within 10 seconds. All data survives a restart, and so do sessions.

### General rules

- Requests and responses are JSON with `Content-Type: application/json`, except errors, metrics and empty responses.
- IDs are opaque strings of 1 to 64 characters from `A-Z a-z 0-9 _ -`. They don't reveal how many rows exist.
- Times are RFC 3339 in UTC, ending in `Z`.
- An optional field without a value is `null` in responses. In requests it can be `null` or left out.
- A path that doesn't exist is 404. A path that exists with another method is 405 with an `Allow` header.
- Every response has `X-Request-Id`. A request's own `X-Request-Id` is kept if it has 8 to 64 characters from `A-Z a-z 0-9 -`. Otherwise a new one is made.
- `HEAD` works wherever `GET` does, and `Allow` can list it.
- Unknown query parameters are ignored. A repeated one is 400.
- Text is stored and returned exactly as sent, including quotes, HTML and any Unicode. Text containing U+0000 is refused with 422.

### Errors

Errors use `Content-Type: application/problem+json`:

```json
{
  "type": "about:blank",
  "title": "Unprocessable Content",
  "status": 422,
  "code": "validation_failed",
  "request_id": "b1f0c2d4-7a55",
  "errors": [{ "field": "email", "code": "invalid" }]
}
```

`errors` is only there for `validation_failed`, with one entry per field that's wrong, all reported at once. A nested field is written as `tasks.0.title`. Its `code` is one of `required`, `unknown`, `type`, `too_short`, `too_long`, `out_of_range`, `invalid`. A list with too few or too many elements is `too_short` or `too_long`. A repeated element is `invalid` at its own place, such as `labels.1`. A body that is valid JSON but not an object is `type` with an empty `field`.

| Status | `code` | When |
|---|---|---|
| 400 | `malformed_json` | The body isn't valid JSON, repeats a key, or nests deeper than 32 levels. Also a missing body and lone surrogates |
| 400 | `bad_request` | A query parameter or cursor is invalid |
| 401 | `unauthenticated` | No valid session. Includes `WWW-Authenticate: Bearer` |
| 401 | `invalid_credentials` | Wrong email or password, the same response for both |
| 403 | `forbidden` | Logged in, but not allowed |
| 403 | `csrf_failed` | See [Sessions](#sessions) |
| 404 | `not_found` | It doesn't exist, or it belongs to someone else |
| 405 | `method_not_allowed` | |
| 409 | `email_taken` | |
| 412 | `version_mismatch` | See [Projects](#projects) |
| 413 | `body_too_large` | The body is over 1 MiB, with or without `Content-Length` |
| 415 | `unsupported_media_type` | A body that isn't declared as `application/json` |
| 422 | `validation_failed` | |
| 429 | `rate_limited` | Includes `Retry-After` in seconds |
| 500 | `internal` | Details go to the log, never to the client |
| 503 | `unavailable` | Postgres or Redis is down, or the pool is full |

The `http` package refuses some requests before Desk sees them: 400 for broken or ambiguous framing, a missing `Host` or a broken percent escape, 408 for a request that's too slow, 414 for a target that's too long, 431 for a head over 8 KiB or 32 fields, 501 for unknown methods, and 413 for bodies far over the limit. These answers can have any body, and the rules about request IDs, headers and logs don't apply to them. A request that hasn't arrived completely after 15 seconds gets 408 or loses its connection.

Checks run in this order: route, method, session, CSRF, body size, media type, JSON, validation, login limit, then the resource itself. So a request without a session gets 401 even if its body is broken.

### Security headers

Every response that Desk's own code produces has `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer` and `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`. Every endpoint that needs a session, and everything under `/auth`, also has `Cache-Control: no-store`. No header names the framework or its version.

CORS is off by default. For an origin in `CORS_ORIGINS`, responses carry that exact origin in `Access-Control-Allow-Origin` and `Vary: Origin`, and preflight requests get 204. Other origins get no CORS headers, and their preflight requests are 405. `*` as a value of `CORS_ORIGINS` is invalid configuration.

### Health

| Endpoint | Public | Response |
|---|---|---|
| `GET /ping` | yes | 200 `{"pong":true}`, without touching a database |
| `GET /health/live` | yes | 200 `{"status":"ok"}` while the process runs |
| `GET /health/ready` | yes | 200 `{"status":"ok"}`, or 503 while Postgres or Redis is down. Recovers by itself |
| `GET /openapi.json` | yes | An OpenAPI 3 document with every endpoint in this spec except `/metrics` |
| `GET /metrics` | no | From the `pulse.metrics` plugin |

`/metrics` needs `Authorization: Bearer <METRICS_TOKEN>`, and is 404 when the variable isn't set. It returns Prometheus text with a counter `http_requests_total` labelled `method`, `route` and `status`, and a histogram `http_request_duration_seconds` labelled `method` and `route`. `route` is the pattern, such as `/projects/{id}`, never the real path. Requests that match no route or method share one label.

### Accounts

| Endpoint | Public | Success |
|---|---|---|
| `POST /auth/register` | yes | 201, the user |
| `POST /auth/login` | yes | 200, see [Sessions](#sessions) |
| `POST /auth/logout` | no | 204. The session stops working at once |
| `GET /me` | no | 200, the user |
| `GET /admin/users` | admin only | 200, a page of users |

A user is `{"id", "email", "role", "created_at"}`, where `role` is `user` or `admin`.

Registering takes `{"email", "password"}`. An email has 3 to 254 characters, one `@`, something on both sides, and no spaces or control characters. Emails are unique regardless of upper and lower case, and are returned in lower case. A password has 12 to 128 bytes. There's no way to register as an admin.

Login fails equally for an unknown email and a wrong password, and takes about the same time. After 10 failed logins for one email within a minute, further attempts for that email get 429 until the minute is over, even with the right password. A successful login doesn't reset the count, and an invalid body doesn't add to it. Other emails aren't affected.

### Sessions

Login takes `{"email", "password", "mode"}`. The rules for new passwords don't apply here: a short password is just wrong. `mode` is optional: `token` (the default) or `cookie`. Sessions last 24 hours.

- **token** returns `{"token", "expires_at"}`. The client sends `Authorization: Bearer <token>`.
- **cookie** returns `{"csrf_token", "expires_at"}` and sets the cookie `session` with `HttpOnly`, `Secure`, `SameSite=Lax` and `Path=/`. The token itself isn't in the body. With a cookie, every request that isn't `GET`, `HEAD` or `OPTIONS` needs the header `X-CSRF-Token` with that value, otherwise it's 403 `csrf_failed`. A CSRF token only works for its own session.

If a request has both, the `Authorization` header counts and the cookie is ignored.

### Projects

A project is `{"id", "name", "description", "version", "created_at", "updated_at"}`. `name` has 1 to 100 characters. `description` is optional, up to 2,000 characters. Characters are Unicode code points. `version` starts at 1 and goes up by one with each change.

| Endpoint | Success |
|---|---|
| `POST /projects` | 201, the project, with `Location: /projects/{id}` |
| `GET /projects` | 200, a page, newest first |
| `GET /projects/{id}` | 200, the project |
| `PATCH /projects/{id}` | 200, the project. Only the fields that were sent change |
| `DELETE /projects/{id}` | 204. Its tasks go too |

`GET` for one project returns `ETag: "<version>"`. With `If-None-Match` and the same tag, it returns 304 without a body. `PATCH` accepts `If-Match`: if the tag isn't the current one, the answer is 412 and nothing changes. When several `PATCH` requests with the same `If-Match` arrive at once, exactly one succeeds. In a `PATCH`, `null` clears `description` and is invalid for `name`. Sending a field counts as a change, even with the same value. An empty object is valid and changes nothing, not even `version`, but `If-Match` still counts.

### Pages

Lists return `{"items": [...], "next_cursor": "..."}`. `next_cursor` is `null` on the last page. `limit` is 1 to 100, 20 by default, and any other value is 400. `cursor` comes from the previous page. Following the cursors returns every item exactly once, even if items are added on the way. A cursor that was changed by the client is 400, or behaves like some valid cursor, but never shows someone else's data. A cursor used with another `sort` is 400. Users are listed newest first.

### Tasks

A task is `{"id", "project_id", "title", "status", "priority", "due_at", "labels", "created_at", "updated_at"}`.

| Field | Rules |
|---|---|
| `title` | Required, 1 to 200 characters |
| `status` | `todo` (default), `doing` or `done` |
| `priority` | Whole number from 1 to 5, 3 by default. `3.0` is 3, and `2.5` is `type` |
| `due_at` | Optional time, any offset is accepted and returned in UTC |
| `labels` | Up to 10 different labels of 1 to 30 characters, `[]` by default. The order is kept |

In a `PATCH`, `null` clears `due_at` and is `invalid` for the other fields. Tasks created together keep their order.

| Endpoint | Success |
|---|---|
| `POST /projects/{id}/tasks` | 201, the task, with `Location: /projects/{id}/tasks/{task_id}` |
| `POST /projects/{id}/tasks/bulk` | 201 `{"items": [...]}`. Takes `{"tasks": [...]}` with 1 to 100 tasks. All are created or none |
| `GET /projects/{id}/tasks` | 200, a page. Filters: `status` and `label`. `sort` is `created_at` (default), `-created_at`, `priority` or `-priority` |
| `GET /projects/{id}/tasks/{task_id}` | 200, the task |
| `PATCH /projects/{id}/tasks/{task_id}` | 200, the task |
| `DELETE /projects/{id}/tasks/{task_id}` | 204 |
| `GET /projects/{id}/stats` | 200 `{"total", "todo", "doing", "done"}` |

Stats are cached in Redis for up to 60 seconds, and the header `X-Cache` says `hit` or `miss`. A change to the project's tasks is visible in the next request for its stats.

### Logs

One JSON object per line on stderr. Every finished request has `time`, `level`, `request_id`, `method`, `route`, `status` and `duration_ms`. Values from the client are escaped, so they can't add lines or fields. Passwords, tokens, cookies, CSRF tokens, request bodies and the database URL never appear.

## Not included

WebSockets, HTML templates, GraphQL, background jobs, file uploads, OAuth, HTTP/2 and a MySQL or MongoDB driver. TLS is left to a proxy in front. Blood's cryptography is unaudited, so the README has to say that Pulse isn't ready for production.

## Done

- Every rule above is implemented, and each has a test that fails when the rule is broken.
- From the workspace root, these pass: `blood check && blood lint && blood test`, then `blood test --asan && blood test --tsan`. They don't need Postgres, Redis or a network.
- `bin/services up` starts Postgres and Redis, and Desk has been run against them for real.
- The three packages have a README. Everything is committed.

If something can't be done, or the spec leaves something open, choose the safest reading and write it down in `projects/pulse/DECISIONS.md` with the rule's number. Listing a gap is fine. Claiming that a rule works without checking it isn't.
