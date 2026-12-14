---
type: Architecture
title: Atrium Capture Architecture
description: Platform-neutral contracts connect separate browser and native implementations; this page explains the record-persist-review-publish flow, the metadata-only native bridge, durable Atrium publication phases, and where platform runtime details live.
tags: [architecture, service-worker, swift, durability, boundaries, publication]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:17:23.535Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-8335db1f7c418dc0124cf096
    resource: repo://apps/browser-extension/entrypoints/background.ts
  - id: openwiki-source-1145751f40d840adeed88a32
    resource: repo://apps/browser-extension/entrypoints/recorder.content.ts
  - id: openwiki-source-e5abcfeefd9d50f4e8f805d2
    resource: repo://apps/browser-extension/src/database.ts
  - id: openwiki-source-eb9d8b7dfe0c47791913499b
    resource: repo://apps/browser-extension/src/image-renderer.ts
  - id: openwiki-source-b85ce243a0f2a70c40050804
    resource: repo://apps/browser-extension/src/native-bridge-service.ts
  - id: openwiki-source-9350150151a8286ae003a8b1
    resource: repo://apps/browser-extension/src/publication-service.ts
  - id: openwiki-source-3de51e34b2f6f287cba24967
    resource: repo://apps/browser-extension/src/recorder-service.ts
  - id: openwiki-source-192ec38b856b33093cfbefcf
    resource: repo://apps/browser-extension/test/database-restart.test.ts
  - id: openwiki-source-60b21df4656605fc2cd52b74
    resource: repo://apps/browser-extension/test/native-bridge-service.test.ts
  - id: openwiki-source-88bb3cfb813d21dbe94fbde6
    resource: repo://apps/browser-extension/test/publication-service.test.ts
  - id: openwiki-source-05427ccf3563042702102c83
    resource: repo://apps/browser-extension/test/recorder-service.test.ts
  - id: openwiki-source-b325dd3754b814dad0c82787
    resource: repo://apps/macos/Sources/AtriumCaptureCore/NativeBridge.swift
  - id: openwiki-source-337da98c34736bd4b122ce59
    resource: repo://apps/macos/Sources/AtriumCaptureCore/NativePublishing.swift
  - id: openwiki-source-c7952acca64f08899bfff3fc
    resource: repo://apps/macos/Sources/AtriumCaptureCore/NativeRecorder.swift
  - id: openwiki-source-216da9d58d6d1116b1526f93
    resource: repo://apps/macos/Sources/AtriumCaptureMacPlatform/MacRecordingCoordinator.swift
  - id: openwiki-source-ba6e3ca6eafa68058e0f65b6
    resource: repo://apps/macos/Sources/AtriumCaptureNativeHost/AtriumCaptureNativeHost.swift
  - id: openwiki-source-7e5081fd95103babe05fe66c
    resource: repo://apps/macos/Tests/AtriumCaptureContractsTests/ContractFixtureTests.swift
  - id: openwiki-source-c2620764a7aa71a747494d00
    resource: repo://apps/macos/Tests/AtriumCaptureCoreTests/NativeRecorderTests.swift
  - id: openwiki-source-9b7dbb05004e8a1fe62488d9
    resource: repo://apps/macos/Tests/AtriumCaptureMacPlatformTests/RedactionGoldenTests.swift
  - id: openwiki-source-c83c19389aff7586e2c063b8
    resource: repo://contracts/capture-session.schema.json
  - id: openwiki-source-4511fe0f44749400ad1c1c5b
    resource: repo://contracts/native-bridge.schema.json
  - id: openwiki-source-f96beaad77be88e201e707d6
    resource: repo://contracts/publish-job.schema.json
  - id: openwiki-source-82bea1bc96234182c8029e48
    resource: repo://contracts/README.md
  - id: openwiki-source-01de51d1cb9b304bbf2566a6
    resource: repo://docs/adr/0002-flattening-and-raw-retention.md
  - id: openwiki-source-9d8b1efc2f674b5f3ac2c35b
    resource: repo://docs/adr/0003-durable-atrium-publication.md
  - id: openwiki-source-24808a6239319bd5d2b84738
    resource: repo://docs/adr/0004-native-runtime-and-overlay-boundaries.md
  - id: openwiki-source-31d5fa6f3672c1c6c54c0963
    resource: repo://docs/adr/0006-production-atrium-boundary.md
  - id: openwiki-source-b6a8946a5acfaeffdb027522
    resource: repo://docs/adr/0007-active-guides-and-title-synchronization.md
  - id: openwiki-source-70dd1d46ba686bc524dc55b3
    resource: repo://packages/atrium-client/src/http-mock-gateway.ts
  - id: openwiki-source-74a34784cdbf6148f2c2e191
    resource: repo://packages/atrium-client/src/index.ts
  - id: openwiki-source-05df64ee3263d65c25cdf8c6
    resource: repo://packages/atrium-client/src/live-gateway.ts
  - id: openwiki-source-5c9b2c8ec011044986ec6e42
    resource: repo://packages/capture-core/src/index.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:17:23.535Z" }
---

# Atrium Capture Architecture

The repository is a browser-first monorepo with a native Swift Mac companion.
Both clients record reviewed step-by-step visual guides and publish them
directly to Atrium as private drafts. JSON Schemas and synthetic fixtures define
the shared boundary; browser DOM, Chrome APIs, IndexedDB, ScreenCaptureKit,
Accessibility, AppKit, and Keychain stay in platform-specific code.

## Layers and ownership

- **Shared contracts.** `contracts/*.schema.json` is the language-neutral source
  of truth. `capture-session` (local normalized recording and editor state),
  `publish-job` (durable Atrium outbox state), and `native-bridge` (the
  Chrome-to-Mac envelope) are the three schemas. Persisted data is validated on
  read and migrated before use; TypeScript and Swift must share the same
  fixtures. See [Contracts and fixtures](../contracts/contracts-and-fixtures.md).
- **Platform-neutral logic.** `packages/capture-core` owns event reduction,
  merge rules, and the serialized task queue. `packages/atrium-client` owns the
  `AtriumGateway` interface and the `DurablePublisher` phase machine. The Swift
  `AtriumCaptureCore` target owns the native recorder, native publishing, and the
  native bridge validator.
- **Platform contexts.** Browser code in `apps/browser-extension` owns DOM
  observation, the Manifest V3 service worker, IndexedDB, side-panel review, and
  Canvas flattening. The macOS app owns Accessibility, ScreenCaptureKit, AppKit,
  Core Graphics, and Keychain in `AtriumCaptureMacPlatform`. A normalized
  `Target` carries an optional `browser` or `macos` context, so the core entity
  stays platform-neutral.

Rules that hold across both clients:

- Normalized capture entities stay platform-neutral; browser DOM and macOS
  Accessibility details belong only in their platform context.
- Browser and Mac clients upload directly to Atrium. Native messaging carries
  control and semantic metadata only, never screenshot bytes.
- The Atrium API sits behind a small gateway interface, so local capture and
  editing stay testable while backend gaps are completed.
- Recording state is persisted before an event is acknowledged, because a
  Manifest V3 service worker can stop between any two events.
- Content scripts never receive OAuth tokens, and OAuth and Atrium calls run only
  in trusted extension or native contexts.

## Browser runtime

```mermaid
sequenceDiagram
    participant CS as Content script
    participant SW as Service worker
    participant RS as RecorderService
    participant DB as IndexedDB
    participant SP as Side panel
    participant PS as Publication service
    participant AT as Atrium

    CS->>SW: capture.event with value-free target
    SW->>RS: handleEvent after sender check
    RS->>RS: classify and merge in serialized queue
    RS->>DB: applyEvent stores step asset and receipt
    DB-->>RS: EventReceipt
    RS-->>SW: receipt
    SW-->>CS: event acknowledged
    SP->>SW: editor command to flatten
    SP->>PS: enqueue publish job
    PS->>AT: create private object and upload publishable PNGs
    PS->>AT: create Markdown version
    PS->>AT: publish internally only on explicit command
```

Caption: the browser path from a page event to an acknowledged step, then
review, flattening, and Atrium publication.

The content script emits only semantic observations. It suppresses events from
sensitive elements and never sends typed values, so ordinary fields record an
instruction such as "Enter the requested value" rather than the entered text.
Before forwarding, the service worker checks that the sender is the top frame of
an allowed tab under the managed site policy; otherwise it throws
`untrusted_content_sender`. `RecorderService` serializes commands and events
through a `SerialTaskQueue`. A screenshot is requested only when the reducer
classifies the event as a newly recorded step, not a merge, on an active tab, and
not for a shortcut. If storage or step quotas are reached, the recorder pauses and
records a health event.

`CaptureRepository.applyEvent` writes the step update, any raw screenshot blob,
and the event receipt in one IndexedDB transaction. A replayed `eventId` returns
the stored receipt without a second mutation, which makes retries after worker
suspension idempotent. The background listener forwards to the optional native
bridge only after `handleEvent` has returned.

Review is a separate phase. The side panel edits annotations and redactions
through platform-neutral editor commands, and the browser flattening adapter
decodes the raw image, draws crop and annotations, renders opaque redactions
last, and encodes a new PNG with text, EXIF, and time chunks removed. See
[ADR 0002](../../docs/adr/0002-flattening-and-raw-retention.md).

## Native runtime

```mermaid
flowchart TD
    A["Focused element read at event time"] --> B{"Secure field check"}
    B -- yes --> C["Persist receipt without screenshot"]
    B -- no --> D["Serialized ScreenCaptureKit frame"]
    D --> E["Write raw frame to asset vault"]
    E --> F["NativeRecorder persists envelope and receipt"]
    F --> G["Swift review editor"]
    G --> H["Core Graphics flatten writes new PNG"]
    H --> I["Filesystem PublishJob outbox"]
    I --> J["Native Atrium gateway with Keychain token"]
```

Caption: the native path from Accessibility and ScreenCaptureKit input to a
filesystem publish job.

`MacCapturePipeline` reads Accessibility synchronously while AppKit still
identifies the correct app and control, then serializes screenshot work behind a
task tail. Secure-field events are recorded as receipts without an image, and a
burst of adjacent keystrokes or scrolls is coalesced without creating a full-screen
image for each one. A frame that is not referenced by the recorder is deleted.
`NativeRecorder` is synchronous and lock-protected: it persists the session and a
bounded set of event receipts before returning a decision, and a duplicate
`eventID` returns `duplicate` without a second step.

The native recorder uses `native-default-v1` policy with raw-image retention
`deleteAfterFlatten` and no source URL retention. Native flattening follows the
same rules as the browser: a new PNG is written, text and time metadata chunks
are removed, and only referenced `publishable_local` derivatives can enter a
publish job. See [ADR 0004](../../docs/adr/0004-native-runtime-and-overlay-boundaries.md).
The Mac side of the workflow is described in [Native recorder](../macos/native-recorder.md).

## Native messaging boundary

The Mac app may register a Chrome native messaging host, but that registration is
an optional operator action and the build never installs it. The browser requests
the `nativeMessaging` permission only from a user gesture. The bridge sends a strict
semantic subset (`dom_step` with action, event ID, timestamp, and the target's role
and accessible name) and a `hello` envelope; it never sends a screenshot or a
token. `NativeBridgeService` also rejects any envelope containing forbidden keys
such as `password`, `value`, `authorization`, or `screenshotBytes`, and any
envelope over 64 KiB.

On the Mac side, `NativeBridgeValidator` applies the same 64 KiB limit and
metadata-only key and string checks, then the host replies with an acknowledgement
envelope. The host validates and acknowledges; it does not write session state.
Recording state lives in the browser or in `NativeRecorder`.

## Atrium publication

`PublishJob` advances through the phases below. Each phase persists its remote
identifiers before the next remote call, and every remote write carries an
idempotency key derived from the durable job ID.

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> creating_object
    creating_object --> uploading_assets: object ID persisted
    uploading_assets --> creating_version: all assets ready
    creating_version --> ready_as_draft: version and reader URL persisted
    ready_as_draft --> publishing_internal: explicit user command
    publishing_internal --> complete
    creating_object --> needs_attention: non-retryable error
    uploading_assets --> needs_attention: non-retryable error
    creating_version --> needs_attention: non-retryable error
    publishing_internal --> needs_attention: non-retryable error
    note right of needs_attention : retry resumes at the durable recovery phase
```

Caption: `PublishJob` phases. Retryable errors record `lastError` and keep the
current phase so that a later resume continues from it.

Behavior, in the browser `DurablePublisher` (`packages/atrium-client`), mirrored
by the native `NativePublishing` code:

- Object creation is bodyless and private. The job freezes `createTitle` before
  the first create request, and `remoteTitle` records the last title Atrium
  confirmed. Title edits are reconciled through the metadata update route
  without changing the create body. See
  [ADR 0007](../../docs/adr/0007-active-guides-and-title-synchronization.md).
- Only `publishable_local` assets are uploaded. The gateway checks the reviewed
  digest before network use, and a raw or merely redacted asset cannot enter an
  upload plan.
- Asset retries recover by deterministic metadata. An asset reservation that
  was left pending is replayed with its stable per-asset idempotency key, which
  returns the same row with a fresh upload request, so no second asset row is
  created. [ADR 0006](../../docs/adr/0006-production-atrium-boundary.md) records
  that Atrium now provides this idempotent initiation route.
- Version creation uses the Markdown contract and the job's version
  idempotency key. Internal publication is a separate command valid only from
  `ready_as_draft` with a content object ID, and it uses its own idempotency key.
- Draft publishing is available only when the gateway reports idempotent writes
  and immutable assets, and authentication is `not_required` or `signed_in`.
  Ready and complete jobs mark their session submitted. On worker start,
  `resumePending` advances every unfinished job.

The gateway is a small interface with capability flags. The browser
`AtriumGateway` exposes `capabilities`, `createPrivateObject`,
`uploadImmutableAsset`, `createMarkdownVersion`, `publishInternal`,
`updateContentTitle`, and `listCollections`. Its production implementation is
`ProductionAtriumGateway`, while `UnavailableAtriumGateway` reports that the
production contracts are absent. The HTTP mock accepts only the synthetic
`/_mock/atrium-capture/v1` namespace. The native side uses a
`NativeAtriumGateway` protocol with an unavailable default. Production OAuth is
Authorization Code with S256 PKCE. Browser tokens live in
`chrome.storage.local` in a trusted context, and Mac tokens live in Keychain. See
[ADR 0003](../../docs/adr/0003-durable-atrium-publication.md) and
[ADR 0006](../../docs/adr/0006-production-atrium-boundary.md).

The publication contract and phase behavior are described in more detail in
[Atrium publication](../contracts/atrium-publication.md).

## Where platform details live

| Concern | Browser | macOS |
| --- | --- | --- |
| Observation | Content script in `apps/browser-extension/entrypoints/recorder.content.ts` | Accessibility reads in `AtriumCaptureMacPlatform` |
| Recording state | `RecorderService` over IndexedDB | `NativeRecorder` over a persisted envelope |
| Screenshots | Visible-tab capture, Canvas flattening | ScreenCaptureKit, Core Graphics flattening |
| Review UI | Side panel | SwiftUI workspace with AppKit overlays and pins |
| Publish outbox | IndexedDB `publishJobs` | Filesystem job store |
| Credentials | `chrome.storage.local` token store | Keychain |
| Native bridge | Optional `nativeMessaging` permission | Validator and acknowledgement host |

Browser feature detail lives in [Recorder](../browser/recorder.md). Native
feature detail lives in [Native recorder](../macos/native-recorder.md). Privacy
rules are summarized in [Security and privacy](../privacy/security-and-privacy.md).

## Key decisions

- [`docs/adr/0001-platform-identifiers-and-support.md`](../../docs/adr/0001-platform-identifiers-and-support.md)
- [`docs/adr/0002-flattening-and-raw-retention.md`](../../docs/adr/0002-flattening-and-raw-retention.md): flattened publishable pixels and raw retention.
- [`docs/adr/0003-durable-atrium-publication.md`](../../docs/adr/0003-durable-atrium-publication.md): durable outbox and capability boundary.
- [`docs/adr/0004-native-runtime-and-overlay-boundaries.md`](../../docs/adr/0004-native-runtime-and-overlay-boundaries.md): native runtime, image commit, and overlay boundaries.
- [`docs/adr/0005-atrium-aligned-visual-language.md`](../../docs/adr/0005-atrium-aligned-visual-language.md): cross-platform presentation tokens that feel at home beside Atrium without bundling assets.
- [`docs/adr/0006-production-atrium-boundary.md`](../../docs/adr/0006-production-atrium-boundary.md): production Atrium routes, OAuth, and asset recovery.
- [`docs/adr/0007-active-guides-and-title-synchronization.md`](../../docs/adr/0007-active-guides-and-title-synchronization.md): active guides and title synchronization.
- [`docs/adr/0008-private-psd-distribution.md`](../../docs/adr/0008-private-psd-distribution.md): private PSD-managed distribution of the browser extension and Mac app.
- [`docs/adr/0009-chrome-web-store-authoritative-identity.md`](../../docs/adr/0009-chrome-web-store-authoritative-identity.md): the Chrome Web Store-assigned extension ID is the authoritative origin for OAuth redirect URLs.

## Verification

Focused tests cover the invariants above. Browser tests include
`recorder-service.test.ts` (trusted top-frame sender, managed site access, pausing
before the storage budget is exceeded, and no duplicate screenshot),
`database-restart.test.ts` (acknowledged events survive restart and their retries
are deduplicated), `publication-service.test.ts` (resume from IndexedDB after a
worker restart without uploading the raw source, and serialized publish
commands), and `native-bridge-service.test.ts` (bounded forwarding with no URL,
pixels, token, or typed value). Swift tests include `NativeRecorderTests` and
`NativePrivacyAndPublishingTests` (persistence and secure-field behavior),
`MacCapturePipelineTests`, `RedactionGoldenTests` (irreversible redactions in
exported bytes), and `ContractFixtureTests` (shared fixture decoding). Release
and distribution checks are described in [Release gates](../operations/release-gates.md).
