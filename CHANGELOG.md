# Changelog

## [0.17.3] (2027-01-02)

### Changed

- Applications and the MCP server use VASTlint **0.18.1** (248 rules, including `VAST-2.0-root-unknown-child`). VS Code README and marketplace copy resynced with the engine catalog.

## CLI 0.20.3 (2027-01-02)

### Changed

- The CLI validates with VASTlint **0.18.1**.

## [0.17.2] (2026-12-29)

### Fixed

- Sync `Cargo.lock` workspace package versions so `--locked` builds succeed in CI, Docker and release workflows.

## CLI 0.20.2 (2026-12-29)

### Fixed

- Sync `Cargo.lock` workspace package versions so `--locked` builds succeed in CI, Docker and release workflows.

## [0.17.1] (2026-12-28)

### Changed

- **`rmcp` 3.16.0 → 3.17.0** (MCP), **`quick-xml` 0.42.0 → 0.43.0** (MCP), **`mimalloc` 0.1.52 → 3.7.3** (CLI/MCP), **`tokio` 1.54.2 → 1.55.0** (CLI/MCP): dependency updates.

## CLI 0.20.1 (2026-12-28)

### Changed

- **`mimalloc` 0.1.52 → 3.7.3**, **`tokio` 1.54.2 → 1.55.0**: dependency updates.

## [0.17.0] (2026-12-21)

### Changed

- The extensions, MCP server and JavaScript packages use VASTlint 0.17.0. The 247 rules include `VAST-4.4-simid-payload` for inline SIMID HTML in Linear and NonLinear creatives.

## CLI 0.20.0 (2026-12-21)

### Changed

- The CLI validates VAST 4.4.1 SIMID payloads with VASTlint 0.17.0. Use `--vast-version 4.4` for the 4.4.1 schema.

## [0.16.10] (2026-12-21)

### Changed

- **`rmcp` 3.13.0 → 3.16.0** (MCP), **`roxmltree` 0.21.2 → 0.21.3** (CLI), **`tokio` 1.54.1 → 1.54.2** (CLI/MCP), **`jsdom` 31.2.0 → 31.3.0** (React tests): dependency updates.

## CLI 0.19.4 (2026-12-21)

### Changed

- **`roxmltree` 0.21.2 → 0.21.3**, **`tokio` 1.54.1 → 1.54.2**: dependency updates.

## [0.16.9] (2026-12-14)

### Changed

- Pin published VASTlint engine **0.16.8 → 0.16.11** across MCP, CLI, extensions, client runtime and examples.
- **`rmcp` 3.12.1 → 3.13.0** (MCP), **`serde` 1.0.229 → 1.0.230**: dependency updates.

## [0.16.8] (2026-12-10)

### Fixed

- **`serde_json` 1.0.154 → 1.0.157** (MCP): address RUSTSEC-2026-0649, RUSTSEC-2026-0655 and RUSTSEC-2026-0659.

## [0.16.7] (2026-12-09)

### Changed

- Pin published VASTlint engine **0.16.7 → 0.16.8** across MCP, CLI, extensions, client runtime and examples.

## CLI 0.19.3 (2026-12-01)

### Fixed

- Explain HTML reports load `player.js` before `report.js` so media URLs are sanitized before DOM `src` assignment.

## [0.16.6] (2026-12-01)

### Fixed

- Sync `Cargo.lock` after release version bumps so locked Docker and release builds succeed.

## CLI 0.19.2 (2026-11-30)

### Changed

- **`base64` 0.22.1 → 0.23.1**, **`clap` 4.6.7 → 4.6.10**, **`roxmltree` 0.20.0 → 0.21.2**: dependency updates.

## [0.16.5] (2026-11-30)

### Changed

- **`rmcp` 3.11.0 → 3.12.0**: dependency update.

## CLI 0.19.1 (2026-11-28)

- The HTML report groups findings by severity and links each rule ID to its documentation on vastlint.org. Each finding shows its message, available XML location, and specification reference.

## CLI 0.19.0 (2026-11-26)

- Follow links beside annotated VAST declarations to relevant reading on vastlint.org. The links contain only public topic names.
- Review the full XML or scroll individual source lines, preview ad behavior in the QA player, and compare declared CTV placement and position with the booking.

## CLI 0.18.0 (2026-11-26)

- Setup asks whether to send usage statistics and full tag XML. Press Enter to enable both or type N to opt out. Tags are used only for research and to improve VASTlint. [CLI data handling](https://vastlint.org/privacy/#cli-telemetry)
- Change the saved choice with `vastlint telemetry off` or `vastlint telemetry on`. Existing usage-only settings continue to cover statistics only.

## CLI 0.17.0 (2026-11-26)

- Run `vastlint explain tag.xml -o report.html` to generate a standalone report with annotated XML, source-linked findings, a partner handoff, and a trafficking review for each ad.
- Preview declared images, video, and audio from their XML rows. Use `--embed-asset URL FILE` to include local media for offline review.

## [0.16.9]

- Move `vastlint-cli` here and pin it, with the other applications, to published VASTlint 0.16.7.
- Publish the CLI from `cli-vX.Y.Z` tags: the crate, release binaries, container image and Homebrew formula.

## [0.16.3]

- Extract the public application source and its development history from `aleksUIX/vastlint`.
- Keep engine, bindings, CLI daemon and gRPC releases in the engine repository.
- Pin tools to published VASTlint 0.16.6 and give application releases independent version tags.
- Preserve Aleksander Sekowski's creator attribution and the existing marketplace identities.
