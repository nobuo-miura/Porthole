# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `CHANGELOG.md`, `CONTRIBUTING.md` / `CONTRIBUTING.ja.md` and
  `SECURITY.md` / `SECURITY.ja.md`, plus issue forms and a pull request template.
- A `govulncheck` job in CI, and a matching `make vulncheck` target, that reports
  known vulnerabilities in the dependency tree.
- Pushing a stable `vX.Y.Z` tag on `main` now publishes a GitHub Release once the
  GHCR image can be pulled anonymously. The release notes use the matching section
  of this file, with a fallback to GitHub's generated notes.
- **Images are now published to the GitHub Container Registry** as
  `ghcr.io/nobuo-miura/porthole`, alongside the existing `nobuomiura/porthole` on Docker
  Hub. Both come from the same build. Prefer GHCR for pulls from inside a VPC: anonymous
  Docker Hub pulls are rate limited per source IP, which a whole private subnet shares
  through its NAT gateway. The ECS task definitions and `docker-compose.yml` now point at
  GHCR.
- Released images carry a max-mode provenance attestation and an SBOM, and the GHCR copy
  additionally carries a signed build provenance attestation.

### Changed

- Local Docker examples and the Compose configuration bind the HTTP port to `127.0.0.1`.
- A failure of the GitHub Actions build cache (HTTP 504 and friends) no longer fails
  the Docker job. The cache only exists to make builds faster.
- Dependency updates picked up from Dependabot: `go-redis/v9`, `mongo-driver/v2`,
  `amqp091-go`, `go-mssqldb`, `lib/pq`, `go-sql-driver/mysql`, and the builder base
  image (`golang:1.26-alpine` to `golang:1.27-alpine`).

## [1.0.1] - 2026-07-30

### Added

- **CLI (`porthole check`)** — run a connection check without the web UI and exit with
  a status code, which makes it usable from CI/CD pipelines and from a shell such as
  ECS Exec.
- **`outcome` field** — `ok`, `failed` or `indeterminate`, so a silent UDP port is no
  longer reported as a success. The old `success` field is kept for compatibility.
- **CI pipeline** — GitHub Actions running build, `go vet`, race-enabled tests with
  coverage, `golangci-lint`, a Tailwind CSS freshness check, and a Docker image build
  plus `/healthz` smoke test.
- **Dependabot** — weekly updates for Go modules, GitHub Actions and the Docker base
  image.
- **`Makefile` targets** mirroring the CI gates (`make check`, `make check-all`), so
  the same checks can be run locally.

### Changed

- **`ssl_mode` handling** — strict validation per protocol. A connection no longer
  silently downgrades to plaintext, and `verify-ca` / `verify-full` now actually
  verify.
- **DSN/URI construction** — credentials are escaped and IPv6 addresses are bracketed
  across every protocol, which rules out injection and malformed connection strings.
- **Elasticsearch check** — the cluster health document itself is validated, so a proxy
  or an authentication portal answering with `200 OK` is no longer a false positive.
- **Frontend CSS** — moved from inline styles to a Tailwind CLI build. The generated
  `web/tailwind.css` is committed, so neither `go build` nor the Docker build needs
  Node.
- **README** — split into `README.md` (English) and `README.ja.md` (Japanese), with
  sections on CLI usage, AWS deployment, configuration, SSL modes and the development
  workflow.

## [1.0.0] - 2026-03-21

### Added

- First release. A web UI and HTTP API for checking TCP and UDP reachability and for
  authenticating against MySQL/MariaDB, PostgreSQL, SQL Server, MongoDB, Redis,
  Elasticsearch, RabbitMQ and SMTP.
- Batch mode for checking a list of `host:port` entries concurrently, and an in-memory
  history of recent checks.
- A multi-stage `Dockerfile`, a `docker-compose.yml`, and a release workflow that
  pushes multi-platform images to Docker Hub.

[Unreleased]: https://github.com/nobuo-miura/Porthole/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/nobuo-miura/Porthole/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/nobuo-miura/Porthole/releases/tag/v1.0.0
