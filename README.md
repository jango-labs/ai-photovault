# AI PhotoVault

An open-source, **private, self-hosted** photography library with semantic image search, intelligent curation and photographer-focused workflows. It runs on your own computer, reads your exported photographs **read-only**, and keeps everything (including any AI processing) local unless you explicitly decide otherwise.

> **In daily use** by its author · **public release 1.0.0 (stable)** · see [Maturity](#maturity) for platforms and validation.

## Maturity

| Aspect | Assessment |
|---|---|
| **Operational maturity** | **Operational, in daily use.** The API, worker and PostgreSQL run continuously on the author's Mac (uninterrupted since 2026-11-12 at assessment), with scheduled database and configuration backups and restore drills. |
| **Public edition** | **Full application** with a generated sample library (no real photographs). |
| **Public release** | **1.0.0, stable** (after 1.0.0-rc.1 and rc.2). |
| **Supported platforms** | macOS with native PostgreSQL 17 + pgvector (verified; operational platform) and Linux (Docker Compose stack and native install, verified in CI). Windows: scripts are provided but not verified, so Windows is not supported in 1.0.0. |
| **Validation** | 2026-12-04, fresh clone on macOS: `npm ci`, lint, type-check, 530/530 unit and web tests. CI on every pull request: database tests against PostgreSQL 17 + pgvector, and the full Docker Compose stack. |
| **Known limits** | Single owner. Hosted AI adapters exist in the source but are not wired in. |

Operational maturity describes the author's own installation; public release maturity describes this repository.

## See it

*All screenshots use the built-in sample library: 36 generated pictures, no real photographs.*

![The library: a fast gallery with ratings, filters and sorting](docs/images/library.png)

| | |
|---|---|
| ![AI Curator explaining why each photograph was picked](docs/images/curator.png)<br>**AI Curator**: a ranked selection with plain-language reasons (your ratings, measured sharpness and exposure, series suppression). It only advises; it never edits or publishes. | ![Offline world map of geotagged photographs](docs/images/map.png)<br>**Map**: geotagged photographs on a bundled offline map; no map server is contacted. |
| ![Photo detail with metadata, rating and similar-photo search](docs/images/photo-detail.png)<br>**Photo detail**: EXIF, IPTC, rating, “Find similar photographs”. | ![Search results](docs/images/search.png)<br>**Search**: natural-language search that says honestly how it matched. Add Ollama for meaning-based matching. |

## What it does

| Area | What you get |
|---|---|
| **Library** | Fast gallery over a folder of exported JPEG images (up to 8 folders deep); EXIF camera, lens, focal length, aperture, ISO, shutter, capture date and GPS; filters by year, month, folder, camera and lens; photo detail view with metadata. |
| **Find anything** | Natural-language search (“mountain mist”, “calm blue evening”) that fuses full-text and meaning-based search; **find similar** from any photograph using a measured 256-dimension visual fingerprint. |
| **AI Curator** | Picks a ranked selection for a purpose (portfolio, social, print…) with plain-language reasons, series suppression (no five near-identical frames) and quality scoring from measured sharpness, exposure and colour. |
| **Duplicates & versions** | Exact duplicates by SHA-256, near-duplicates by perceptual fingerprint, and a review queue for versions of the same shot. |
| **Map & collections** | Offline world map of geotagged photographs (no tile server), curated collections. |
| **Local AI (optional)** | Image descriptions and meaning-based search through [Ollama](https://ollama.com) running on **your** machine. Without it the app still works: measured analysis, full-text search and visual similarity need no AI service. |
| **Privacy by construction** | Originals are never modified. A folder is read only after you approve it. The web app listens on `127.0.0.1` only. Mandatory two-factor sign-in. No telemetry. Place-name lookup, hosted AI and Instagram are **off** unless you configure them. |

## Quick start (Docker — recommended)

Requires Docker Desktop (Windows/macOS) or Docker Engine + Compose (Linux), and [Node.js 24+](https://nodejs.org) only for the one-line setup script (or use the Node-free scripts in [docs/INSTALL.md](docs/INSTALL.md)).

```bash
git clone https://github.com/jango-labs/ai-photovault.git
cd ai-photovault
npm run setup:env                 # creates .env with random secrets; to choose your folder: npm run setup:env -- --photos "/path/to/your/exports"
docker compose up -d --build      # database + app + worker, bound to 127.0.0.1:8480
docker compose exec app node app/server/dist/cli/user.js create --email you@example.com
```

Open <http://127.0.0.1:8480>, sign in, and enrol an authenticator app when asked.

**Try it with sample data first** (36 generated pictures, no real photographs needed):

```bash
docker compose exec app node app/server/dist/cli/seed-demo.js --email you@example.com
```

Full instructions for Windows, macOS and Linux, native (no Docker) installs, backup/restore, upgrade and uninstall: **[docs/INSTALL.md](docs/INSTALL.md)**.

## Adding local AI (optional)

```bash
docker compose --profile ollama up -d
docker compose exec ollama ollama pull gemma3:4b          # image descriptions
docker compose exec ollama ollama pull nomic-embed-text   # meaning-based search
```

Photographs are only ever sent to Ollama on this computer or to a host you list in `PHOTOVAULT_OLLAMA_ALLOWED_HOSTS`. See [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

## Documentation

- [Installation](docs/INSTALL.md) · [Configuration](docs/CONFIGURATION.md) · [Architecture](docs/ARCHITECTURE.md)
- [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## Known limitations

- **Verified**: macOS with native PostgreSQL 17 + pgvector + Node 24 (full automated suite, end-to-end clean install, real Ollama embeddings); and on every push in GitHub Actions on Ubuntu: lint, typecheck, unit/web/database tests, the native clean install with backup and restore, and the Docker Compose stack (builds, becomes healthy, answers on `127.0.0.1` only, database not published).
- **Not yet verified**: Windows (setup script and Docker Desktop paths), Docker on macOS, and Ollama *vision* descriptions on a clean machine. Please report problems.
- **Hosted AI providers** (cloud vision APIs) have adapters in the source but are intentionally **not wired in**; nothing is sent to a cloud service.
- **Instagram**: history can be read if you configure your own Meta app; publishing is a **mock** in this build.
- **Two-factor sign-in is mandatory** (single-owner library; there is no public sign-up).
- AI description prompts are tuned for **landscape and wildlife photography**; other genres work but descriptions may be less precise.
- **JPEG only**: the importer reads `.jpg`/`.jpeg` exports. RAW, PNG, TIFF and HEIC files are skipped (and reported as skipped); export JPEGs first.

## How AI is used

| Concern | Approach |
|---|---|
| Where AI is used | Optional image descriptions and meaning-based (embedding) search through Ollama |
| Where deterministic code is used | Import, EXIF/IPTC parsing, SHA-256 and perceptual duplicate detection, measured sharpness/exposure/colour, the 256-dimension visual fingerprint, curator ranking and series suppression |
| Local vs cloud | Local by default; photographs go only to Ollama on this computer or to hosts you explicitly allow. Hosted AI adapters exist in the source but are not wired in |
| Human control | The AI Curator only advises; it never edits, deletes or publishes |

## Development approach

I defined the product — a private, read-only photography library with honest search and curation — set its privacy rules, made the architecture decisions and tested it against my own photography workflow. The code was produced through **AI-assisted development** (Anthropic's Claude Code) under my direction and review, with automated tests and CI on every push.

## Related projects

Part of [Jango Labs](https://github.com/jango-labs).

## Development

```bash
npm ci
npm run check          # lint + typecheck + unit/web tests
npm run test:db        # database tests; needs PostgreSQL + pgvector (see CONTRIBUTING.md)
```

## License

[MIT](LICENSE). Bundled third-party software is listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The sample images are generated by this project's own script and are dedicated to the public domain (CC0).
