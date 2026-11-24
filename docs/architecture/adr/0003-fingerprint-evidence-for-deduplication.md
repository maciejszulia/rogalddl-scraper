# ADR 0003: Merge different video IDs only on fingerprint evidence or a manual override

## Status

Accepted. Visible since commit `a33f20e`.

## Context

The same song appears on YouTube under many video IDs, and remixes or live versions have similar titles. A merge
based on titles would drop real variants from the catalog.

## Decision

Records with the same video ID are grouped. Different video IDs merge only when (a) a manual `merge` override names
them, (b) they share a Chromaprint fingerprint and a compatible duration within the same variant key, or (c) their
segment fingerprints agree. `keep` overrides block a merge; `reject` overrides exclude a record from the catalog.
Pairs with similar metadata and no fingerprint evidence are written to `review.json` and stay in the catalog.
Every merge is written to `duplicates.json` with its method and features.

## Consequences

- Explicit variants stay separate even when fingerprints match.
- Without `fpcalc`, or in `metadata-only` mode, no automatic merge of different IDs happens.
- The reviewer resolves uncertain pairs by hand in `overrides.json`.

## Evidence

- `deduplicateRecords()` and `normalizeOverrides()` in `lib/dedupe.mjs`
- `mergeSameId()` in `lib/classify.mjs`
- `overrides.example.json`
- `test/catalog.test.mjs`
- `README.md`, introduction and section "Files and review decisions"
