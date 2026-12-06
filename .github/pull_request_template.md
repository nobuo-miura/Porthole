## What this changes

<!-- One or two sentences. Why, not just what. -->

## Related issue

<!-- "Closes #123", or "none" for a small fix or a docs change. -->

## Type

- [ ] Bug fix
- [ ] New protocol checker
- [ ] New option or field on an existing check
- [ ] Web UI
- [ ] CLI
- [ ] Documentation
- [ ] CI, build or dependencies

## How you verified it

<!--
What you actually ran, against what. For a protocol checker, say which server and
version you tested against and which ssl_mode values you exercised.
-->

## Checklist

- [ ] `make check-all` passes locally (`make check` if you have no Node)
- [ ] Tests added or updated for the behavior that changed
- [ ] `ssl_mode` is honored, and an unsupported mode errors out instead of connecting in plaintext
- [ ] No credentials end up in `Detail`, `Error` or the logs
- [ ] `README.ja.md` **and** `README.md` updated, if the behavior or the options changed
- [ ] `web/tailwind.css` regenerated with `make tailwind`, if markup or `tailwind/input.css` changed
- [ ] A line added to the `## [Unreleased]` section of `CHANGELOG.md`, if a user would notice this
