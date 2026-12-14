---
type: Component
title: Browser Review and Irreversible Redaction
description: The browser side panel edits normalized capture steps, gates finalization on privacy review, and produces metadata-free flattened PNG derivatives that are the only publishable screenshots.
tags: [editor, redaction, privacy-review, screenshots, browser-extension]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:17:23.535Z
sources:
  - id: openwiki-source-8335db1f7c418dc0124cf096
    resource: repo://apps/browser-extension/entrypoints/background.ts
  - id: openwiki-source-17c51464fdc95bd4fbe99e41
    resource: repo://apps/browser-extension/entrypoints/sidepanel/App.tsx
  - id: openwiki-source-e5abcfeefd9d50f4e8f805d2
    resource: repo://apps/browser-extension/src/database.ts
  - id: openwiki-source-e7313c8e7d39c8e07f99c190
    resource: repo://apps/browser-extension/src/editor-service.ts
  - id: openwiki-source-eb9d8b7dfe0c47791913499b
    resource: repo://apps/browser-extension/src/image-renderer.ts
  - id: openwiki-source-fb803c66307d00f529e3a619
    resource: repo://apps/browser-extension/src/screenshot.ts
  - id: openwiki-source-b3a86e7e8f87aa9e84fa4627
    resource: repo://apps/browser-extension/test/editor-service.test.ts
  - id: openwiki-source-6f49a24ba68b3c5c7350ca58
    resource: repo://apps/browser-extension/test/goldens/redaction-export-v1.json
  - id: openwiki-source-5da0eb1aed461f9826aaf22c
    resource: repo://apps/browser-extension/test/image/redaction-golden.pw.ts
  - id: openwiki-source-01de51d1cb9b304bbf2566a6
    resource: repo://docs/adr/0002-flattening-and-raw-retention.md
  - id: openwiki-source-74a34784cdbf6148f2c2e191
    resource: repo://packages/atrium-client/src/index.ts
  - id: openwiki-source-bd9c75835dea35338c9ff000
    resource: repo://packages/editor-model/src/index.ts
  - id: openwiki-source-15a6b5040955f572e9eb2cf4
    resource: repo://packages/editor-model/test/editor-model.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:17:23.535Z" }
---

# Browser Review and Irreversible Redaction

The review editor turns a recorded session into a guide that can be published.
It has two halves: a pure command model in `@atrium-capture/editor-model` that
decides what an edit means and whether review is complete, and a browser-side
service that persists edits, flattens screenshots into new pixels, and commits
the publishable derivative. The side panel is the only UI that issues these
commands. This page covers the review model, the finalization gate, the
flattening boundary, and the tests that prove redactions are irreversible.

## Responsibilities and entrypoints

| Piece | Role |
| --- | --- |
| `packages/editor-model/src/index.ts` | Pure `applyEditorCommand` reducer, `reviewIssues`, `canFinalizeReview`, `sensitiveRegionFlags`. |
| `apps/browser-extension/src/editor-service.ts` | `EditorService`: serializes commands and finalization, flattens images, calls the repository. |
| `apps/browser-extension/src/database.ts` | `CaptureRepository.applyEditorCommand` and `finalizeReview`: IndexedDB transactions, command receipts, asset tombstones. |
| `apps/browser-extension/src/image-renderer.ts` | `flattenImage` and `pngChunkTypes`: crop, annotation rendering, opaque redaction, PNG metadata check. |
| `apps/browser-extension/src/screenshot.ts` | `SerializedScreenshotCapture`: produces the raw PNG input (validated PNG, SHA-256, pixel size). |
| `apps/browser-extension/entrypoints/background.ts` | Message handlers `editor.command`, `editor.finalize`, `editor.asset`; rejects content-script senders. |
| `apps/browser-extension/entrypoints/sidepanel/App.tsx` | Review UI: step tools, screenshot tools, approval buttons, and the finalize button. |

The side panel sends `editor.command` messages with a fresh `commandId`
(`crypto.randomUUID()`), and `editor.finalize` with its own `commandId`. The
background handler refuses these messages unless the sender is an extension
context (`content_cannot_edit_session`, `content_cannot_finalize_session`).

## Edit commands

`applyEditorCommand` is a pure function over an `AtriumCaptureSession`. It
supports title and instruction edits, step move, delete, merge with the
adjacent step, manual insert, crop (`set_crop`), annotation add and remove,
step approval, and bulk approval of clear steps.

Two state rules govern every edit:

- Most edits require the session to be in `Review`. Insert is the one exception:
  it is also allowed in `Publishable`, and doing so reopens review.
- Every successful step edit goes through `changed()`, which bumps `revision`,
  sets the state to `Review`, and sets `reviewStatus` to `InReview`. Title
  edits bypass this path, so renaming a prepared guide does not reopen review.

Annotation changes are privacy-sensitive. Adding or removing an annotation on a
step that was `Approved` resets that step to `NotReviewed`, so approval always
refers to the current pixels.

```mermaid
stateDiagram-v2
  [*] --> Review
  Review --> Review : step edits and annotation changes
  Review --> Publishable : finalize with no review issues
  Publishable --> Review : manual insert reopens review
  Publishable --> Publishable : title rename
```

The diagram shows how the session state moves between review and the
publishable state. Only the finalize transition writes publishable derivatives.

Command idempotency is enforced in the repository. `applyEditorCommand` and
`finalizeReview` check the `commands` store for `commandId` before applying
anything and return the current session when the receipt exists. This is what
makes a retried command safe across a service-worker restart.

## Privacy review gate

Review is organized around per-step issues:

- A step is *sensitive* when its action is `input` or its `privacyReview` is
  `flagged`. A sensitive step with a screenshot *requires permanent redaction*.
- `sensitive_region_unredacted` is reported until a `redaction` annotation covers
  the flagged region. Coverage uses the flag geometry, which is the step's target
  bounds scaled by `devicePixelRatio` (or `backingScaleFactor` on macOS). If a
  step has no flag geometry, any redaction annotation on it counts.
- `step_not_approved` is reported for any step that is not `Approved`.

`canFinalizeReview` is true only when the session is in `Review` and
`reviewIssues` is empty. `approve_step` refuses to approve a sensitive step
without a covering redaction (`sensitive_region_requires_redaction`), and
`approve_clear_steps` approves every step except uncovered sensitive ones, so
one bulk action cannot approve a secret-bearing step.

Blur and mosaic are visual annotations. The model's coverage check only counts
`Kind.Redaction`, so a blur or mosaic over a flagged input never satisfies the
gate. The side panel says the same in its hint text and offers an
"Add suggested redaction" action that creates a `redaction` annotation at the
flagged geometry.

## Finalization and the flattening boundary

`EditorService.finalize` runs on a serial queue and performs the flattening
outside the database transaction:

1. If a receipt for the `commandId` already exists, return the current session.
2. Require `canFinalizeReview`; otherwise throw `privacy_review_incomplete`.
3. For each step with a screenshot whose source asset is `raw_local`,
   `redacted_local`, or `publishable_local`, call `flattenImage` with the step's
   crop and annotations. Steps whose asset is already `publishable_local` are
   skipped, so re-finalizing after an unrelated edit does not re-render them.
4. Call `CaptureRepository.finalizeReview` with the session revision, the new
   derivatives, and the raw-retention policy.

`finalizeReview` runs in one IndexedDB transaction. It re-checks the revision
(`session_revision_changed`) and the gate, stores each derivative blob under
`sessions/<sessionId>/publishable/<assetId>.png`, marks the derivative
`publishable_local` with `derivedFromAssetId` set to the raw asset, repoints the
step's `screenshotAssetId`, records the command receipt, and moves the session
to `Publishable`. Under `delete_after_flatten`, the same transaction deletes the
raw blob and tombstones the raw asset (`deleted`). Under `delete_after_submit`,
the raw asset stays `raw_local` and is retained locally, but it never becomes a
publishable asset.

```mermaid
flowchart TD
  A["editor.finalize command"] --> B{"receipt for commandId exists"}
  B -- yes --> Z["return current session"]
  B -- no --> C{"canFinalizeReview"}
  C -- no --> E["reject privacy_review_incomplete"]
  C -- yes --> D["flatten each unflattened screenshot step"]
  D --> F["check PNG chunks for source metadata"]
  F --> G["one IndexedDB transaction"]
  G --> H["store derivative and set publishable_local"]
  H --> I["tombstone raw asset when delete_after_flatten"]
  I --> J["session state publishable"]
```

The flowchart shows finalization order. Flattening happens before the commit,
so a failed render leaves the session unchanged, and the commit is the only
point where the derivative becomes visible.

The background handler picks the retention value. It uses
`delete_after_flatten` when either the session policy or the managed policy asks
for it, and otherwise uses `delete_after_submit`. A managed policy that is
invalid blocks finalization (`managed_policy_invalid`). The architecture
decision is recorded in
[ADR 0002](../../docs/adr/0002-flattening-and-raw-retention.md): the
flattening boundary is the same for both retention modes, and only the derivative
bytes can be published.

## What the renderer does

`flattenImage` decodes the source with `createImageBitmap`, normalizes the crop
to the bitmap bounds, and draws the cropped region onto an `OffscreenCanvas`.
Annotation geometry is transformed from source pixels into crop pixels.

- Non-redaction annotations render first, in array order: arrows, rectangles,
  text, highlights (34% alpha fill), blur (an 8px blur of the covered region),
  and mosaic (10px block averages of the covered region).
- Opaque redactions render last. `renderRedaction` fills the integer-snapped
  rectangle with the annotation color (default `#111827`) using `source-over`
  and `globalAlpha = 1`, so no later effect can reveal source pixels.
- The canvas is re-encoded as PNG. `pngChunkTypes` then walks the chunks and
  throws `export_contains_source_metadata` if `eXIf`, `iTXt`, `tEXt`, `tIME`,
  or `zTXt` is present. It also rejects an invalid signature, a truncated chunk,
  a missing `IEND`, or trailing bytes after `IEND`.
- The result carries pixel dimensions and a SHA-256 of the exported bytes.

Re-encoding through the canvas is what drops source metadata. The chunk check
is a guard that fails the export rather than publishing a file that still
contains source metadata.

## Tests and the golden fixture

Screenshot editing requires golden tests proving redactions are irreversible in
exported bytes. The browser golden test in
`apps/browser-extension/test/image/redaction-golden.pw.ts` is the proof:

- It bundles `image-renderer.ts` with esbuild and runs it in a Chromium page.
- It starts from a synthetic 12x8 PNG, injects a synthetic `tEXt` source marker,
  and checks that the source has the `tEXt` chunk.
- It flattens a crop with highlight, mosaic, rectangle, arrow, text, blur, and
  a redaction, then decodes the output bytes.
- It asserts that the output chunks contain no `tEXt`, `iTXt`, `zTXt`, `eXIf`,
  or `tIME`, that the marker text is absent from the output bytes, that the
  output size matches the golden, and that every redacted pixel equals the golden
  RGBA value.

The expected values come from
`apps/browser-extension/test/goldens/redaction-export-v1.json`: a 10x6 output,
12 redacted pixels, and redaction RGBA `[17, 24, 39, 255]`.

Unit and lifecycle tests cover the rest of the model:

- `packages/editor-model/test/editor-model.test.ts` covers reorder, insert,
  merge, crop, delete, title rules, the sensitive-region gate, bulk approval
  blocking, and arrow-direction validation.
- `apps/browser-extension/test/editor-service.test.ts` covers command receipts
  across restart, title freezing after a publish job exists, atomic derivative
  storage with raw deletion, re-finalization that does not re-flatten, and the
  retained-raw policy where raw bytes stay local but are not publishable.

## Publication boundary

Only derivatives reach a publish plan. `packages/atrium-client` selects assets
whose state is `publishable_local` and throws `asset_not_publishable` for any
other asset. Raw assets are never uploaded, even when `delete_after_submit`
keeps them locally. The side panel's finalize hint says the same to the user:
raw originals never enter the outbox.

Preview is read-only. `editor.asset` returns a data URL for the selected step's
asset, and it returns nothing for a deleted asset, so the review screen does not
show raw bytes that finalization has removed.

## Related

- [Recorder](recorder.md) produces the raw screenshot assets and steps that this
  editor consumes.
- [Overlay Tools](../macos/overlay-tools.md) covers the macOS overlay tooling,
  which ADR 0002 requires to meet the same pixel and metadata expectations.
- [Security and Privacy](../privacy/security-and-privacy.md) and
  [docs/security-and-privacy.md](../../docs/security-and-privacy.md) describe the
  wider privacy posture.
