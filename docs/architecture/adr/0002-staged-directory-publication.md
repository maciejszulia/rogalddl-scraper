# ADR 0002: Publish reports by staged directory replacement under a scan lock

## Status

Accepted. Visible since commit `a33f20e`.

## Context

A scan writes 9 files that belong together. A crash, a signal or a second scan in the middle of the write would
leave a mix of old and new files.

## Decision

`runScanPipeline()` takes an exclusive lock file next to the data directory before it starts; a lock of a live
process makes the second scan fail, and a lock of a dead process is removed. `commitArtifacts()` writes every file
with `fsync` into a staging directory, renames the current data directory to a backup, renames the staging
directory into place and removes the backup. Before the next publication it recovers leftovers of an interrupted
swap.

## Consequences

- Readers see either the previous generation or the new one.
- A failure before the swap keeps the previous catalog.
- A failure after the swap (checkpoint reset, playback) can fail the command although the new generation is live.

## Evidence

- `acquireScanLock()` and `runScanPipeline()` in `lib/pipeline.mjs`
- `commitArtifacts()` and `recoverInterruptedCommit()` in `lib/io.mjs`
- `test/pipeline.test.mjs`, `test/io-player.test.mjs`
- `README.md`, sections "Commands" and introduction; `SECURITY.md`, section "Security boundaries"
- commit `a33f20e`
