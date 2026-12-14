---
type: Component
title: Browser Recorder and Recovery
description: The Manifest V3 extension service worker validates content-script envelopes, serializes recorder commands and events, commits steps, screenshots, and receipts to IndexedDB before acknowledging, applies managed policy, and recovers recording state after a worker restart.
tags: [chrome, wxt, manifest-v3, indexeddb, recovery, managed-policy]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:17:23.535Z
sources:
  - id: openwiki-source-8335db1f7c418dc0124cf096
    resource: repo://apps/browser-extension/entrypoints/background.ts
  - id: openwiki-source-1145751f40d840adeed88a32
    resource: repo://apps/browser-extension/entrypoints/recorder.content.ts
  - id: openwiki-source-b8cb6ae66e8d1abd613d9322
    resource: repo://apps/browser-extension/public/managed-storage-schema.json
  - id: openwiki-source-e5abcfeefd9d50f4e8f805d2
    resource: repo://apps/browser-extension/src/database.ts
  - id: openwiki-source-abb5604ed7c0da90d7254b8f
    resource: repo://apps/browser-extension/src/managed-policy.ts
  - id: openwiki-source-8cd3d6b1566a970a4c6f7196
    resource: repo://apps/browser-extension/src/message.schema.json
  - id: openwiki-source-9b3b88449808c7c6b128c66d
    resource: repo://apps/browser-extension/src/messages.ts
  - id: openwiki-source-3de51e34b2f6f287cba24967
    resource: repo://apps/browser-extension/src/recorder-service.ts
  - id: openwiki-source-fb803c66307d00f529e3a619
    resource: repo://apps/browser-extension/src/screenshot.ts
  - id: openwiki-source-192ec38b856b33093cfbefcf
    resource: repo://apps/browser-extension/test/database-restart.test.ts
  - id: openwiki-source-a5268486da8a0e3cf20a2577
    resource: repo://apps/browser-extension/test/managed-policy.test.ts
  - id: openwiki-source-5d520feaf5fcdcd309a16e70
    resource: repo://apps/browser-extension/test/messages.test.ts
  - id: openwiki-source-05427ccf3563042702102c83
    resource: repo://apps/browser-extension/test/recorder-service.test.ts
  - id: openwiki-source-2585b67faf73063c2f10fa76
    resource: repo://docs/browser-managed-policy.md
  - id: openwiki-source-5c9b2c8ec011044986ec6e42
    resource: repo://packages/capture-core/src/index.ts
  - id: openwiki-source-ffa4420c2d36cdc037a0f7b0
    resource: repo://packages/capture-core/test/capture-core.test.ts
  - id: openwiki-source-d42e55452e3884a19b954831
    resource: repo://packages/privacy/src/index.ts
  - id: openwiki-source-1e77040a165ed0e4c75f579c
    resource: repo://packages/privacy/test/privacy.test.ts
  - id: openwiki-source-99f8b09cec957d30a9962a65
    resource: repo://scripts/generate-extension-message-validator.mjs
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:17:23.535Z" }
---

# Browser Recorder and Recovery

The production extension is built with WXT, React, and TypeScript. The side panel
starts, pauses, resumes, and stops recording and shows live steps. The recorder
itself is split across a page-level content script, a trusted service worker, and
an IndexedDB repository. This page explains how those pieces cooperate, which
invariants they enforce, and which tests pin that behavior.

## Components and ownership

| Piece | Source | Responsibility |
| --- | --- | --- |
| Content script | `apps/browser-extension/entrypoints/recorder.content.ts` | Observes clicks, input intent, selection, submission, shortcuts, and navigation on pages the worker reports as allowed. Sends semantic envelopes only. |
| Service worker | `apps/browser-extension/entrypoints/background.ts` | Owns the runtime message listener, parses every incoming message, gates privileged commands to extension-origin senders, and wires the recorder, managed policy, and screenshot capture together. |
| `RecorderService` | `apps/browser-extension/src/recorder-service.ts` | Runs commands, content-state queries, and events through one serialized queue. Checks sender trust and managed policy, sanitizes targets, enforces quotas, and calls the repository. |
| `CaptureRepository` | `apps/browser-extension/src/database.ts` | Owns the IndexedDB database (`atrium-capture-v1`), the active-session pointer, sessions, receipts, assets, and health events. |
| Reducers | `packages/capture-core/src/index.ts` | Pure session transitions, event merging, step creation, and the generic `SerialTaskQueue`. |
| Screenshot queue | `apps/browser-extension/src/screenshot.ts` | Serializes visible-tab captures and spaces them at least 650 ms apart. |
| Managed policy | `apps/browser-extension/src/managed-policy.ts` | Parses the managed storage area into a fail-closed snapshot. |

## Trust boundary

The content script runs in every `http`/`https` page and is untrusted. It never
holds tokens and never reads password values or ordinary field values. When an
input-like element is a password field, a credential autocomplete target, or
another field `classifyField` denies, the element is skipped before any message is
sent. Input and select events carry only a target descriptor and an action, never
the typed value.

The worker treats every content payload as hostile:

1. `parseIncomingMessage` validates the raw message against the validator compiled
   from `apps/browser-extension/src/message.schema.json`. Unknown or malformed
   messages return `undefined` and never reach a handler.
2. Each privileged kind (`recorder.command`, `recorder.snapshot`, `editor.*`,
   `publisher.*`, `diagnostics.*`, `native-bridge.*`) requires that the sender URL
   begin with the extension origin. Content senders receive errors such as
   `content_cannot_control_recorder`.
3. `capture.event` is accepted only when the sender is the top frame (`frameId` 0),
   has a tab id and window id, and its tab URL passes the managed site-access check.
   Any other sender fails with `untrusted_content_sender`.

The trusted sender URL, not the payload, decides what location is retained. The
payload's `browser.origin` and `browser.path` are discarded and rebuilt from the
sender tab URL (see [Target sanitization](#target-sanitization)).

## Event path and acknowledgement

The content script is the only producer of `capture.event` messages. It attaches its
listeners only after the worker reports the page as active, and it makes up to three
delivery attempts, spaced at 0, 100, and 400 ms. A form submission is paused: the content
script sends the `submit` event, waits for the worker's reply, and then replays the
submission so the page does not navigate away before the event is durable.

```mermaid
sequenceDiagram
  participant Content as Content script
  participant Worker as Service worker
  participant Svc as RecorderService
  participant Shots as Screenshot queue
  participant Repo as CaptureRepository
  Content->>Worker: capture.event message
  Worker->>Worker: parseIncomingMessage
  Worker->>Svc: handleEvent with sender
  Svc->>Svc: check managed policy and sender
  Svc->>Repo: storageSummary and active session
  opt recorded, not shortcut, tab active
    Svc->>Shots: capture visible tab
    Shots-->>Svc: prepared PNG
  end
  Svc->>Repo: applyEvent in one transaction
  Repo-->>Svc: EventReceipt
  Svc-->>Worker: receipt
  Worker-->>Content: response after commit
```

The event path is an ordered pipeline inside one serialized task:

1. Validate the message and sender, then load the current managed policy.
2. Sanitize the target and build a `NormalizedCaptureEvent`.
3. If the session is recording and a storage or step budget is exhausted, pause the
   session and record `capture_paused_quota`.
4. If the event would be a new recorded step, capture a screenshot through the
   single screenshot queue. A capture failure is logged as
   `screenshot_capture_failed` and the event proceeds without an image.
5. If the image would push asset bytes past `maxStorageBytes`, pause the session,
   drop the image, and record `capture_paused_quota`.
6. Call `applyEvent`. The session update, any new raw asset, and the event receipt
   commit in one IndexedDB `readwrite` transaction. The receipt is returned to the
   worker only after that transaction completes, and only then is the event
   acknowledged. The native bridge is forwarded fire-and-forget afterwards.

Because the acknowledgement follows the commit, a service-worker stop before the
transaction completes leaves no receipt. The content script's retry then produces
a fresh attempt, while a stop after the commit leaves a receipt that makes the
retry a no-op.

## Serialized command queue

`RecorderService` owns one `SerialTaskQueue` from `@atrium-capture/capture-core`.
Recorder commands (`new`, `start`, `pause`, `resume`, `stop`), content-state
queries, and capture events all enqueue onto that single chain. `SerialTaskQueue`
runs tasks in enqueue order even when a later task would finish first, and a
rejected task does not block the tail.

The queue serializes only the recorder service's own calls. Editor and publication
commands use their own repository transactions, and the screenshot queue is a
separate serial queue that the recorder waits on.

## Session lifecycle and restart recovery

The active session is identified by a pointer in the `meta` store
(`activeSessionId`). Sessions, receipts, assets, and health events are separate
object stores in `atrium-capture-v1` (database version 4). The lifecycle is:

```mermaid
stateDiagram-v2
  [*] --> recording: start or new
  recording --> paused: pause or quota
  paused --> recording: resume
  recording --> review: stop
  paused --> review: stop
  review --> publishable: finalize review
  publishable --> submitted: mark submitted
```

Transitions are pure functions in `transitionSession`. `stop` is accepted from
`recording` and `paused`; `pause` only from `recording`; `resume` only from
`paused`. Other combinations are no-ops that return the same session.

Restart recovery depends on that state living in IndexedDB rather than in memory:

- `startSession` returns the existing session when the active pointer targets a
  `recording` or `paused` session; otherwise it creates a new one.
- `startNewSession` refuses with `active_recording_must_stop` while a recording or
  paused session is active, so a second guide cannot hide a live one.
- `activateSession` refuses to switch away from a live recording
  (`active_recording_must_stop`) and refuses to reactivate a recording or paused
  session (`recording_session_cannot_be_reactivated`).
- The worker startup path records `worker_started` and resumes pending publication
  jobs. It does not transition a recording session, so a session that was
  `recording` when the worker stopped is still `recording` when the next event
  arrives.
- Receipts are keyed by `eventId`. `applyEvent` returns the stored receipt for a
  replayed event without touching the session, so a retry after a stop cannot add a
  second step.

The IndexedDB upgrade path preserves data. Version 4 creates any missing stores, and
a test upgrades a legacy version-one database without losing its active session.

## Merging and ordering

The pure reducers in `packages/capture-core/src/index.ts` decide whether an event
becomes a new step or changes the previous one. Only the last step is compared.

- A `click` or `navigate` duplicate on the same target is discarded when it arrives
  within 400 ms (click) or 1,000 ms (navigate) of the previous step. Its receipt
  says `merged`, and no screenshot is taken for it.
- A consecutive `input` on the same target within 1,250 ms updates the previous
  step rather than adding one. The update keeps the step's `stepId` and sequence.
- Targets match when role, accessible name, origin, and path are equal. An event
  whose `occurredAt` is earlier than the previous step is never merged.
- Steps are not re-sorted by timestamp. `sequence` is the array index at the moment
  of commit, so steps appear in arrival order at the worker.
- Input steps carry a generic instruction ("Enter the requested value in <name>." or
  "Enter the requested value."), are marked `privacyReview: flagged`, and never store a
  typed value.

Unit coverage for this behavior lives in `packages/capture-core/test/capture-core.test.ts`:
"orders serialized events and merges low-value click duplicates", "merges repeated
input intent without retaining a value", "classifies a duplicate before screenshot
work and handles a 1,000-step session", and "finishes tasks in enqueue order even when
later work is faster". The service-level duplicate case is covered by
`apps/browser-extension/test/recorder-service.test.ts` ("does not capture a second
screenshot for a discardable duplicate").

## Target sanitization

`sanitizeTarget` builds the stored target from the trusted sender URL:

- The effective retention is the stricter of the session's `sourceUrlRetention` and
  the current managed policy. The order is `none` < `origin` < `full`.
- `retainBrowserLocation` returns nothing for `none`, an origin for `origin`, and an
  origin plus pathname for `full`. Query strings and fragments are never stored.
- Page-supplied `pageTitle`, `selectors`, and `viewportCss` are kept only when a
  location is retained. A forged `origin` or `path` in the payload is ignored.

The test "uses the trusted sender URL and origin-only policy" sends a forged origin and
path, and the test "enforces managed site access and a stricter no-URL retention
policy" confirms that `none` retention drops the browser location entirely.

## Storage and session quotas

Quotas are enforced by the worker, not by the page:

- `maxStorageBytes` bounds the sum of asset blob sizes. A breach before the event
  pauses the session. A screenshot that would exceed the budget is discarded, and
  the session pauses before its bytes are committed.
- `maxSessionSteps` pauses the session when the step count reaches the limit.
- A paused session ignores the triggering event (its receipt disposition is
  `ignored`), so no step or image is committed after the pause.

The tests "pauses before a screenshot would exceed the managed storage budget" and
"refuses to start when configured managed data is invalid" cover these paths.

## Managed policy

`ManagedPolicyProvider.load()` reads the managed storage area and passes it to
`parseManagedPolicy()` in `apps/browser-extension/src/managed-policy.ts`. A storage
read failure yields an invalid snapshot with `managed_storage_unavailable`. The
worker restricts the storage area to `TRUSTED_CONTEXTS`, so page content scripts
cannot read it.

The recorder loads the policy on every command, content-state query, and event
rather than caching it, so a policy change applies to the next event. A managed
storage change also broadcasts `recorder.refresh` to every tab, so content scripts
re-query their state. In production, the background entrypoint injects
`managedPolicy.load` into `RecorderService`. The constructor's default loader,
`parseManagedPolicy({})`, applies only when no loader is supplied, and it yields the
local defaults.

Parser invariants:

- An empty managed object is valid and unconfigured. It uses `delete_after_flatten`
  raw-image retention, `origin` URL retention, a 512 MiB storage budget, 1,000 steps,
  and no origin list, so every HTTP(S) origin is allowed.
- A configured policy must set `schemaVersion: 1`. Unknown keys, invalid enums,
  out-of-range budgets, and invalid origin or UUID values mark the snapshot invalid
  and add issue codes such as `unknown_key:<key>` and `schema_version_invalid`.
- An invalid snapshot fails closed: `allowedOrigins` becomes `[]`,
  `sourceUrlRetention` becomes `none`, and the recorder refuses to start with
  `managed_policy_invalid`. Content state reports inactive, and events are rejected as
  `untrusted_content_sender`.
- Origins must be bare `http:` or `https:` origins with no path, query, hash, or
  credentials, or a `*.host` wildcard. Each list is capped at 1,000 entries, and each
  entry at 2,048 characters. Deny patterns are checked before allow patterns.

Key names and bounds, as enforced by the parser:

| Key | Accepted values | Default |
| --- | --- | --- |
| `schemaVersion` | `1` | not configured |
| `allowedOrigins` / `deniedOrigins` | up to 1,000 origins or `*.domain` patterns | absent |
| `sourceUrlRetention` | `none`, `origin`, `full` | `origin` |
| `rawImageRetention` | `delete_after_flatten`, `delete_after_submit` | `delete_after_flatten` |
| `maxStorageBytes` | 16 MiB (16,777,216) through 4 GiB | 512 MiB |
| `maxSessionSteps` | 10 through 10,000 | 1,000 |
| `defaultCollectionId` / `atriumOAuthClientId` | UUID v4 format | absent |

The public `apps/browser-extension/public/managed-storage-schema.json` is the schema
Chrome checks before exposing values. It is looser than the parser: it does not
check origin patterns, UUID format, or unknown keys, so the worker's parser remains
the authority. Keep `docs/browser-managed-policy.md` consistent with the parser when a
key or bound changes.

Focused tests are in `apps/browser-extension/test/managed-policy.test.ts`, in the
`managed policy boundary` suite: "uses privacy-preserving defaults for an unmanaged
installation", "normalizes a complete managed policy and preserves deny precedence",
"fails closed when a configured policy is malformed or has unknown keys", and "fails
closed when managed storage cannot be read". Recorder behavior under a managed policy
is exercised in `apps/browser-extension/test/recorder-service.test.ts`.

Validate narrowly with `bunx vitest run apps/browser-extension/test/managed-policy.test.ts`.

## Sensitive-field behavior

Sensitive-field handling is enforced at three layers:

- The content script's `isSensitiveElement` denies `input`, `textarea`, `select`, and
  `contenteditable` targets whose type is `password` or whose autocomplete token is a
  credential or one-time code (`current-password`, `new-password`, `one-time-code`,
  `cc-number`, `cc-csc`). `classifyField` in `packages/privacy` decides this from
  attributes only, without reading the value.
- The message schema has no value field. `messages.test.ts` rejects a payload with a
  literal `value` and rejects unexpected privileged fields such as `accessToken`.
- The reducer stores only the generic instruction and a privacy-review flag for input
  steps.

Tests: `packages/privacy/test/privacy.test.ts` covers "blocks password fields without
reading a value property" and "generates intent without a literal typed value";
`apps/browser-extension/test/messages.test.ts` covers "rejects literal input values and
unexpected privileged fields". The browser workflow test
`apps/browser-extension/test/extension/recorder.pw.ts` (test "records a multi-page
workflow across a forced service-worker stop") asserts that synthetic typed and
password values never appear in the recorded session or in exported diagnostics.

## Restart and recovery tests

`apps/browser-extension/test/database-restart.test.ts` (suite "IndexedDB restart
recovery") covers the restart invariants:

- "upgrades a version-one recorder database without losing its active session"
- "persists an acknowledged event and deduplicates its retry after restart"
- "persists pause/resume state across repository instances"
- "starts a new guide without deleting the prior guide and can reopen either after
  restart"
- "deletes all local capture stores for user-initiated rollback"
- "bounds the telemetry-free operational health ring to the latest 100 codes"

`apps/browser-extension/test/extension/recorder.pw.ts` extends this to a real
extension-loaded Chromium profile. It forces a service-worker stop mid-recording,
verifies that acknowledged step ids still appear exactly once after recovery, and
checks that no step id is duplicated across panel reloads.

## Operational notes

- Health events are a local ring of at most 100 codes with no content. Diagnostics
  show fixed codes and counts only.
- `diagnostics.clear-local-data` closes the repository and deletes the whole
  IndexedDB database.
- Browser pilot procedures are in [`docs/browser-pilot-runbook.md`](../../docs/browser-pilot-runbook.md).
  Managed-policy deployment is in [`docs/browser-managed-policy.md`](../../docs/browser-managed-policy.md).

Related pages: [Architecture overview](../architecture/overview.md),
[Review and redaction](review-and-redaction.md),
[Security and privacy](../privacy/security-and-privacy.md), and
[Development and verification](../operations/development-and-verification.md).
