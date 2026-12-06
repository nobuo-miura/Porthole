# Security Policy

[English](SECURITY.md) | [日本語](SECURITY.ja.md)

## What Porthole is, and what that means for security

Porthole is a diagnostic tool, not a service. Two of its properties are deliberate and
are not going to change:

- **It has no authentication.** Anyone who can reach its port can run checks and read
  the check history, error messages included.
- **It connects to any host and port you give it.** That is the whole point of the tool.

So the following are *intended behavior*, not vulnerabilities, and reports about them
will be closed as such:

- An unauthenticated caller can use `/api/check`.
- `/api/check` can be pointed at an internal address, a cloud metadata endpoint, or
  `localhost` (server-side request forgery by design).
- The check history exposes hostnames, usernames and error strings to anyone who can
  reach the UI.

The mitigation for all of these is operational, and it is the same one the README gives:
run Porthole only as long as you need it, reach it over a port forward or on localhost,
and never expose it to the internet or put it behind a public load balancer.

## In scope

Reports in these areas are very much wanted:

- **TLS handling** — a connection that silently falls back to plaintext when
  `ssl_mode` asks for `require` or stronger, or `verify-ca` / `verify-full` accepting a
  certificate it should reject.
- **Credential handling** — a username, password or URI leaking somewhere other than
  the response to the caller who supplied it (server logs, the history of a *different*
  check, an error message sent to a third party).
- **DSN/URI injection** — a crafted host, username, password or database name that
  changes the meaning of the connection string instead of being escaped.
- **Remote code execution, path traversal, or cross-site scripting** in the binary or
  the web UI.
- **Known vulnerabilities** in a pinned dependency or in the published container image
  that affect Porthole's own code paths.

## Supported versions

Only the most recent release is supported. Fixes are published as a new release rather
than backported.

| Version | Supported |
|---------|-----------|
| 1.0.x (latest release) | Yes |
| Older releases | No |

## Reporting a vulnerability

Please **do not open a public issue** for a security problem.

Use GitHub's private vulnerability reporting instead: open the
[Security tab](https://github.com/nobuo-miura/Porthole/security) of this repository and
choose **Report a vulnerability**. That creates a private thread visible only to the
maintainer.

It helps if the report includes:

- the Porthole version (`curl http://localhost:8080/healthz` reports it, and
  `porthole --version` works for the CLI);
- how it is being run (Docker Hub image, `docker compose`, a local `go build`, the CLI);
- what you did and what happened, with the smallest reproduction you can manage;
- what an attacker gains, in your own words — it saves a round trip.

Please strip real credentials from anything you attach.

## What to expect

Porthole is maintained by one person as a side project, so this is a best-effort
process rather than an SLA:

- an acknowledgement within about 7 days;
- an assessment, and a fix or an explanation of why it is out of scope, after that;
- a GitHub Security Advisory published alongside the release that fixes it, crediting
  you unless you would rather stay anonymous.
