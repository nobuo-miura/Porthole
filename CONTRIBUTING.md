# Contributing to Porthole

[English](CONTRIBUTING.md) | [日本語](CONTRIBUTING.ja.md)

Thanks for taking an interest. Porthole is a small, focused tool, and the bar for
changes is "does this help someone debug a connection faster".

## Before you start

- **Found a bug?** Open an issue with the bug report form. The version and the exact
  check you ran matter more than anything else.
- **Want a new protocol or feature?** Open an issue first. Some things are deliberately
  out of scope (see below), and it is better to find that out before you write code.
- **Found a security problem?** Do not open an issue. See [SECURITY.md](SECURITY.md).

### Out of scope

Porthole has no authentication and connects to whatever it is told to. That is
intentional, and it rules out a few directions: user accounts, persistent storage of
check results, scheduled or continuous monitoring, and alerting. If you need those,
you need a monitoring system, not Porthole.

## Setting up

You need Go to run the app. [go.mod](go.mod) specifies the required version, which CI
reads through `go-version-file`. Some checks also need these tools:

| Tool | Needed for |
|------|------------|
| [golangci-lint](https://golangci-lint.run/docs/welcome/install/local/) | `make lint` |
| Node (via `npx`) | `make tailwind`, only if you touch the UI |
| Docker | `make docker-build`, `make docker-up` |

```bash
git clone https://github.com/nobuo-miura/Porthole.git
cd Porthole
make run          # http://localhost:8080
```

## The checks you have to pass

```bash
make check        # the Go-side CI gates: gofmt, go mod tidy, build, vet, lint, tests
make check-all    # the above plus the Tailwind CSS freshness check (needs Node)
make vulncheck    # known vulnerabilities in the dependency tree
```

`make check-all` runs the Go and CSS checks from CI locally. CI also builds and
smoke-tests the Docker image and runs the vulnerability scan.

`make fmt` rewrites files; `make fmt-check` only reports. `check` uses the latter, so
it fails on unformatted code instead of quietly fixing it.

## Project layout

```
main.go                    HTTP server, environment configuration
cli.go                     the `porthole check` subcommand
internal/api/              HTTP handlers, request validation, history
internal/checker/          one file per protocol, plus the shared TLS/DSN helpers
web/                       index.html, app.js, and the generated tailwind.css
tailwind/                  Tailwind config and the custom CSS that feeds it
docker/                    Dockerfile
deploy/ecs/                example ECS task definitions
```

## Adding a protocol checker

1. Add `internal/checker/<protocol>.go` with a type implementing `Checker`:

   ```go
   type FooChecker struct{}

   func (c *FooChecker) Check(ctx context.Context, req CheckRequest) CheckResult
   ```

2. Register it in the map in [internal/checker/registry.go](internal/checker/registry.go).
   Add aliases there too if the protocol is known by more than one name, the way
   `mysql` and `mariadb` share a checker.
3. **Honor `req.SSLMode`.** Use `resolveSSLMode` and `tlsConfigForMode` from
   [internal/checker/checker.go](internal/checker/checker.go) rather than building a
   `tls.Config` by hand, declare which modes the protocol supports, and return an error
   for the rest instead of silently connecting in plaintext. If the request carries a
   `uri`, check it with `checkSSLModeAgainstURI` so the URI cannot contradict
   `ssl_mode`. This is the part most likely to be sent back for changes.
4. **Build the DSN or URI in its own function**, the way `pgDSN`, `mysqlDSN`,
   `sqlServerDSN` and `amqpURI` do, and give it table-driven tests like the ones in
   [internal/checker/dsn_test.go](internal/checker/dsn_test.go). Escape values according to
   the connection string format. Use `net/url` for URLs and the driver's DSN API where
   available. Use `req.Addr` to construct `host:port` values with bracketed IPv6 addresses.
5. **Return the right `Outcome`.** `OutcomeOK` needs positive evidence of reachability.
   If you cannot tell the difference between "open" and "filtered" — as with UDP — use
   `OutcomeIndeterminate`, not `OutcomeOK`.
6. **Never put a password into `Detail` or `Error`.** Those are shown in the UI and kept
   in the history.
7. Add tests next to the file. The existing tests use local listeners and fakes rather
   than real servers; please keep it that way, since CI has no databases.
8. Update the feature list and the `type` table in **both** `README.ja.md` and
   `README.md`.

## Frontend CSS

The generated `web/tailwind.css` is committed, so that `go build` and the Docker build
need no Node and the UI renders in a private subnet with no outbound access. If you edit
`tailwind/input.css` or any markup under `web/`, run `make tailwind` and commit the
regenerated file — CI fails if it is stale.

Custom CSS lives in [tailwind/input.css](tailwind/input.css) and must stay **before**
`@tailwind utilities`. Reverse the order and utilities like `hidden` lose to component
rules.

## Documentation

`README.ja.md` is the source of truth and `README.md` is its English translation; the
same goes for `CONTRIBUTING` and `SECURITY`. Keep both sides in sync in the same commit.
Japanese prose uses です・ます調.

## Commits and pull requests

- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `ci:`, `deps:`, `docker:`.
- Add a line to the `## [Unreleased]` section of [CHANGELOG.md](CHANGELOG.md) for
  anything a user would notice. Dependency bumps and internal refactors can skip it.
- Keep one pull request to one concern. A protocol checker and a UI redesign are two
  pull requests.
- Do not disable a lint rule, add `//nolint`, skip a test or loosen an assertion to get
  green. If a rule genuinely does not fit, say so in the pull request and we will change
  the rule.

## Releasing

Releases are driven by tags, and only the maintainer cuts them. The `tag-release`
ruleset restricts who may create a tag and requires tags to be signed, so cutting a
release needs a repository role that can bypass it, plus a configured signing key.

1. Move the `## [Unreleased]` entries of [CHANGELOG.md](CHANGELOG.md) under a new
   `## [X.Y.Z] - YYYY-MM-DD` heading, and add the compare link at the bottom of the file.
2. Land the changes on `main` at the release remote and check out that commit.
3. Run `make release VERSION=vX.Y.Z` to create and push a signed tag. It uses the remote
   configured for local `main`, defaulting to `origin`. Set `RELEASE_REMOTE=github` to
   specify a different remote. If the push fails, run the same command from the same commit.

Pushing a `v*.*.*` tag starts the Release workflow. For stable tags (`vX.Y.Z`) on
`main`, it builds the `linux/amd64` and `linux/arm64` image once, pushes it to **both**
`ghcr.io/nobuo-miura/porthole` and `nobuomiura/porthole`, attaches provenance and an SBOM,
and checks that GHCR allows an anonymous pull before publishing the GitHub Release.
The release notes use the matching CHANGELOG section or fall back to GitHub-generated notes.

### If the anonymous GHCR pull fails

A package that a workflow publishes with `GITHUB_TOKEN` is linked to this repository and
inherits its visibility, so while the repository is public the GHCR package is public from
its first push and the check passes on its own.

It can still fail — if the repository is made private, or if someone changes the package's
visibility by hand. The images are already pushed at that point; only the GitHub Release is
missing. Set the package visibility back to **public** in GHCR, then select **Re-run failed
jobs** in Actions.

## License

Porthole is MIT licensed. By contributing you agree that your contribution is released
under the same license.
