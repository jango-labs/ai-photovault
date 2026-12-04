# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [1.0.0] — Stable

- First stable release. No functional changes since 1.0.0-rc.2.
- Security scan: the private word list is read from a repository secret, and hits are reported by position only so logs cannot reveal it.
- README: how AI is used, development approach, related projects, maturity.
- Declared package versions aligned with the release version; grouped dependency updates; Docker base image stays on Node 24 LTS.
- Repository rulesets: pull requests and passing CI + security checks are required on `main`; release tags are protected.

## [1.0.0-rc.2]

### Fixed
- Docker: the worker no longer reports "unhealthy" (it serves no HTTP, so the web health check was removed for that service).
- CI: PostgreSQL 17 client tools for the backup step; explicit port assertions for the Docker job; the history secret scan ignores GitHub's own system addresses.

### Verified
- GitHub Actions on Ubuntu: full test suites, native clean install with backup/restore, Docker Compose stack, CodeQL, dependency audit, secret scan.

## [1.0.0-rc.1]

First public release candidate, extracted from a private production application.

### Added
- Library, filters and metadata (EXIF), duplicate and version review, offline map, collections.
- Natural-language search (full-text + semantic, reciprocal-rank fusion), find-similar by visual fingerprint, AI Curator with reasons.
- Optional local AI via Ollama (vision descriptions, `nomic-embed-text` embeddings); measured analysis needs no AI service.
- Docker Compose stack (db, one-shot bootstrap, app, worker, optional ollama profile), setup scripts for macOS/Linux/Windows, backup/restore scripts, install validator, synthetic demo library.
- Mandatory TOTP two-factor sign-in, row-level security with five database roles, host allow-list, CSRF protection.

### Changed (relative to the private application)
- Secrets come from environment variables or `*_FILE` instead of the macOS Keychain.
- No dependency on launchd, a NAS, volume UUIDs or a VPN; all paths and ports are configurable and default to loopback.
- Place-name lookup is off by default; import folders must be approved.

### Not included
- Production data, photographs, account records, hosted AI wiring, real Instagram publishing.
