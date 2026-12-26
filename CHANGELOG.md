# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`mintplexlabs/anythingllm:1.20.0` moved to `mintplexlabs/anythingllm:1.21.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.12] - 2026-12-25

### Changed

- **`ollama/ollama:0.40.25` moved to `ollama/ollama:0.40.26`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.11] - 2026-12-20

### Changed

- **`ollama/ollama:0.40.24` moved to `ollama/ollama:0.40.25`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.10] - 2026-12-18

### Changed

- **`ollama/ollama:0.40.23` moved to `ollama/ollama:0.40.24`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.9] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:a1e9a176df27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.8] - 2026-12-17

### Changed

- **`ollama/ollama:0.40.22` moved to `ollama/ollama:0.40.23`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.7] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.6] - 2026-12-11

### Changed

- **`ollama/ollama:0.40.21` moved to `ollama/ollama:0.40.22`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.5] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.4] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.3] - 2026-12-06

### Changed

- **`ollama/ollama:0.40.19` moved to `ollama/ollama:0.40.21`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.1.2] - 2026-11-28

### Changed

- **`ollama/ollama:0.40.18` moved to `ollama/ollama:0.40.19`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.1] - 2026-11-25

### Changed

- **`ollama/ollama:0.40.17` moved to `ollama/ollama:0.40.18`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:8301d6f60957…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.0] - 2026-11-22

### Security

- **`/api/utils/metrics` is off.** It answers anyone, signed in or not, with the version, the user mode (single or multi) and the disk usage: a version is what someone needs to pick an exploit. 1.20.0 added `DISABLE_METRICS_ENDPOINT`, and the compose file now sets it from `ANYTHINGLLM_DISABLE_METRICS_ENDPOINT`, default `true`, so the endpoint answers 404. CI requires that 404 through Traefik. The cost is the version line in the settings sidebar, which reads it; `ANYTHINGLLM_DISABLE_METRICS_ENDPOINT=false` in `.env` brings both back.

### Changed

- **AnythingLLM 1.19.0 → 1.20.0** (`mintplexlabs/anythingllm:1.20.0`). Read by hand: the [v1.20.0 release notes](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.20.0). The triage's review found none, because it looked under the image's name, `mintplexlabs/anythingllm`, instead of the source repository, `Mintplex-Labs/anything-llm`. What the release means here:
  - Node 18 → 24 LTS inside the image. The image's user, entrypoint, health check and ports are the same as 1.19.0's.
  - LanceDB 0.30.0, the vector store this stack keeps on its storage volume. To check that it reads what 1.19.0 wrote, the upgrade drill now embeds a document on the previous release first, with an API key made there. After the upgrade, the same workspace and the same key must find that document's phrase (`tests/e2e-vectors-survive.sh`). The volume then holds the embedder's model before the first backup, so the data archive takes longer, and the CI backup check now waits for that cycle's data archive instead of reading the log as soon as the database copy is done ([run 44983797659](https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/actions/runs/44983797659) checked two seconds too early).
  - Access fixes this stack gets with the image: embed history routes now honour the embed's enabled, allowlist and session checks; browser-extension API keys stop working once their owner is no longer an admin or manager; user and workspace access is checked again when an agent invocation connects; generated pages carry frame protection; document folder names and moves can no longer nest paths.
  - Also new: the browser extension's chat sidebar (full use needs a 1.20.0 server), a rebuilt PowerPoint agent tool, editable email approval cards for the Gmail and Outlook tools, MCP identity forwarding and per-server timeouts, and `/v1/mcp-servers` developer API endpoints.

## [1.0.18] - 2026-11-21

### Changed

- **`ollama/ollama:0.40.16` moved to `ollama/ollama:0.40.17`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.17] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.16] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.15] - 2026-11-10

### Changed

- **`ollama/ollama:0.40.15` moved to `ollama/ollama:0.40.16`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.0.14] - 2026-11-06

### Changed

- **`ollama/ollama:0.40.14` moved to `ollama/ollama:0.40.15`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.13] - 2026-11-04

### Changed

- **`ollama/ollama:0.40.13` moved to `ollama/ollama:0.40.14`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.12] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.11] - 2026-10-29

### Changed

- **`ollama/ollama:0.40.12` moved to `ollama/ollama:0.40.13`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.10] - 2026-10-28

### Changed

- **`ollama/ollama:0.40.11` moved to `ollama/ollama:0.40.12`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.9] - 2026-10-27

### Changed

- **`mintplexlabs/anythingllm:1.18.0` moved to `mintplexlabs/anythingllm:1.19.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.8] - 2026-10-25

### Changed

- **`ollama/ollama:0.40.10` moved to `ollama/ollama:0.40.11`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.7] - 2026-10-24

### Changed

- **`ollama/ollama:0.40.9` moved to `ollama/ollama:0.40.10`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.6] - 2026-10-23

### Changed

- **`ollama/ollama:0.40.8` moved to `ollama/ollama:0.40.9`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.5] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.4] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.3] - 2026-10-22

### Changed

- **`ollama/ollama:0.40.7` moved to `ollama/ollama:0.40.8`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.2] - 2026-10-21

### Changed

- **`ollama/ollama:0.40.6` moved to `ollama/ollama:0.40.7`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.1] - 2026-10-20

### Changed

- **The README links AnythingLLM's own documentation** for the password default (Security and Access) and API keys (API Access & Keys), so the password requirement reads as what it is: a documented default made safe, not a flaw found around the documentation.

### Fixed

- **The data archive is read back before it is called a backup.** The loop renamed the `.partial` archive after `gzip -t`, which tests the compression and nothing inside it: a tar stream tar cannot read, compressed without error, passes. It now lists the whole archive with `tar -tzf` first, and one that does not list is kept as `.failed`. The fleet's conformance rule asks for this read-back and had not been reading this repository's backup loop at all: it did not recognise `tar -C … -zcpf`.
- **What a restore sets aside stays inside the volume.** Here that is `tmp`. Moved through the backups container's `/tmp`, each kept path was copied into the container's own layer and out again; inside the volume a move is a rename and nothing is copied, however large the kept paths are.

## [1.0.0] - 2026-10-19

### Added

- **AnythingLLM behind Traefik, answering from your documents on your own host.** `mintplexlabs/anythingllm` 1.18.0, Ollama 0.40.6 and Traefik 3.7, pinned by digest. Ollama is the model (default `llama3.2:3b`), AnythingLLM's built-in embedder makes the vectors and LanceDB on the storage volume searches them.
- **A password the stack cannot start without.** `ANYTHINGLLM_PASSWORD` and `ANYTHINGLLM_JWT_SECRET` are required. Measured on 1.18.0 with neither set, a request with no credentials at all is handed a working API key.
- **Ollama on an internal network only.** Its API has no authentication; nothing publishes it, and CI fails if anything answers on the host's port 11434.
- **AnythingLLM with every Linux capability dropped, `SYS_ADMIN` included**, where its own Docker guide adds `SYS_ADMIN` for the Chromium that reads web links. Measured without it: Chromium does not start, AnythingLLM falls back to a plain fetch, a static page is imported in full and a page built by JavaScript comes back empty. The README says how to add it back on purpose.
- **Backups of the whole instance**: a consistent online copy of the SQLite database and an archive of the storage volume (the LanceDB vector store, the documents, the embedder's model, the signing keys), with `anythingllm-restore-data.sh` clearing the volume before it unpacks, so a workspace made after the backup does not survive the restore.
- **`tests/e2e-rag.sh`**, through Traefik: no API key and no workspace list without the password, a wrong password refused, a document embedded and found by a vector search for a phrase only it holds, and a question about it answered by the model with that document as the source.
- **`tests/e2e-backup-restore.sh`**: a backup set produced and valid, a failed cycle detected, and a restore after which the post-backup workspace is gone, the RAG workspace and its vectors are back, and the API key from the restored database works.
- **`update.sh`**: moves between release tags, refuses to cross a major version unattended, refuses to run over local changes, names any new required variable before anything has moved.

[Unreleased]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.12...HEAD
[1.1.12]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.11...v1.1.12
[1.1.11]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.10...v1.1.11
[1.1.10]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.9...v1.1.10
[1.1.9]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.18...v1.1.0
[1.0.18]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.17...v1.0.18
[1.0.17]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.16...v1.0.17
[1.0.16]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.15...v1.0.16
[1.0.15]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.14...v1.0.15
[1.0.14]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.13...v1.0.14
[1.0.13]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.12...v1.0.13
[1.0.12]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.11...v1.0.12
[1.0.11]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.10...v1.0.11
[1.0.10]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.9...v1.0.10
[1.0.9]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/heyvaldemar/anythingllm-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
