# Java Reverse Proxy

A thin reverse proxy that sits in front of a **Lucidworks Fusion** or **Apache SOLR**
backend. It inspects and rewrites request query parameters before forwarding the
request upstream, then streams the upstream response back to the caller.

The proxy listens over **HTTPS by default** (HTTP is opt-in) and is configured
entirely through **environment variables** — nothing is hard-coded.

## What it does

- **Reverse proxies** any path/method to the configured Fusion/SOLR target.
- **Inspects and rewrites `start` / `rows`** (SOLR/Fusion paging parameters):
  - injects defaults when absent,
  - rejects non-numeric / negative values with `HTTP 400` (configurable),
  - clamps `rows` (and optionally `start`) to safe maximums so a client cannot
    request an unbounded result window.
- **Forwards all request/response headers** (minus hop-by-hop headers) and adds
  the standard reverse-proxy headers so the backend sees the real client:
  - `X-Forwarded-For` — the originating client IP, chained onto any value the
    client already sent (e.g. `203.0.113.9, 198.51.100.7`),
  - `X-Real-IP` — the immediate client IP,
  - `X-Forwarded-Proto` / `X-Forwarded-Host` / `X-Forwarded-Port` — the scheme,
    host and port the client used (preserved if already supplied upstream),
  - `Via` — identifies this proxy hop.
- **Proxies all HTTP verbs** (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, …)
  with request bodies forwarded for the methods that carry them. Individual verbs
  can be turned off via `PROXY_DISABLED_METHODS` (disabled verbs return `405`).
- **CORS support** (enabled by default): answers `OPTIONS` preflight requests
  locally and adds the `Access-Control-*` headers to responses, with a
  configurable origin allowlist, methods, headers, credentials and max-age.
- **HTTPS by default**, generating a self-signed certificate for development when
  no keystore is supplied.
- Optional **Basic Auth** injection toward the upstream and **TLS trust** options
  for HTTPS backends with self-signed certificates.

## Build & run

```bash
mvn -q package
java -jar target/java-reverse-proxy.jar
```

Copy `.env.example` to `.env` and export the values (or set them in your
environment / Replit Secrets) before running.

A local health check is served at `/healthz` and `/healthcheck` (handled by the
proxy itself, not forwarded upstream).

### Example

```bash
# Proxy listens on https://localhost:8443 and forwards to http://localhost:8983
export TARGET_URL=http://localhost:8983
export PROXY_LISTEN_PORT=8443
java -jar target/java-reverse-proxy.jar

# rows above the max is clamped, missing start/rows are defaulted:
curl -k "https://localhost:8443/solr/mycollection/select?q=*:*&rows=9999"
```

## Configuration (environment variables)

| Variable | Default | Description |
| --- | --- | --- |
| `PROXY_LISTEN_SCHEME` | `https` | Listener scheme: `https` or `http`. |
| `PROXY_LISTEN_HOST` | `0.0.0.0` | Listener bind address. |
| `PROXY_LISTEN_PORT` | `8443`/`8080` | Listener port. `PORT` overrides it when set. |
| `PROXY_WORKER_THREADS` | `cpu*2` (min 8) | Request handler thread pool size. |
| `TARGET_URL` | — | Absolute upstream URL, e.g. `https://fusion:8983`. |
| `TARGET_SCHEME` | `http` | Used only when `TARGET_URL` is unset. |
| `TARGET_HOST` | — | Required when `TARGET_URL` is unset. |
| `TARGET_PORT` | `443`/`80` | Used only when `TARGET_URL` is unset. |
| `TARGET_BASE_PATH` | _(empty)_ | Optional path prefix prepended to every request. |
| `TARGET_CONNECT_TIMEOUT_MS` | `10000` | Upstream connect timeout. |
| `TARGET_REQUEST_TIMEOUT_MS` | `60000` | Upstream request timeout. |
| `TARGET_TRUST_ALL` | `false` | Skip upstream TLS verification (dev only). |
| `TARGET_TRUSTSTORE_PATH` | — | Truststore to validate an HTTPS backend. |
| `TARGET_TRUSTSTORE_PASSWORD` | — | Truststore password. |
| `TARGET_BASIC_AUTH_USER` | — | Inject Basic Auth toward upstream. |
| `TARGET_BASIC_AUTH_PASSWORD` | — | Basic Auth password. |
| `FORWARDED_TRUST_CLIENT_HEADERS` | `false` | `false` = edge: overwrite `X-Forwarded-*` from the real connection (anti-spoof); `true` = behind a trusted proxy: chain `X-Forwarded-For` and keep inbound `X-Forwarded-Proto/Host/Port`. |
| `PROXY_DISABLED_METHODS` | — | Comma-separated verbs to turn off (e.g. `DELETE,PUT`); they return `405` and are dropped from the CORS `Allow-Methods`. |
| `CORS_ENABLED` | `true` | Answer `OPTIONS` preflight locally and add `Access-Control-*` headers. |
| `CORS_ALLOW_ORIGIN` | `*` | `*` or a comma-separated allowlist (exact origin is reflected). |
| `CORS_ALLOW_METHODS` | `GET,POST,PUT,PATCH,DELETE,OPTIONS,HEAD` | Methods advertised on preflight. |
| `CORS_ALLOW_HEADERS` | `*` | Allowed request headers; `*` reflects the preflight's requested headers. |
| `CORS_EXPOSE_HEADERS` | — | Response headers exposed to the browser. |
| `CORS_ALLOW_CREDENTIALS` | `false` | When `true`, reflect the origin instead of `*` and send `Allow-Credentials`. |
| `CORS_MAX_AGE` | `3600` | Preflight cache lifetime in seconds. |
| `TLS_KEYSTORE_PATH` | `certs/proxy-keystore.p12` | Listener keystore; generated if missing. |
| `TLS_KEYSTORE_PASSWORD` | `changeit` | Keystore/key password. |
| `TLS_KEYSTORE_TYPE` | `PKCS12` | Keystore type. |
| `TLS_CERT_CN` | `localhost` | CN/SAN for the generated self-signed cert. |
| `PARAM_START_DEFAULT` | `0` | Injected `start` when absent. |
| `PARAM_ROWS_DEFAULT` | `10` | Injected `rows` when absent. |
| `PARAM_ROWS_MAX` | `100` | Maximum allowed `rows` (clamped). |
| `PARAM_START_MAX` | `-1` | Maximum allowed `start` (`-1` = unbounded). |
| `PARAM_REJECT_INVALID` | `true` | Reject invalid values with 400; else reset to default. |

## Layout

```
java-reverse-proxy/
├── pom.xml
├── .env.example
└── src/main/java/com/harcor/proxy/App.java
```

`App.java` is a single self-contained class with nested helpers: `Config`
(env loading), `ParameterPolicy` (`start`/`rows` rules), `Tls` (self-signed
cert generation + SSLContext), and `ProxyHandler` (forwarding).
