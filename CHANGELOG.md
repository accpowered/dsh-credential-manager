# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-10-22

Adapted to and verified on `@deepseek-ai/dsh` **0.2.1-rc.2** (vanilla upstream, no core patches). The peer range `^0.2.1-rc.2` covers the 0.2.1 stable release as well.

### Fixed

- **A rotated credential now reaches the very next shell execution.** dsh 0.2.x split the single `credentials/updated` cordis event into `credentials/reference-updated` (references) and `credentials/record-updated` (records). The service still listened for the removed event, so an external value change — Settings → Models, a hot-reloaded `.credentials.yaml`, another session — never refreshed the in-memory cache behind the synchronous `shellEnv` resolver, and commands silently kept using the rotated-away value. The listener now subscribes to `credentials/reference-updated` (still filtered to this plugin's `DSHCM_*` references), and a regression test pins the external-rotation path.
- Removed the hand-maintained `credentials/updated` Cordis event declaration from the published `./types` surface. dsh 0.2.x `@deepseek-ai/dsh-credentials` exports that declaration itself (main entry and the public `./types` subpath); the local stale mirror is exactly what had hidden the event-name drift from the compiler.

### Changed

- Compatibility-gate peers: every `@deepseek-ai/dsh-*` peer is now `^0.2.1-rc.2` (`>=0.2.1-rc.2 <0.3.0`), and `@deepseek-ai/cordis` moves to `^4.0.5`. `zod` stays pinned at `4.4.3` to match the harness. dsh 0.1.x no longer satisfies the peer set — deliberate, because the event rename above is not backward compatible.
- Build-time type resolution against the npm-published 0.2.1-rc.2 packages: added `@deepseek-ai/dsh-client-store` and `@deepseek-ai/dsh-client-ui-dockkit` devDependencies (the frozen browser module table still exposes those ids; without the packages the slot types degrade to `any`), and moved the hand-maintained Typert Remote contribution's codecs from 0.1.x's `schema` field to 0.2.x's lazy `create()` factory. The browser bundle's externals are unchanged — they still match the shell's frozen module table exactly.
- Development installs are self-contained: devDependencies resolve from the npm registry (`@deepseek-ai/*` pinned to `0.2.1-rc.2`, `cordis` `4.0.5`, `schemastery` `3.18.5`) instead of `link:` paths into a harness checkout, and `autoInstallPeers` is on so `pnpm install` also brings the test-time peer graph. Consumers are unaffected — a profile resolves peers from the running dsh installation.
- `pnpm clean` is cross-platform now (`node -e` instead of `rm -rf`), so `pnpm build` works on Windows.
- Release shape: `lib/` is built before publishing and shipped in the package (`prepare` still builds for git installs), so installing from npm needs no `allowBuilds` permission and no install-time build.

### Added

- Regression test: an external `credentials/reference-updated` event must refresh the synchronous shell-env cache (fails on the 0.1.1 listener; 15 tests total).

## [0.1.1] - 2026-09-19

Adapted to and verified on `@deepseek-ai/dsh` 0.1.5-rc.2 (vanilla upstream, no core patches).

### Changed

- `Context.remote` is now declared as `ClientRemote` from `@deepseek-ai/dsh-api-gateway/client`; the previous broader `TypertClientRemote` declaration collides with the upstream augmentation (TS2717).
- `@deepseek-ai/dsh-client-runtime` was removed upstream: the store engine moved to `@deepseek-ai/dsh-client-store` and the `slots` service to `@deepseek-ai/dsh-client-ui-renderer`. The browser build's frozen module table (`tsdown.config.ts`) now mirrors the new `PLATFORM_MODULES` (adds `dsh-client-store` and `dsh-client-ui-dockkit`; drops `dsh-client-web-react`, `ui-attachment` and `schema-form`).
- The client bundle vendors its own `bindSnapshotSelector` (uSES) instead of importing `@deepseek-ai/dsh-client-web-react`: `dsh-client-ui-renderer` does not re-export it publicly and is not part of the shell's frozen module table, so it can only be inlined.
- Peer dependency ranges moved to `^0.1.5-rc.2`, `@deepseek-ai/cordis` to `^4.0.2`, `@deepseek-ai/schemastery` to `^3.18.2`; `@deepseek-ai/dsh-api-gateway` was added as an optional peer. `zod` is pinned to `4.4.3` to match the harness and avoid duplicate schema type conflicts.

### Fixed

- Tests follow the `CallId` → `ToolCallId` rename in `@deepseek-ai/dsh-llm`.

## [0.1.0] - 2026-08-18

Initial public release.

### Added

- Named credential manager as a standalone DSH bundle plugin, merging three pieces into a single package:
  - `credential-manager` host service plugin: metadata sidecar (storage domain), secret values behind the `ctx.credentials` seam, `DSH_CM_*` shell-env injection resolved per execution.
  - `tool-credential-manager` host tools plugin: model-facing tools `credential_list` / `credential_create` / `credential_read` / `credential_update_note` plus a system-prompt policy section.
  - Settings → Credentials web client plugin (`dsh.client`): the page where secret values are entered and managed, talking to the host over a self-mounted Typert Remote namespace.
- No harness source modifications; installs via bundle patch (`cordis.patch.yml`) on the vanilla upstream harness.
- 14 unit tests (vitest).
