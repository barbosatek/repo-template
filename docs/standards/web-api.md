# Web & HTTP API Standards

<!--
Tech-specific standards for web applications, HTTP clients, and backend APIs.
-->

## Security

- Mitigate XSS with output encoding, HTML sanitization, and a `Content-Security-Policy` header (`script-src 'self'; object-src 'none'; base-uri 'none';` with CSPRNG nonces). Never whitelist endpoints with unsanitized JSONP callbacks.
- For downstream microservice auth, prefer short-lived asymmetrically signed JWTs (e.g., ES256) with strict algorithm whitelisting over shared symmetric keys.

## HTTP Clients & API Design

- Do not treat expected HTTP status codes (e.g., `304 Not Modified`) as exceptions; branch on status codes instead.
- Do not put large payloads in HTTP headers (respect default header size limits).
- For RPC-style internal or authenticated APIs where CRUD verbs fit poorly, consider REST Level 0.5: one URL per method, `POST` only, JSON payloads, `200`/`400`/`500` for method outcomes, and standard HTTP headers/status codes for cross-cutting concerns (auth, rate limiting).
