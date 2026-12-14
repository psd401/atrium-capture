# Files

- [Browser Recorder and Recovery](recorder.md) - The Manifest V3 extension service worker validates content-script envelopes, serializes recorder commands and events, commits steps, screenshots, and receipts to IndexedDB before acknowledging, applies managed policy, and recovers recording state after a worker restart.
- [Browser Review and Irreversible Redaction](review-and-redaction.md) - The browser side panel edits normalized capture steps, gates finalization on privacy review, and produces metadata-free flattened PNG derivatives that are the only publishable screenshots.
