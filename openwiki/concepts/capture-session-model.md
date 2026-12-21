---
type: Concept
title: Capture Session and Step Model
description: Explains the shared normalized capture session, its states and legal commands, event reduction outcomes (recorded, merged, ignored), step and revision assignment, editor-command effects, review gates, and how the browser and Mac runtimes mirror the same model.
tags: [capture-session, state-machine, event-reduction, editor-model, review, contracts, browser, macos]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:15:03.646Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-e5abcfeefd9d50f4e8f805d2
    resource: repo://apps/browser-extension/src/database.ts
  - id: openwiki-source-20c89313bdf3eb356a5854c3
    resource: repo://apps/macos/Sources/AtriumCaptureCore/NativeCaptureModels.swift
  - id: openwiki-source-337da98c34736bd4b122ce59
    resource: repo://apps/macos/Sources/AtriumCaptureCore/NativePublishing.swift
  - id: openwiki-source-c7952acca64f08899bfff3fc
    resource: repo://apps/macos/Sources/AtriumCaptureCore/NativeRecorder.swift
  - id: openwiki-source-c2620764a7aa71a747494d00
    resource: repo://apps/macos/Tests/AtriumCaptureCoreTests/NativeRecorderTests.swift
  - id: openwiki-source-c83c19389aff7586e2c063b8
    resource: repo://contracts/capture-session.schema.json
  - id: openwiki-source-5c9b2c8ec011044986ec6e42
    resource: repo://packages/capture-core/src/index.ts
  - id: openwiki-source-ffa4420c2d36cdc037a0f7b0
    resource: repo://packages/capture-core/test/capture-core.test.ts
  - id: openwiki-source-bd9c75835dea35338c9ff000
    resource: repo://packages/editor-model/src/index.ts
  - id: openwiki-source-15a6b5040955f572e9eb2cf4
    resource: repo://packages/editor-model/test/editor-model.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:15:03.646Z" }
---

# Capture Session and Step Model

A **capture session** is the one normalized record of a guide being recorded, reviewed and prepared for publication. Both the browser extension and the Mac app persist this record, and both validate it against `contracts/capture-session.schema.json`. This page explains the rules that govern that record, so a reader does not have to rebuild them from the runtime pages. For the runtime flows around it, see [Architecture Overview](../architecture/overview.md), [Browser Recorder](../browser/recorder.md), [Native Recorder](../macos/native-recorder.md), and [Review and Redaction](../browser/review-and-redaction.md).

## Normalized session versus platform context

The session is platform-neutral by design. The architecture rules in `AGENTS.md` require normalized capture entities to stay free of browser DOM and macOS Accessibility detail. Platform detail is carried only in optional context objects:

- `step.target` holds the normalized target: `role`, `accessibleName`, optional `bounds`, and the optional platform sub-objects `browser` (origin, path, page title, viewport, device pixel ratio, selectors) and `macos` (bundle ID, app name, window title, accessibility role, backing scale factor).
- `recorder.surface` names the producing runtime (`browser`, `macos` or `hybrid`), and the optional browser or OS fields describe the environment.

The reducers see only the normalized event. `NormalizedCaptureEvent` in `packages/capture-core` takes an `action`, `eventId`, `occurredAt`, optional `shortcut` and an optional `Target`. Platform adapters build that shape from DOM or Accessibility data before calling the reducer. The browser reducer never reads a browser-only field outside `target.browser`, and the macOS recorder writes its context into `target.macos` only.

Sessions also carry `assets` (raw and derived images with state and local key), `policy` (policy version, source-URL retention, raw-image retention, review status, optional deny reason) and `revision`, `state`, `title`, `createdAt` and `updatedAt`. The contract is closed: `additionalProperties` is false on the session and its nested objects.

Source: [capture-core index](../../packages/capture-core/src/index.ts), [capture-session schema](../../contracts/capture-session.schema.json), [architecture rules](../../AGENTS.md).

## Session states

The state enum in the contract has six values: `recording`, `paused`, `review`, `publishable`, `submitted` and `archived`. Only the first four are driven by the capture and editing code. `submitted` is written by the Mac publisher when a publication succeeds (`NativePublishing.swift` sets `.submitted` and treats it as terminal), and `archived` is a terminal value that the reconciliation logic also checks. Neither is produced by `transitionSession`.

```mermaid
stateDiagram-v2
    [*] --> recording: createCaptureSession / start
    recording --> paused: pause
    paused --> recording: resume
    recording --> review: stop
    paused --> review: stop
    review --> publishable: finalize (browser, canFinalizeReview)
    review --> recording: continueRecording (Mac only)
    publishable --> recording: continueRecording (Mac only)
    publishable --> review: editor command that changes content
    review --> submitted: publish succeeds (Mac publisher)
    publishable --> submitted: publish succeeds (Mac publisher)
```

### Transition function

`transitionSession(session, command, now)` in `packages/capture-core` is the only transition for the three recorder commands `pause`, `resume` and `stop`:

| Current state | `pause` | `resume` | `stop` |
| --- | --- | --- | --- |
| `recording` | `paused` | ignored | `review` |
| `paused` | ignored | `recording` | `review` |
| anything else | ignored | ignored | ignored |

When a command is ignored, the function returns the same session object, so no revision is consumed and nothing is written. When the state changes, the function returns a new object with `revision + 1`, the new state and `updatedAt = now`. Tests cover pause, resume and stop, and confirm that a `resume` after `stop` returns the same object (`packages/capture-core/test/capture-core.test.ts`).

The Swift recorder mirrors the same table in `NativeRecorder.transition(to:allowed:now:)`. `pause` requires `recording`, `resume` requires `paused`, and `stop` accepts `recording` or `paused`. A disallowed call throws `NativeRecorderError.invalidState` rather than returning the session unchanged, which is the one place where the two runtimes differ in error style.

The Mac recorder adds two commands that the browser does not expose through `transitionSession`:

- `continueRecording` moves a `review` or `publishable` session back to `recording` and sets review status to `inReview`. It rejects every other state, including `submitted`, so a published guide must start a new session.
- `appendCaptureForReview` persists an explicitly requested capture into a `review` or `publishable` session without changing the state.

Source: [NativeRecorder.swift](../../apps/macos/Sources/AtriumCaptureCore/NativeRecorder.swift), [NativePublishing.swift](../../apps/macos/Sources/AtriumCaptureCore/NativePublishing.swift).

### Commands that are legal per state

| State | Recording commands | Event capture | Editor commands | Finalize or publish |
| --- | --- | --- | --- | --- |
| `recording` | pause, stop | recorded or merged | rejected (`session_not_editable`) | not allowed |
| `paused` | resume, stop | ignored (`ignored`, or `notRecording` on Mac) | rejected | not allowed |
| `review` | Mac `continueRecording` | Mac `appendCaptureForReview` only | all editor commands | browser `finalize` when `canFinalizeReview` is true |
| `publishable` | Mac `continueRecording` | Mac `appendCaptureForReview` only | `update_title` and `insert_step` (which reopens the guide to `review`) | no new finalize; publication writes `submitted` |
| `submitted` | none (Mac rejects) | not allowed | blocked by the browser repository once publish jobs exist | terminal |

The editor rules are enforced in `packages/editor-model` (see below). The browser repository adds a second guard: once a publish job exists for the session, any non-title editor command throws `guide_content_frozen_after_publish`.

## Event reduction

`reduceCaptureEvent(session, event, idFactory)` is the browser reducer. It returns an `EventReduction` with a `disposition`, the resulting `session`, and, for `recorded` and `merged`, the `stepId` the event landed on.

### Outcomes

- **ignored**: the session is not in `recording`. The input session is returned unchanged, so no revision is consumed. `classifyCaptureEvent` returns the same answer without building a reduction, so the browser can skip screenshot work for duplicates and paused events.
- **merged**: the event folds into the last step. Two sub-cases exist, described below. A `discard` merge returns the same session object (no revision bump). An `update` merge replaces the last step and increments `revision` by one.
- **recorded**: a new step is appended. `revision` increments by one, `updatedAt` becomes the event's `occurredAt`, and the new `stepId` comes from the injected `idFactory`.

### Merge rules

The reducer compares each event only with the last step in the session. Two steps are compatible only if their `target` has the same `role`, `accessibleName`, browser `origin` and browser `path`, and the event is not earlier than the last step (`delta >= 0`). If either check fails, the event is recorded as a new step, even if it is a near-duplicate of an older step.

Given compatibility, the rules are:

- **discard** (merged, no change): the same action repeats within a short window. For `click`, the gap must be at most 400 ms. For `navigate`, at most 1,000 ms. Other actions never discard.
- **update** (merged, step rewritten): the previous action is `input`, the new event is also `input`, and the gap is at most 1,250 ms. The step keeps its `stepId` and `sequence`, takes the new `occurredAt`, and its instruction is regenerated. Because `makeStep` replaces the whole instruction object, any edited text on that step would be lost, which is safe only because the browser never edits a step while it is recording.

The browser test suite covers both merge paths. It confirms that a second click 200 ms after the first is merged, that a navigate 1,000 ms later is recorded as the second step, and that repeated input 500 ms apart yields one step with generated text and no value field. A 1,000-step test confirms that `stepId` values are unique and that `sequence` runs from 0 to 999 (`packages/capture-core/test/capture-core.test.ts`).

### How stepId, sequence and revision are assigned

- A **new step** gets `stepId = idFactory()` (a UUID in the browser) and `sequence = steps.length`. Events are appended in arrival order. The browser reducer does not sort, so an event with a timestamp earlier than the last step is recorded at the end rather than inserted in time order.
- A **merged update** keeps the existing `stepId` and `sequence`.
- A **discard** keeps the existing step and does not change revision.
- `revision` increases by exactly one for every recorded step, every update merge and every accepted recorder transition or editor command. It is the optimistic-concurrency key that the browser uses for batch editor commands.

`makeStep` sets `instruction.source` to `rules`, `userEdited` to false, and `privacyReview` to `flagged` for any `input` action (otherwise `notReviewed`). Instruction text comes from the action and the accessible name, with fallbacks such as "Enter the requested value." when no name is present.

### Event receipts and persistence

The browser stores one receipt per event ID in the `receipts` object store. `CaptureRepository.applyEvent` first checks for an existing receipt and returns it unchanged, which makes redelivery idempotent. When no active session exists, the event is recorded with disposition `ignored`. A screenshot is attached only when the disposition is `recorded`; a merged input therefore does not adopt a later screenshot in the browser.

The Mac recorder stores its receipts in the persisted envelope next to the session (`NativeRecorderEnvelope.eventReceipts`), keeps the most recent 2,000, and persists before it returns an acknowledgement. Its decisions are `recorded`, `merged`, `duplicate` (an event ID already in the receipts), `sensitiveField`, and `notRecording`. `sensitiveField` stores a receipt but no step and no asset.

Receipts are runtime bookkeeping. They are not part of the contract schema, so the session JSON never carries them.

## Mac reducer differences

The Mac recorder uses the same shape and the same state gates, but not the same merge rules or ordering. Anyone who changes one runtime should check the other:

- **Merge keys and windows.** Mac input merges when the bundle ID and accessible name match and the gap is 0 to 2 seconds. Mac scroll merges when the bundle ID matches and the gap is 0 to 0.75 seconds. Click and navigate discards exist only in the browser. Input merges in the browser require a matching role, name, origin and path within 1,250 ms.
- **Ordering.** The Mac recorder sorts steps by `occurredAt` (ties broken by `stepID`) and then resequences them. The browser appends in arrival order.
- **Screenshot adoption.** A merged Mac step adopts a screenshot if it has none yet, so an earlier failed capture is repaired by a later one. The browser attaches screenshots only to recorded steps.
- **Instruction wording.** The two runtimes produce different default wording for the same action.

The Mac tests that pin these rules are `testInputStepsNeverContainLiteralValuesAndMergeAdjacentEvents`, `testMergedInputAdoptsFirstSuccessfulScreenshotAfterEarlierFailure`, `testScrollWheelBurstMergesButSeparatedScrollsRemainDistinct`, and `testOrdersOutOfOrderEventsAndResequencesSteps` in `apps/macos/Tests/AtriumCaptureCoreTests/NativeRecorderTests.swift`. Shared fixtures validate the session shape across both languages; the merge-timing tests above are per runtime.

## Editor model

`applyEditorCommand(session, command, context)` in `packages/editor-model` applies one `EditorCommand` and returns a new session. Its command set is:

- `begin_review`, `update_title`, `update_instruction`, `suggest_instruction`, `move_step`, `delete_step`, `merge_step`, `insert_step`, `set_crop`, `add_annotation`, `remove_annotation`, `approve_clear_steps`, `approve_step`.

Command effects:

- **Title** (`update_title`) trims the text and rejects empty or over-500-character values. It bumps revision and changes only `title` and `updatedAt`. It preserves state and review status, which is why a prepared guide can be renamed without reopening review.
- **Instruction** (`update_instruction`) writes `instruction.editedText`, sets `source` to `user` and `userEdited` to true. Generated text is left unchanged. It rejects empty text and text over 2,000 characters.
- **Suggestion** (`suggest_instruction`) writes `generatedText` and `title`, sets `source` to `district_ai`, and leaves `editedText` and `userEdited` alone. A user's own words therefore survive a suggestion. The title is limited to 120 characters.
- **Move, delete, merge, insert** reorder or change the step list and then resequence `sequence` to 0..n-1. `merge_step` requires adjacent steps, concatenates the two instructions into `editedText`, and keeps the privacy flag if either step had one. `insert_step` creates a `manual` step with `source` `user` and a fresh `stepId`.
- **Crop, add annotation, remove annotation** change `crop` or `annotations`. Adding or removing an annotation on an `approved` step resets it to `notReviewed`, so a changed redaction must be approved again.
- **Approve clear steps** (`approve_clear_steps`) marks every step approved unless it needs a permanent redaction and has none. Sensitive steps without coverage stay flagged.
- **Approve step** (`approve_step`) throws `sensitive_region_requires_redaction` when the step needs a covering redaction, and otherwise marks it approved.

Every successful command sets `revision + 1` and `updatedAt`. The changing commands also set `policy.reviewStatus` to `inReview` and `state` to `review`. This is the rule that moves a `publishable` guide back to `review` when its content changes. In `publishable`, only `insert_step` (which reopens the guide) and `update_title` (which preserves the state) are accepted; every other command throws `session_not_editable`.

Source: [editor-model index](../../packages/editor-model/src/index.ts), [editor-model tests](../../packages/editor-model/test/editor-model.test.ts).

### Sensitive regions and review gates

A step is **sensitive** when its action is `input` or its `privacyReview` is `flagged`. A sensitive step **requires permanent redaction** only when it also has a `screenshotAssetId`. A redaction covers the step when a `redaction` annotation contains the step's target bounds, scaled by the device pixel ratio or the backing scale factor. A step with no bounds is covered by any redaction.

`reviewIssues(session)` lists two issue codes per step: `sensitive_region_unredacted` when a required redaction is missing, and `step_not_approved` when the step is not approved. `canFinalizeReview(session)` is true only when the state is `review` and the issue list is empty. The browser's `finalizeReview` repeats this check and throws `privacy_review_incomplete` otherwise.

### What finalization changes

Browser finalization (`CaptureRepository.finalizeReview`) takes a set of prepared derivative images, one per step. It then:

- writes each derivative's blob and adds an asset with state `publishable_local` that records its source asset;
- under the `delete_after_flatten` retention, deletes the raw blobs and marks the raw assets `deleted`;
- points each derivative step's `screenshotAssetId` at its derivative;
- sets `policy.reviewStatus` to `approved`, `state` to `publishable`, and bumps `revision`.

The session is otherwise unchanged. The raw image never enters the publish outbox, which is the reason the flattening step exists. See [Review and Redaction](../browser/review-and-redaction.md) for the image pipeline.

## Batch commands and revision checks

The browser repository exposes `applyEditorCommands(commandId, expectedRevision, commands)`. It rejects the batch with `session_revision_changed` when the stored revision differs from the expected one. It validates every command against an in-memory copy before any store write, so a failing later command leaves nothing applied. Each `commandId` is recorded in the `commands` store and replays return the stored session, which makes retries idempotent.

## Privacy invariants

These invariants shape the model and are checked by tests. For the full privacy model, see [Security and Privacy Model](../privacy/security-and-privacy.md).

- Password and secure-field values are never read. The Mac adapter rejects secure or password roles before any screenshot or step is written.
- Ordinary typed values are never stored. An `input` step carries only generic intent such as "Enter the requested value in ...", and the browser test asserts that the serialized session has no `value` key.
- Input steps are always `flagged` for privacy review and require a redaction before approval when they have an image.
- Raw images are not publishable. Only the flattened derivative reaches the publish outbox.

## Tests that matter

- `packages/capture-core/test/capture-core.test.ts`: state transitions, duplicate merging, input merging without a value field, and the 1,000-step sequence and step ID check.
- `packages/editor-model/test/editor-model.test.ts`: resequencing, title rules on prepared guides, redaction gates, bulk approval, suggestion behavior, and arrow-direction validation.
- `apps/macos/Tests/AtriumCaptureCoreTests/NativeRecorderTests.swift`: persistence before acknowledgement, secure-field rejection, input and scroll merging, out-of-order ordering, and `continueRecording` and receipt behavior.
- `apps/macos/Tests/AtriumCaptureCoreTests/NativePrivacyAndPublishingTests.swift`: review rejects raw assets and unapproved steps, and sensitive steps need a redaction before flattening or approval.

## Related pages

- [Architecture Overview](../architecture/overview.md) for the runtime flow around the session.
- [Contracts and Fixtures](../contracts/contracts-and-fixtures.md) for the schema source of truth and shared fixtures.
- [Browser Recorder](../browser/recorder.md) and [Native Recorder](../macos/native-recorder.md) for the runtime entrypoints that call these reducers.
- [Review and Redaction](../browser/review-and-redaction.md) for the image flattening path.
<!-- openwiki: broken internal link [../workflows/capture-to-atrium-draft.md] file "../workflows/capture-to-atrium-draft.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Capture to Atrium Draft](../workflows/capture-to-atrium-draft.md) for what happens after the session reaches `publishable`.
