---
type: Quickstart
title: Atrium Capture Codebase Overview
description: Entry point for Atrium Capture, a browser-first workflow recorder and native macOS companion that create reviewed visual guides for Atrium. Maps the repository, routes change intents to wiki pages and focused tests, lists core privacy invariants, and gives narrow validation commands that match package.json.
tags: [quickstart, capture, browser-extension, macos, privacy, atrium, routing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:15:03.646Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-b8cb6ae66e8d1abd613d9322
    resource: repo://apps/browser-extension/public/managed-storage-schema.json
  - id: openwiki-source-abb5604ed7c0da90d7254b8f
    resource: repo://apps/browser-extension/src/managed-policy.ts
  - id: openwiki-source-5b52143165c1e632d0a4f71a
    resource: repo://apps/macos/NativeMessaging/org.psd401.atrium_capture.json.in
  - id: openwiki-source-ba6e3ca6eafa68058e0f65b6
    resource: repo://apps/macos/Sources/AtriumCaptureNativeHost/AtriumCaptureNativeHost.swift
  - id: openwiki-source-01de51d1cb9b304bbf2566a6
    resource: repo://docs/adr/0002-flattening-and-raw-retention.md
  - id: openwiki-source-9d8b1efc2f674b5f3ac2c35b
    resource: repo://docs/adr/0003-durable-atrium-publication.md
  - id: openwiki-source-24808a6239319bd5d2b84738
    resource: repo://docs/adr/0004-native-runtime-and-overlay-boundaries.md
  - id: openwiki-source-966ef25ceec7b0034992f16e
    resource: repo://docs/adr/0009-chrome-web-store-authoritative-identity.md
  - id: openwiki-source-74e144a177176f7b8ccf07df
    resource: repo://docs/browser-v1-release.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-74a34784cdbf6148f2c2e191
    resource: repo://packages/atrium-client/src/index.ts
  - id: openwiki-source-5c9b2c8ec011044986ec6e42
    resource: repo://packages/capture-core/src/index.ts
  - id: openwiki-source-0377b731e943d73b57792e39
    resource: repo://packages/fx-runner-disabled/README.md
  - id: openwiki-source-d2a2f6b1f23a4dfe7240b978
    resource: repo://packages/guide-writer/src/index.ts
  - id: openwiki-source-d42e55452e3884a19b954831
    resource: repo://packages/privacy/src/index.ts
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-3590b88753b6702cd6fda9f8
    resource: repo://scripts/verify-pilot-artifacts.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:15:03.646Z" }
---

# Atrium Capture

Atrium Capture records meaningful workflow actions, pairs them with screenshots,
supports explicit review and irreversible redaction, and prepares a durable
private Atrium draft. The browser extension is the first client; the native macOS
app shares the same contracts and fixtures. Atrium remains the system of record.
It is an independent MIT-licensed implementation.

Read this page first, then follow the links in the task-routing table to the
domain page for the area you are changing.

## Current status

- The Chrome extension and the native macOS app build and pass their shared
  contract, recovery, privacy, publication, and image-golden tests
  ([browser v1 release](../docs/browser-v1-release.md),
  [README](../README.md)).
- Live Atrium sign-in and private-draft publishing have been accepted with
  synthetic data ([README](../README.md)).
- [ADR 0009](../docs/adr/0009-chrome-web-store-authoritative-identity.md) makes
  Chrome Web Store item `eomlblaiglafndhplfhilmdcaofhkkbj` authoritative. Production
  Atrium must replace the provisional OAuth callback and extension origin with the
  store-assigned ones. Store submission remains blocked until production Atrium
  accepts them.
- Open release gates: publish the exact browser upload ZIP as a private PSD-only
  Chrome Web Store item, record the matching receipt, pass `verify:pilot`, and
  promote through the managed rings ([browser v1 release](../docs/browser-v1-release.md)).
  District Developer ID signing, notarization, and Mac MDM ring acceptance are also
  open ([README](../README.md)).

## Repository map

| Path                                                    | Purpose                                                                                |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [`apps/browser-extension/`](../apps/browser-extension/) | WXT, React, TypeScript Manifest V3 recorder, side panel, and service worker            |
| [`apps/macos/`](../apps/macos/)                         | SwiftUI/AppKit, ScreenCaptureKit, Accessibility, Core Graphics, and the native host    |
| [`contracts/`](../contracts/)                           | Language-neutral JSON Schema source of truth                                           |
| [`packages/capture-core/`](../packages/capture-core/)   | Platform-neutral capture session state and normalized event rules                      |
| [`packages/editor-model/`](../packages/editor-model/)   | Review, annotation, crop, ordering, and redaction commands                             |
| [`packages/privacy/`](../packages/privacy/)             | Sensitive-field policy, site access, and source URL retention                          |
| [`packages/atrium-client/`](../packages/atrium-client/) | Capability-gated Atrium gateway, durable publisher, live and mock gateways             |
| [`packages/guide-writer/`](../packages/guide-writer/)   | Capture Guide Writer request building and strict suggestion validation                 |
| [`packages/contracts/`](../packages/contracts/)         | Generated TypeScript models from the contracts                                         |
| [`packages/test-fixtures/`](../packages/test-fixtures/) | Synthetic shared fixtures and browser test site                                        |
| [`docs/`](../docs/)                                     | Architecture, runbooks, milestones, ADRs, and verification evidence                    |
| [`scripts/`](../scripts/)                               | Generators, validators, license gate, packaging, and pilot and release verifiers       |

Two macOS locations are easy to confuse. The Chrome native messaging manifest
template lives in `apps/macos/NativeMessaging/` (`org.psd401.atrium_capture.json.in`).
The native host executable source lives in
`apps/macos/Sources/AtriumCaptureNativeHost/`.

## Architecture at a glance

```mermaid
flowchart LR
  subgraph ext["Chrome extension (MV3)"]
    cs["Content script (untrusted)"]
    sw["Service worker: recorder, editor, publisher"]
    panel["Side panel review"]
    cs -->|validated messages| sw
    sw --> panel
  end
  subgraph mac["macOS app"]
    nr["NativeRecorder journal"]
    np["NativePublishing outbox"]
    nr --> np
  end
  host["Native messaging host (metadata only)"]
  sw -.->|optional metadata envelopes| host
  sw -->|private draft via gateway| atrium["Atrium (district AI Studio)"]
  np -->|private draft via gateway| atrium
```

The [architecture overview](architecture/overview.md) explains the boundaries in
prose. Both clients write to the same normalized session model
([capture session model](concepts/capture-session-model.md)).

## Task routing

Start with the wiki page in the second column, open the listed source files, then
run the narrow check.

| Change area or intent | Wiki page | Start with | Focused tests | Narrow validation |
| --- | --- | --- | --- | --- |
| Browser recording, service-worker state, event receipts | [Browser recorder](browser/recorder.md) | `apps/browser-extension/entrypoints/background.ts`, `apps/browser-extension/entrypoints/recorder.content.ts`, `apps/browser-extension/src/recorder-service.ts`, `apps/browser-extension/src/database.ts` | `apps/browser-extension/test/recorder-service.test.ts`, `apps/browser-extension/test/database-restart.test.ts` | `bunx vitest run apps/browser-extension/test/recorder-service.test.ts` |
<!-- openwiki: broken internal link [operations/browser-managed-policy.md] file "operations/browser-managed-policy.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Managed browser policy (allowed origins, retention, budgets, assistant and collection ids) | [Browser managed policy](operations/browser-managed-policy.md); repository reference [docs/browser-managed-policy.md](../docs/browser-managed-policy.md) | `apps/browser-extension/src/managed-policy.ts`, `apps/browser-extension/public/managed-storage-schema.json` | `apps/browser-extension/test/managed-policy.test.ts` | `bunx vitest run apps/browser-extension/test/managed-policy.test.ts` |
| Capture session model, merge and ordering rules, revisions | [Capture session model](concepts/capture-session-model.md) | `packages/capture-core/src/index.ts` (`createCaptureSession`, `transitionSession`, `reduceCaptureEvent`, `classifyCaptureEvent`) | `packages/capture-core/test/capture-core.test.ts` | `bunx vitest run packages/capture-core/test` |
| Review, annotation, crop, ordering, irreversible redaction | [Browser review and redaction](browser/review-and-redaction.md) | `packages/editor-model/src/index.ts`, `apps/browser-extension/src/editor-service.ts` | `packages/editor-model/test/editor-model.test.ts`, `apps/browser-extension/test/editor-service.test.ts` | `bunx vitest run packages/editor-model/test` |
| Sensitive fields, site access, source URL retention | [Privacy and security model](privacy/security-and-privacy.md) | `packages/privacy/src/index.ts` (`classifyField`, `evaluateSiteAccess`, `retainBrowserLocation`) | `packages/privacy/test/privacy.test.ts` | `bunx vitest run packages/privacy/test` |
| JSON Schema contracts, generated models, shared fixtures | [Contracts and shared fixtures](contracts/contracts-and-fixtures.md) | `contracts/*.schema.json`, `scripts/generate-contracts.mjs`, `scripts/generate-extension-message-validator.mjs`, `packages/test-fixtures/fixtures/` | `packages/contracts/test/contracts.test.ts` | `bun run contracts:check` |
| Atrium publication outbox, durable phases, gateways | [Atrium publication boundary](contracts/atrium-publication.md) | `packages/atrium-client/src/index.ts` (`createPublishJob`, `DurablePublisher`), `packages/atrium-client/src/live-gateway.ts` (`ProductionAtriumGateway`), `apps/browser-extension/src/publication-service.ts` (`BrowserPublicationService`) | `packages/atrium-client/test/atrium-client.test.ts`, `packages/atrium-client/test/mock-http.test.ts`, `apps/browser-extension/test/publication-service.test.ts` | `bunx vitest run packages/atrium-client/test` |
<!-- openwiki: broken internal link [workflows/ai-guide-writer.md] file "workflows/ai-guide-writer.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Capture Guide Writer (AI guide writer) | [AI guide writer workflow](workflows/ai-guide-writer.md) | `packages/guide-writer/src/index.ts`, `apps/browser-extension/src/guide-writer-service.ts`, `apps/macos/Sources/AtriumCaptureCore/NativeGuideWriter.swift` | `packages/guide-writer/test/guide-writer.test.ts`, `apps/browser-extension/test/guide-writer-service.test.ts`, `apps/macos/Tests/AtriumCaptureCoreTests/NativeGuideWriterTests.swift` | `bunx vitest run packages/guide-writer/test` |
<!-- openwiki: broken internal link [integrations/native-messaging.md] file "integrations/native-messaging.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Native messaging bridge (metadata only) | [Native messaging bridge](integrations/native-messaging.md) | `apps/browser-extension/src/native-bridge-service.ts`, `apps/macos/Sources/AtriumCaptureNativeHost/`, `apps/macos/NativeMessaging/` (manifest template), `scripts/install-native-host.sh` | `apps/browser-extension/test/native-bridge-service.test.ts` | `bunx vitest run apps/browser-extension/test/native-bridge-service.test.ts` |
| Native recorder, durable journal, native publishing | [Native macOS recorder](macos/native-recorder.md) | `apps/macos/Sources/AtriumCaptureCore/NativeRecorder.swift`, `apps/macos/Sources/AtriumCaptureCore/NativePublishing.swift` | `apps/macos/Tests/AtriumCaptureCoreTests/NativeRecorderTests.swift`, `apps/macos/Tests/AtriumCaptureCoreTests/NativePrivacyAndPublishingTests.swift` | `bun run swift:test` (or `swift test --package-path apps/macos`) |
| Region capture, pins, shortcuts, overlays, display geometry | [Region capture and pins](macos/overlay-tools.md) | `apps/macos/Sources/AtriumCaptureMacPlatform/RegionSelectionOverlay.swift`, `apps/macos/Sources/AtriumCaptureCore/PinBoard.swift` | `apps/macos/Tests/AtriumCaptureCoreTests/DisplayAndPinTests.swift`, `apps/macos/Tests/AtriumCaptureMacPlatformTests/ScreenCaptureGeometryTests.swift` | `bun run swift:test` |
| Workspace, dependencies, license gate, CI wiring | [Development and verification](operations/development-and-verification.md) | root `package.json`, `bun.lock`, `scripts/check-licenses.mjs`, `.github/workflows/ci.yml` | `scripts/check-licenses.test.ts` | `bunx vitest run scripts/check-licenses.test.ts` |
| Release artifacts and signing gates | [Release gates](operations/release-gates.md) | `scripts/verify-pilot-artifacts.mjs`, `scripts/verify-browser-package.mjs`, `scripts/verify-macos-package.mjs` | none (the verifiers are the check) | `bun run verify:pilot` (fail-closed until external receipts exist) |

## Core invariants

These mirror the privacy and architecture rules in [AGENTS.md](../AGENTS.md).
Change them only with a corresponding ADR and an updated privacy review.

1. Password values are never read or retained. Ordinary typed values are not stored; a step records an action such as "Enter the requested value" instead.
2. Recording state is persisted before an event is acknowledged, because Manifest V3 service workers can stop at any time. The native recorder journal follows the same rule.
3. Only flattened, metadata-stripped derivatives become publishable. The unredacted source image is never uploaded, and raw assets never enter an Atrium outbox.
4. OAuth and Atrium calls run only in trusted browser or native contexts. Tokens are never placed in content scripts.
5. New Atrium objects are private drafts unless the author explicitly publishes internally.
6. Native messaging carries bounded, metadata-only control and semantic messages. Screenshot bytes never cross it.
7. Capture clients make no third-party AI calls. Any AI-assisted rewriting goes only through the district-approved Atrium/AI Studio boundary under an explicit policy.
8. Content-script and native-messaging payloads are validated at trust boundaries, and the browser service worker validates every privileged message.
9. Fixtures are synthetic only. Real student, staff, or production screenshots and data are never committed.

## Development

Commands below match the scripts in the root `package.json`.

```sh
bun install --frozen-lockfile
bun run check           # format, openwiki, lint, typecheck, contracts, messages, tests, build, extension tests, browser package, Swift tests, license gate
bun run security:audit  # bun audit --audit-level=high
bun run build:mac       # scripts/build-macos-app.sh
bun run verify:pilot    # fail-closed; see below
```

`bun run verify:pilot` is intentionally fail-closed
(`scripts/verify-pilot-artifacts.mjs`). It requires the browser upload manifest
produced by the browser packaging step and a
`apps/browser-extension/.output/browser-distribution-receipt.json` that proves a
published, signed, PSD-only Chrome Web Store item with the matching extension ID,
version, and upload SHA-256. It also requires a stable Apple-signed Mac app. Until
those external receipts exist, the command fails by design. The stricter
`bun run verify:distribution` additionally requires a Developer ID signature that
Gatekeeper accepts.

For narrow checks, run one Vitest file, `bun run contracts:check`, or
`bun run swift:test`. Individual gates, environment requirements, and CI wiring
are in [development and verification](operations/development-and-verification.md).

## Backlog and deferred work

The open product backlog is in [docs/superpowers/backlog.md](../docs/superpowers/backlog.md).
The Firefox target is out of scope for v1. The `fx-runner` override in the root
`package.json` and [packages/fx-runner-disabled/README.md](../packages/fx-runner-disabled/README.md)
document the deferral. The README says the override may be removed only after the
upstream advisory has a patched dependency path, and Chrome builds do not call it.

## Navigation

Start with the architecture overview, then move to the domain page for the change.

**Architecture and concepts**

- [Architecture overview](architecture/overview.md)
- [Capture session and step model](concepts/capture-session-model.md)

**Browser client**

- [Browser recorder and recovery](browser/recorder.md)
- [Browser review and irreversible redaction](browser/review-and-redaction.md)

**macOS client**

- [Native macOS recorder, journal, and publishing](macos/native-recorder.md)
- [Region capture, pins, and shortcuts on macOS](macos/overlay-tools.md)

**Contracts and Atrium publication**

- [Contracts, generated models, and shared fixtures](contracts/contracts-and-fixtures.md)
- [Atrium publication boundary and durable outbox](contracts/atrium-publication.md)

**Integrations**

<!-- openwiki: broken internal link [integrations/native-messaging.md] file "integrations/native-messaging.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Browser and Mac native messaging bridge](integrations/native-messaging.md)

**Workflows**

<!-- openwiki: broken internal link [workflows/capture-to-atrium-draft.md] file "workflows/capture-to-atrium-draft.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Capture to Atrium private draft](workflows/capture-to-atrium-draft.md)
<!-- openwiki: broken internal link [workflows/ai-guide-writer.md] file "workflows/ai-guide-writer.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [AI guide writer](workflows/ai-guide-writer.md)

**Privacy and security**

- [Privacy and security model](privacy/security-and-privacy.md)

**Operations**

- [Development and verification](operations/development-and-verification.md)
<!-- openwiki: broken internal link [operations/browser-managed-policy.md] file "operations/browser-managed-policy.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Browser managed policy (operator configuration)](operations/browser-managed-policy.md)
- [Release gates and distribution](operations/release-gates.md)
