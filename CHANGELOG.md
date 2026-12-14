# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2026-12-14

Adapted to and verified on `@deepseek-ai/dsh` **0.3.0-rc.2**. The refusal was the compatibility gate, not a changed API: all 13 `@deepseek-ai/dsh-*` peers were still `^0.2.1-rc.2`, which stops below 0.3.0. Every host and client surface the plugin uses (credentials seam and its events, `ctx.shellEnv.register`, storage domain, `cordis.patch.yml` dialect, the `settings.section` slot, `ctx.remote.$mount`, the strict Typert codecs, locale and primitives) was unchanged.

### Changed

- **Compatibility is declared once, as a floor.** `package.json` gains `engines.dsh: ">=0.2.1-rc.2"`. dsh reads `engines.dsh` alone when present and ignores dsh peers, so future releases are no longer refused by a range with an upper bound. `0.2.1-rc.2` is the first release whose credentials events this plugin needs.
- **The dsh peer ranges are floor-only too** (`>=0.2.1-rc.2`), as are `@deepseek-ai/cordis` (`>=4.0.5`), `@deepseek-ai/schemastery` (`>=3.18.2`) and `react` (`>=18.2.0`). They no longer take part in the gate; they stay as metadata for the runtime packages the code touches. `zod` remains an exact dependency at the version the harness ships (`4.6.6`), the way the dsh packages themselves declare it.
- **The credential watch tolerates the seam's event renames.** dsh 0.2 split `credentials/updated` into `credentials/reference-updated` and `credentials/record-updated`. The service now listens to all three names: the reference name keeps its `DSHCM_*` filter, the other two reprime the value cache (a handful of map lookups). A future rename degrades to a redundant refresh instead of a silently stale secret. One regression test pins the record-event path (16 tests total).
- **`ctx.emit()` listener errors are contained.** dsh 0.3 runs every listener and then throws one `AggregateError`. `credential-manager/updated` is emitted after the durable write, so a throwing subscriber would have turned a committed mutation into a rejected one; the emit is now wrapped and reported through `ctx.logger.warn` when available.
- **Prompt section order follows the 0.3 scale.** The built-in tool policy band moved from 110–130 to 1000–3000 (`SECTION_ORDERS`). The credential policy section's default `promptOrder` moves from `116` to `1250`, so it still sits among the tool policies.
- **React 19 build tooling.** The web shell ships React 19.3.1; the `react` peer is opened to `>=18.2.0` (the component uses only `useState`/`useEffect` and a `useSyncExternalStore` shim that delegates to React's own hook when present), while devDependencies move to `react@^19.3.1` and `@types/react@~19.3`. Client code needed no change.
- **Tests follow the 0.3 tool runtime.** `ctx.tools.schemas()` is gone → `ctx.tools.getAll()`; `ctx.tools.execute()` now takes a batch (`calls: [{ type: 'tool-call', id, name, arguments }]`, arguments as a JSON string) and answers one `ToolCallResult` per call; `system-prompt` now injects `sessionProjections` and `ctx.tools` needs a root registry, so the tool test mounts `@deepseek-ai/dsh-tool-registry-native` and stubs `sessionProjections`. `@deepseek-ai/dsh-llm/brand` is no longer exported → `ToolCallId` comes from the package's main entry.

### Internal

- `tsdown.config.ts` comments describe the 0.3 shared client baseline (shell static table + `immediately` client rows' ids and `provides` maps). `zod` stays inlined in the browser bundle on purpose: the browser half then does not depend on which zod the shell serves.
- Rebuilt against the npm-published `0.3.0-rc.2` packages (`cordis 4.2.0`, `schemastery 3.20.0`, `zod 4.6.6`).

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
