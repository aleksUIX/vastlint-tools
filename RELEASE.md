# Release the tools from their own repository.

Created by Aleksander Sekowski.

## Keep engine and application versions separate.

`core-version.txt` pins the published engine used by the applications. The same exact version appears in the Rust CLI and MCP dependencies and the npm dependencies of the extensions, client runtime and examples. Run `npm run check:core` after updating these pins and regenerate the affected Cargo and npm lockfiles.

Tools tags use `vMAJOR.MINOR.PATCH`. The release workflow stamps the application and MCP package versions without changing their engine dependency. Client and React packages receive the tools version. React depends on the corresponding client release.

## Verify a release before tagging it.

Run the Rust tests, formatting and Clippy checks, the frontend typecheck and tests, publication recovery tests (`npm run test:release`), the MCP protocol smoke tests, both extension builds and tests, and all example builds. CI and release workflows retain these checks.

Release builds consume published VASTlint packages. They do not build an engine from a private or sibling checkout.

## Configure publishing in this repository.

To publish a single version to all tool registries, set the repository variable `TOOLS_PUBLISH_TAG` to the exact tag, such as `v0.16.3`, before pushing that tag. A manual retry must select the same tag as its workflow ref and tag input. A later version needs its own authorization. The `production` environment requires approval from `aleksUIX` for initial, minor and major releases. Patch releases use the `patch` environment.

The repository holds the publisher credentials for the existing listings. For ongoing publication to individual destinations, the workflow also supports these repository variables:

- `ENABLE_NPM_PUBLISH=true`: publish `vastlint-client` and `vastlint-react`. Configure npm trusted publishing for this repository and `release.yml`, or provide `NPM_TOKEN`.
- `ENABLE_VSCODE_PUBLISH=true`: configure `VSCE_PAT` and `OVSX_TOKEN` for the existing publisher and Open VSX account.
- `ENABLE_CHROME_PUBLISH=true`: configure `CHROME_EXTENSION_ID`, `CHROME_CLIENT_ID`, `CHROME_CLIENT_SECRET` and `CHROME_REFRESH_TOKEN`. Retain the existing extension ID.
- `ENABLE_MCP_REGISTRY_PUBLISH=true`: GitHub OIDC publishes under the existing `io.github.aleksUIX/vastlint` namespace. The owner namespace stays unchanged; new binary URLs point to this repository.
- `ENABLE_SMITHERY_PUBLISH=true`: maintain the existing `aleksander/vastlint` Smithery listing. The release job checks the public listing and refreshes it through the CLI before October 31, 2026, using `SMITHERY_API_KEY`. Smithery's name is separate from the MCP Registry name `io.github.aleksUIX/vastlint`.

Smithery [retires its proxy, API, API keys and CLI on October 31, 2026](https://smithery.ai/future), while keeping its public directory. The Smithery release job skips CLI publication from that date and continues checking the listing. Clients connect directly to `https://vastlint.org/mcp`. Keep the existing listing and its verification; do not create a second server. The current listing metadata is recorded in `docs/smithery-listing.json`.

The standalone Chrome workflow builds without publishing on pushes and pull requests. Its manual `publish` input remains available after credentials are configured.

Preserve the prior release approval policy: patch releases use the `patch` environment; initial, minor and major releases use `production`. Configure the appropriate environment protection before enabling publishing.

## Build artifacts before publishing them.

The MCP manifest in `crates/vastlint-mcp/server.json` is a template. Its archive coordinates refer to a previously published binary. The release workflow stamps the version, download URL and checksum from the new build before publication.

The release workflow runs MCP protocol checks, builds the four native MCP archives, tests and stages frontend packages, and builds the Chrome archive and VSIX. The release gate precedes publication. GitHub provenance covers the packaged application artifacts. Marketplace publication uses the built extension artifacts.

The engine npm package, the `vastlint-core` crate, the gRPC image, native FFI/NIF artifacts, binding synchronization and engine-to-infrastructure synchronization remain in the engine release workflow. `cli-vX.Y.Z` tags in this repository publish `vastlint-cli`, the CLI binaries, `aleksuix/vastlint` and the Homebrew formula. That workflow reads `ENABLE_CRATES_PUBLISH`, `ENABLE_DOCKER_PUBLISH` and `ENABLE_HOMEBREW_TAP_SYNC`, and it needs `CARGO_REGISTRY_TOKEN`, `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `VASTLINT_HOMEBREW_TAP_DEPLOY_KEY` and `BOT_GPG_KEY` in this repository.

A tools contribution can be agreed separately in the future. Keeping this repository public does not transfer its publisher accounts or assign ownership of the tools to another organization.

Keep the versions in `.claude-plugin/plugin.json`, `plugin.json` and `gemini-extension.json` aligned with the intended tools version before tagging. Historical binaries remain available in the engine repository releases; the first tools release creates the new download location.
