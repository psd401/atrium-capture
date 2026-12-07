---
type: Integration
title: Atrium Publication Boundary
description: Describes the capability-gated Atrium gateway, OAuth PKCE and client identity for the browser extension and Mac app, the durable private-by-default publication outbox with idempotent phases, the title-sync algorithm, and the production boundary checks.
tags: [atrium, oauth, pkce, outbox, idempotency, title-sync, gateway]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-07T08:17:07.528Z
sources:
  - id: openwiki-source-8335db1f7c418dc0124cf096
    resource: repo://apps/browser-extension/entrypoints/background.ts
  - id: openwiki-source-fc846d7ed092a939796f8c67
    resource: repo://apps/browser-extension/src/browser-oauth.ts
  - id: openwiki-source-e5abcfeefd9d50f4e8f805d2
    resource: repo://apps/browser-extension/src/database.ts
  - id: openwiki-source-abb5604ed7c0da90d7254b8f
    resource: repo://apps/browser-extension/src/managed-policy.ts
  - id: openwiki-source-9350150151a8286ae003a8b1
    resource: repo://apps/browser-extension/src/publication-service.ts
  - id: openwiki-source-6ef32a384560d647cc68d682
    resource: repo://apps/browser-extension/wxt.config.ts
  - id: openwiki-source-337da98c34736bd4b122ce59
    resource: repo://apps/macos/Sources/AtriumCaptureCore/NativePublishing.swift
  - id: openwiki-source-89376edb92143af5430004f4
    resource: repo://apps/macos/Sources/AtriumCaptureMacPlatform/KeychainAndOAuth.swift
  - id: openwiki-source-b631063e71635c0b6899ca1b
    resource: repo://apps/macos/Sources/AtriumCaptureMacPlatform/ProductionNativeAtriumGateway.swift
  - id: openwiki-source-8decb814812ff0064a57fabc
    resource: repo://config/browser-identity.json
  - id: openwiki-source-966ef25ceec7b0034992f16e
    resource: repo://docs/adr/0009-chrome-web-store-authoritative-identity.md
  - id: openwiki-source-04628e84256a84b7c282a76b
    resource: repo://docs/atrium-integration.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-74a34784cdbf6148f2c2e191
    resource: repo://packages/atrium-client/src/index.ts
  - id: openwiki-source-05df64ee3263d65c25cdf8c6
    resource: repo://packages/atrium-client/src/live-gateway.ts
  - id: openwiki-source-e144ceb8b45d6210ae0e25d1
    resource: repo://packages/atrium-client/src/mock-gateway.ts
  - id: openwiki-source-57ce5f47d054265cc74f6171
    resource: repo://packages/atrium-client/src/mock-server.ts
  - id: openwiki-source-c6e43f6634841e6b07320949
    resource: repo://packages/atrium-client/test/atrium-client.test.ts
  - id: openwiki-source-25db44c8222e386b6360e92f
    resource: repo://scripts/verify-atrium-browser-content-boundary.mjs
  - id: openwiki-source-a99ec4906432c45dd4003301
    resource: repo://scripts/verify-atrium-browser-token-boundary.mjs
  - id: openwiki-source-681b40c6203b497a61274324
    resource: repo://scripts/verify-atrium-production-boundary.mjs
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:17:23.535Z" }
---

# Atrium Publication Boundary

Atrium Capture reaches the production Atrium API only through small gateway
interfaces that run inside trusted contexts: the browser extension service worker
and the native Mac app. Capture, review, and editing never call Atrium directly,
so they stay testable when a live capability is unavailable. The browser and Mac
clients each keep their own OAuth token lifecycle; the content pages and native
messages never see a token.

## Gateway boundary and capability gating

The shared contract lives in `packages/atrium-client/src/index.ts`. The
`AtriumGateway` interface exposes capability discovery, private object creation,
immutable asset upload, Markdown version creation, internal publication, title
updates, and collection listing. Three implementations sit behind it:

- `UnavailableAtriumGateway` reports `live_unavailable` and rejects every write.
- `ProductionAtriumGateway` in `packages/atrium-client/src/live-gateway.ts` is the
  strict client for the documented AI Studio v1 routes.
- `MockAtriumGateway` is a deterministic in-memory double with failure injection.
  The HTTP mock served by `mock-server.ts` uses only the visibly non-production
  `/_mock/atrium-capture/v1` route.

The Swift side mirrors the pattern with a `NativeAtriumGateway` protocol in
`apps/macos/Sources/AtriumCaptureCore/NativePublishing.swift`, backed by
`ProductionNativeAtriumGateway` in the Mac platform module.

Capability gating is enforced before any write. The production gateway reports
`live_unavailable` when its `configured` check fails, which happens when the
managed policy is invalid or no OAuth client is available. In the browser,
`BrowserPublicationService` allows draft publishing only when the gateway reports
`idempotentWrites` and `immutableAssets`, and authentication is either
`not_required` (mock mode) or `signed_in`. Internal publication and retry use
the same check.

## Production client identity and OAuth

Both clients use the fixed origin `https://aistudio.psd401.ai`, the endpoints
`/api/oauth/auth`, `/api/oauth/token`, and `/api/oauth/revocation`, and the
documented `/api/v1` content routes. Requested scopes are `openid`, `profile`,
`offline_access`, `content:read`, `content:create`, `content:update`, and
`content:publish_internal`. Each authorization request sends the Atrium origin as
the `resource` indicator, matching the resource-server token profile in
[ADR 0006](../../docs/adr/0006-production-atrium-boundary.md).

The OAuth clients are public. Their UUIDs are application identifiers, not
credentials, and production builds bundle them so employees configure nothing:

- Browser extension: `ae781263-20c0-4b0c-8a34-8be01ab72fb1`, bundled through
  `ATRIUM_BROWSER_PRODUCTION_OAUTH_CLIENT_ID` in the live gateway module.
- Mac app: `fbdaa815-1b0f-435b-805f-1732805720c1`, the fallback in
  `ProductionNativeAtriumGateway.swift`.

Overrides exist only for an approved test client. For the browser, a valid
managed-policy `atriumOAuthClientId` replaces the bundled UUID; an invalid managed
policy makes the client unconfigured, so it fails closed rather than silently
falling back. For the Mac app, the lookup order is the
`ATRIUM_CAPTURE_OAUTH_CLIENT_ID` environment variable, the `AtriumOAuthClientId`
defaults key, the `AtriumOAuthClientId` bundle key, and then the bundled UUID. A
non-UUID value disables the client.

Redirects are exact. The browser uses
`https://eomlblaiglafndhplfhilmdcaofhkkbj.chromiumapp.org/atrium`, produced by
`chrome.identity.getRedirectURL('atrium')`. The native app uses
`org.psd401.atrium-capture:/oauth/callback`.

### PKCE and callback validation

`createPkceRequest` generates a 32-byte code verifier and a 24-byte `state`, then
sends the S256 challenge with `response_type=code`. `BrowserOAuthBroker` runs
`launchWebAuthFlow` interactively and rejects a callback whose origin or path
differs from the expected redirect. `parseAuthorizationCallback` rejects a state
mismatch, an OAuth `error` parameter, or a missing or oversized code. The code is
exchanged with the stored verifier and the same redirect URI.

### Browser token lifecycle

`BrowserOAuthSession` in `apps/browser-extension/src/browser-oauth.ts` owns the
public-client lifecycle inside the MV3 service worker. Tokens are stored in
`chrome.storage.local` under `atriumOAuthTokens`. The background worker restricts
that area to `TRUSTED_CONTEXTS` before any read or write, and a token record is
bound to its client ID. Only a bounded status (`signed_in`, `signed_out`, or
`unconfigured`) crosses the runtime-message boundary.

Refresh is single-flight: concurrent `accessToken()` calls share one in-flight
refresh promise. A refresh that returns `invalid_grant` or any non-retryable
error clears the stored tokens. Sign-out clears local state first, then makes a
best-effort revocation request. Local sign-out is authoritative even if the
revocation fails.

### Mac token lifecycle

The Mac app stores the encoded token set through `KeychainTokenStore`. The
`NativeOAuthCoordinator` in `KeychainAndOAuth.swift` refreshes a token within 60
seconds of expiry, deletes the Keychain record on a non-retryable refresh failure,
and revokes the token on sign-out. Its `@MainActor` isolation governs the public
entry points.

## Extension identity (ADR 0009)

[ADR 0009](../../docs/adr/0009-chrome-web-store-authoritative-identity.md)
makes the Chrome Web Store item ID authoritative. I checked its identity
statements against `config/browser-identity.json`:

- `extensionId` is `eomlblaiglafndhplfhilmdcaofhkkbj`, which matches the ADR and
  the browser redirect and origin used in the code and verifiers.
- The file also carries the store-issued `publicKey`. `apps/browser-extension/wxt.config.ts`
  reads it and adds a `key` field to development and unpacked manifests. The key
  is omitted when `ATRIUM_CAPTURE_STORE_UPLOAD=1`, because the Chrome Web Store
  rejects `key` in uploaded manifests and injects its own.
- The provisional ID `jldnpmcpimhabiphcglkbgmbffpoocpo` appears only in ADR 0009
  and nowhere in source, so no accepted production code path still uses it.

Atrium must register the exact store callback and the exact
`chrome-extension://eomlblaiglafndhplfhilmdcaofhkkbj` origin for the browser
client. The rollout status is time-bound: the integration document records a
July 26 retest in which authorization returned `invalid_redirect_uri` and the
token exchange rejected the origin, so browser sign-in and publishing stayed
blocked until both values were registered. Native authorization remained
accepted. Re-check the live status before relying on it.

## Durable publication outbox

`DurablePublisher` in `packages/atrium-client/src/index.ts` drives each
`AtriumCapturePublishJob`. A job is created for one approved session. The publish
snapshot is built from `publishableLocal` assets, and a job's `assetUploads`
carry per-asset idempotency keys. Every phase transition is saved to the
`PublishJobStore` before the next remote request.

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> creatingObject
    creatingObject --> uploadingAssets
    uploadingAssets --> creatingVersion
    creatingVersion --> readyAsDraft
    readyAsDraft --> publishingInternal : explicit author action
    publishingInternal --> complete
    creatingObject --> needsAttention : non-retryable error
    uploadingAssets --> needsAttention : non-retryable error
    creatingVersion --> needsAttention : non-retryable error
    needsAttention --> resumeFromDurableIds : retry
    resumeFromDurableIds --> creatingObject
    resumeFromDurableIds --> uploadingAssets
    resumeFromDurableIds --> creatingVersion
    resumeFromDurableIds --> publishingInternal
```

Caption: job phases in `DurablePublisher`. A retryable error keeps the current
phase and records `lastError`; only a non-retryable error moves the job to
`needsAttention`. `retry()` resumes from durable identifiers, not from the start.

### Phases

1. **Create object.** The publisher requires `idempotentWrites`, then calls
   `createPrivateObject` with the key `capture:<jobId>:create`. The request is
   bodyless and sets `visibility: private`. The gateway rejects a response that is
   not private or that carries a `currentVersionId`. The returned object ID is
   saved before anything else runs.
2. **Upload assets.** Only referenced assets in the `publishableLocal` state are
   uploaded. `requirePublishableAsset` refuses any other asset, and raw bytes are
   never loaded. Each upload moves `pending` → `uploading` → `ready`, and its
   remote ID is saved as soon as it is returned.
3. **Create version.** The Markdown is generated from the steps and the remote
   asset IDs, using canonical `::atrium-asset{id=... alt=...}` directives. The
   request uses `If-Match: "none"` and the key `capture:<jobId>:version`. The
   response must return the same `versionId` as `currentVersionId`. The reader
   URL is `/atrium/<id>/edit` on the Atrium origin.
4. **Ready as draft.** The job is complete as a private draft. `resume` returns
   here or at `complete` without further remote writes, except title sync.
5. **Internal publication.** This is a separate step, reached only through
   `requestInternalPublication` from `readyAsDraft`. It posts `destination:
   intranet` with the key `capture:<jobId>:publish-internal` and an `If-Match`
   equal to the exact version ID. The response must confirm the same object,
   the `intranet` destination, and the published version.

### Failure and recovery

`resume` clears the previous `lastError`, increments `attemptCount`, and drives
the phases in order. A thrown error is normalized: a `GatewayError` keeps its
code, retryability, and request ID, and any other error becomes a retryable
`network_error`. A retryable error keeps the phase. A non-retryable error moves
the job to `needsAttention`. Completed and ready jobs only reconcile the title.

`retry()` moves a `needsAttention` job back to the phase implied by its durable
identifiers (`recoveryPhase`) and clears the error. The browser publication
service serializes all of these operations on one queue. At worker start,
`resumePending` walks every stored job, syncing titles for ready or complete jobs
and driving the rest.

### Failure-after-commit coverage

`packages/atrium-client/test/atrium-client.test.ts` injects a connection loss
after the remote commit at `create_object`, at each asset upload, and at
`create_version`. Each case asserts one object, one copy of each asset, and one
version after retry, with no raw bytes loaded. Separate tests inject a loss at
`publish_internal`, check that a retry completes without duplicating the object,
and check the title-freeze behavior described below.

## Asset upload and reservation recovery

`ProductionAtriumGateway.uploadImmutableAsset` follows this sequence:

```mermaid
sequenceDiagram
    participant P as DurablePublisher
    participant G as ProductionAtriumGateway
    participant A as Atrium API
    participant S as S3 upload URL
    P->>G: uploadImmutableAsset
    G->>G: recompute SHA-256 from the flattened bytes
    G->>A: list content assets
    A-->>G: existing rows
    G->>A: initiate asset with Idempotency-Key
    A-->>G: pending row and fresh upload request
    G->>S: PUT bytes with content type and checksum, no bearer token
    G->>A: complete asset with sha256
    A-->>G: ready asset
    G-->>P: remote asset ID
```

Caption: the asset path when no matching ready row exists. A matching ready row
returns immediately, and a matching pending or quarantined row goes straight to
the replayed initiation.

Key behaviors:

- The gateway recomputes SHA-256 from the exact bytes before any network call and
  rejects a mismatch with the caller's digest.
- Before reserving, it lists the content's assets and reuses a ready row matching
  the deterministic filename (`atrium-capture-<localAssetId>.<ext>`), content type,
  byte length, SHA-256, `capture_step` purpose, and dimensions. A pending or
  quarantined match is re-initiated with the same per-asset key, which returns the
  same row with a fresh upload request. This is the recovery path for a reservation
  whose response was lost; [`docs/atrium-integration.md`](../../docs/atrium-integration.md)
  records the idempotent initiation contract.
- The upload URL must be HTTPS on an AWS S3 hostname, or the gateway fails before
  reading bytes into the request. The initiation response's `content-type` and
  `x-amz-checksum-sha256` must match the request, and the checksum must encode the
  reviewed digest. `presignedUploadHeaders` omits a checksum header that is already
  bound in the presigned query or signed headers, and it throws if the two values
  disagree. The Atrium bearer token is never sent to S3.
- Completion runs even after an upload error. If completion succeeds, the upload
  error is ignored, which recovers a committed upload. If completion also fails,
  the upload error is surfaced.
- API requests have a 30-second deadline and direct uploads a 120-second deadline,
  so a phase cannot wait indefinitely.

## Title synchronization

[ADR 0007](../../docs/adr/0007-active-guides-and-title-synchronization.md) makes
the Atrium content object the single title authority. Two snapshots on the job
drive this:

- `createTitle` is frozen on the job before the first create request. A job that
  predates the field gets its current title persisted before its first post-upgrade
  create. A retried create therefore sends the identical body and key.
- `remoteTitle` records the last title Atrium confirmed for the object.

`DurablePublisher.syncTitle` is the reconciliation step:

1. If the job has no `contentObjectId`, do nothing; there is no object to update.
2. If `remoteTitle` already equals the session's current title, do nothing.
3. Otherwise require `contentUpdates` and send a `PATCH` to the content object
   with the session title. The response must return the same object ID and title.
4. On success, save `remoteTitle` and clear a previous `title_update_failed` error.
5. On failure, record `lastError` with code `title_update_failed` and retain the
   underlying code in the message. The job's phase does not change.

`syncTitle` runs at the start of every `resume`, after the object is created, and
for every job during `resumePending`. Because `remoteTitle` is saved only after
Atrium confirms it, an interrupted update is safe to repeat. The generated
Markdown never includes the title, so a rename cannot leave a stale heading in an
immutable version. Title edits stay available in every session state. The native
`resumeExclusive` path applies the same sequence to `createTitle` and `remoteTitle`.

## Guides, eligibility, and provenance

The active guide and the publication outbox are separate. The browser's
`startNewSession` in `apps/browser-extension/src/database.ts` rejects a new
guide while the current one is `recording` or `paused`. It does not delete the
prior session, and existing outbox jobs keep running independently.

A session is publishable only when its state is the publishable state and its
review status is approved; `assertPublishableSession` enforces this for both the
browser and the shared publisher. New objects are private by default.

`captureSourceRef` builds the provenance block. It omits `sourceOrigins` when the
session's source-URL retention is `none`. Otherwise it keeps normalized HTTP(S)
origins, drops literal loopback, link-local, private-network, and `localhost`
hosts, and keeps at most 20 unique origins. The Mac `NativeCaptureSourceRef` has
no origin field, so Accessibility details never become web provenance.

## Verification

Three credential-free scripts check the production boundary. They are
complementary, not interchangeable:

- `bun run smoke:atrium` runs `scripts/verify-atrium-production-boundary.mjs`. It
  checks the OIDC discovery issuer and endpoints, S256 support, the required
  scopes, and the documented unauthenticated `401` shape from collection
  discovery. It then starts an authorization request for each registered client
  with a synthetic PKCE challenge and fails on any response that is not an HTTP 3xx
  redirect, or that carries `invalid_client`, `invalid_redirect_uri`, or
  `invalid_scope`. It does not follow sign-in or print either client ID.
- `bun run smoke:atrium:browser-token` runs
  `scripts/verify-atrium-browser-token-boundary.mjs`. It sends a deliberately
  invalid code with the `chrome-extension://` origin, and it passes only on
  `invalid_grant`. This is the token-endpoint CORS check. `smoke:atrium` does not
  send the extension origin, so it does not cover token CORS.
- `bun run smoke:atrium:browser-content` runs
  `scripts/verify-atrium-browser-content-boundary.mjs` inside the built extension
  service worker. It exercises collection discovery, private draft creation, title
  update, asset recovery, initiation, completion, version creation, and internal
  publication with a synthetic invalid token. Each must return `401 INVALID_TOKEN`
  with a request ID. Running inside the worker matters because a Node fetch does
  not reproduce Chrome's receiver rules for `fetch`.

Focused unit tests cover the OAuth broker and redirect handling
(`apps/browser-extension/test/browser-oauth.test.ts`), the durable outbox and
failure injection (`packages/atrium-client/test/atrium-client.test.ts`), and the
production gateway contract with synthetic responses
(`packages/atrium-client/test/live-gateway.test.ts`). The Mac checks are in
`apps/macos/Tests/AtriumCaptureMacPlatformTests/ProductionNativeGatewayTests.swift`.

Authenticated acceptance needs the two registered client UUIDs and a district test
account. It is documented in [`docs/atrium-integration.md`](../../docs/atrium-integration.md)
and is covered by the [release gates](../operations/release-gates.md).

## Related pages

- [Contracts and fixtures](contracts-and-fixtures.md) for the shared publish-job
  and session schemas.
- [Native recorder](../macos/native-recorder.md) for the Mac publishing side.
- [Security and privacy](../privacy/security-and-privacy.md) for the token,
  redaction, and private-default invariants.
- [Release gates](../operations/release-gates.md) for the production acceptance
  requirements.
