# rogalddl-scraper: architecture

This document describes the architecture of `rogalddl-scraper` (command `rogalddl`) in the arc42 layout. It covers
the code on the default branch. Every statement names the file that shows it.

## 1. Introduction and goals

`rogalddl-scraper` is a local Node.js command-line tool. It turns public, indexed Rogal DDL listings from YouTube
into a catalog and an MPV playlist, and records source provenance, duplicate decisions and cases that need review
([README.md](../../README.md)).

| Goal | Where it shows |
| --- | --- |
| Bounded discovery: query and result limits, bounded concurrency, timeouts, retries | [`lib/discovery.mjs`](../../lib/discovery.mjs), [`lib/config.mjs`](../../lib/config.mjs) |
| Auditable deduplication: merge different video IDs only with fingerprint evidence or a manual override | [`lib/dedupe.mjs`](../../lib/dedupe.mjs) |
| Safe publication: a failed scan keeps the previous catalog | [`lib/io.mjs`](../../lib/io.mjs), [`lib/pipeline.mjs`](../../lib/pipeline.mjs) |
| Incremental updates from checkpoints and cache | [`lib/pipeline.mjs`](../../lib/pipeline.mjs), [`lib/cache.mjs`](../../lib/cache.mjs) |
| Playback of the catalog in MPV | [`lib/player.mjs`](../../lib/player.mjs) |

Stakeholders: a listener who runs the tool locally; a reviewer who reads the JSON reports; contributors
([CONTRIBUTING.md](../../CONTRIBUTING.md)).

## 2. Constraints

| Constraint | Evidence |
| --- | --- |
| Linux, Node.js 22 or newer, Git and Bash | [README.md](../../README.md), `engines` in [`package.json`](../../package.json), Node check in [`install.sh`](../../install.sh) |
| No npm dependencies and no build step | [`package.json`](../../package.json) has no `dependencies` field |
| Live operations need external programs: `yt-dlp`, `mpv`, `fpcalc`, and `ffmpeg` for `segments` mode | [README.md](../../README.md), defaults in [`lib/config.mjs`](../../lib/config.mjs) |
| YouTube's terms restrict automated access; the tool does not decide permissions | [README.md](../../README.md), section "Rights and privacy" |
| No license file and no license field yet | [README.md](../../README.md), section "Rights and privacy" |
| No systemd service | `HELP` in [`lib/cli.mjs`](../../lib/cli.mjs) |

## 3. Context and scope

```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}, "themeVariables": {"fontFamily": "Helvetica, Arial, sans-serif"}}}%%
flowchart LR
  U["Listener (shell)"] -->|"rogalddl scan, update, play"| CLI["rogalddl CLI"]
  CLI -->|"spawn, no shell"| Y["yt-dlp"]
  Y -->|"metadata, audio samples"| YT["YouTube"]
  CLI -->|"spawn, no shell"| FP["fpcalc and ffmpeg"]
  CLI -->|"spawn, IPC socket"| M["mpv"]
  M -->|"streams"| YT
  CLI -->|"reads"| CFG["XDG config (config.json, overrides.json)"]
  CLI -->|"reads and writes"| CA["XDG cache (queries, checkpoints, fingerprints)"]
  CLI -->|"publishes"| D["XDG data (catalog, reports, playlist)"]
```

In scope: discovery of public metadata, classification, deduplication, report publication, playlist playback.
Out of scope: storing downloaded audio, importing browser cookies, deciding copyright permission, a background
service ([README.md](../../README.md), [SECURITY.md](../../SECURITY.md)).

## 4. Solution strategy

| Problem | Approach | Evidence |
| --- | --- | --- |
| External tools are an attack and leak surface | Spawn without a shell, with a filtered environment and redacted output; `yt-dlp --ignore-config` | [ADR 0001](adr/0001-no-npm-dependencies-external-tools-without-shell.md) |
| A crash or a second run corrupts the catalog | A scan lock, staging directory and rename-based swap with recovery | [ADR 0002](adr/0002-staged-directory-publication.md) |
| Similar titles are not proof of a duplicate | Merge only on fingerprint evidence or manual override; similar titles go to `review.json` | [ADR 0003](adr/0003-fingerprint-evidence-for-deduplication.md) |
| Repeated scans | Query cache with a TTL, checkpoint file `scan-state.json`, stale records carried forward | [`lib/cache.mjs`](../../lib/cache.mjs), [`lib/pipeline.mjs`](../../lib/pipeline.mjs) |
| Tests without network | Fake external tools and fixtures; 1 gate script for every CI | [ADR 0004](adr/0004-offline-test-gate.md) |

## 5. Building block view

```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}, "themeVariables": {"fontFamily": "Helvetica, Arial, sans-serif"}}}%%
flowchart TB
  E["rogalddl.mjs"] --> CLI["lib/cli.mjs"]
  CLI --> CFG["lib/config.mjs"]
  CLI --> P["lib/pipeline.mjs"]
  CLI --> PL["lib/player.mjs"]
  CLI --> YD["lib/ytdlp.mjs"]
  P --> DI["lib/discovery.mjs"]
  P --> CH["lib/cache.mjs"]
  P --> FG["lib/fingerprint.mjs"]
  P --> CT["lib/catalog.mjs"]
  P --> IO["lib/io.mjs"]
  CT --> DD["lib/dedupe.mjs"]
  CT --> CL["lib/classify.mjs"]
  DI --> CL
  YD --> PR["lib/process.mjs"]
  FG --> PR
  PR --> SEC["lib/security.mjs"]
  PL --> SEC
```

| Block | Responsibility |
| --- | --- |
| [`rogalddl.mjs`](../../rogalddl.mjs) | Entry point: wires `SIGINT` and `SIGTERM` to an `AbortController`, maps results to exit codes (130 and 143 for signals). |
| [`lib/cli.mjs`](../../lib/cli.mjs) | Argument parser and commands `scan`, `update`, `play`, `update-play`, `reload`, `doctor`, `help`, `version`. |
| [`lib/config.mjs`](../../lib/config.mjs) | Default settings, integer limits, XDG paths, configuration and override loading. |
| [`lib/discovery.mjs`](../../lib/discovery.mjs) | Initial jobs (2 channels, 1 exact search, 1 search per variant word), second-pass jobs from titles, bounded workers, run signature for resume. |
| [`lib/ytdlp.mjs`](../../lib/ytdlp.mjs) | `yt-dlp` arguments (`--ignore-config`, `--skip-download`, `--flat-playlist`) and payload parsing. |
| [`lib/classify.mjs`](../../lib/classify.mjs) | Normalises records, detects variants, merges records with the same video ID. |
| [`lib/dedupe.mjs`](../../lib/dedupe.mjs) | Manual overrides, Chromaprint groups, segment matching, review candidates from metadata similarity. |
| [`lib/catalog.mjs`](../../lib/catalog.mjs) | Builds schema-versioned, sorted artifacts and the M3U8 playlist. |
| [`lib/fingerprint.mjs`](../../lib/fingerprint.mjs) | Size-limited temporary audio download, `fpcalc`, optional `ffmpeg` segments. |
| [`lib/pipeline.mjs`](../../lib/pipeline.mjs) | Scan lock, discovery, enrichment, fingerprints, artifact build, publication, checkpoint reset. |
| [`lib/io.mjs`](../../lib/io.mjs) | Private directories (`0700`) and files (`0600`), durable atomic writes, staged directory commit and recovery. |
| [`lib/process.mjs`](../../lib/process.mjs) | `runProcess` without a shell, with timeout, output limit, process-group kill; `withRetry`. |
| [`lib/player.mjs`](../../lib/player.mjs) | MPV arguments, playback, IPC `loadlist` for `reload`. |
| [`lib/security.mjs`](../../lib/security.mjs) | Redaction of secrets and signed URLs, sanitised metadata, filtered child environment. |
| [`lib/cache.mjs`](../../lib/cache.mjs) | `JsonDirectoryCache`: 1 JSON file per discovery job key, with a TTL. |

## 6. Runtime view

Main flow: `rogalddl update`.

```mermaid
%%{init: {"sequence": {"rightAngles": true}, "themeVariables": {"fontFamily": "Helvetica, Arial, sans-serif"}}}%%
sequenceDiagram
  participant U as Listener
  participant C as cli.mjs
  participant P as pipeline.mjs
  participant D as discovery.mjs
  participant Y as yt-dlp
  participant F as fingerprint.mjs
  participant B as catalog.mjs
  participant IO as io.mjs
  U->>C: rogalddl update
  C->>C: load config and overrides
  C->>P: runScanPipeline(resume, preservePrevious)
  P->>P: acquire scan lock
  P->>D: discover(jobs, budget, cache, checkpoint)
  loop each job within the query budget
    D->>Y: yt-dlp --dump-single-json --flat-playlist
    Y-->>D: listing JSON, or a recorded failure
  end
  D-->>P: records and failures
  P->>Y: metadata enrichment for long-form items
  P->>F: fingerprints for the selected mode
  F-->>P: fingerprints, or recorded failures
  P->>B: buildArtifacts(records, fingerprints, overrides)
  B-->>P: catalog, duplicates, review, rejected, summary, playlist
  P->>IO: commitArtifacts(staging, then swap)
  IO-->>P: published file names
  P->>P: reset checkpoint, release lock
  P-->>C: summary (complete or partial)
  C-->>U: exit 0, or 2 when partial
```

When discovery returns no usable records, or classification leaves no records, the pipeline throws before
publication and the previous catalog stays ([`lib/pipeline.mjs`](../../lib/pipeline.mjs)). `scan` differs from
`update`: it does not resume from the checkpoint and does not preserve previous records unless a query failed
(`runScan()` in [`lib/cli.mjs`](../../lib/cli.mjs)).

## 7. Deployment view

The tool runs on 1 Linux machine as the user. Direct use: `node ./rogalddl.mjs COMMAND`. Optional installation:
[`install.sh`](../../install.sh) copies `package.json`, `rogalddl.mjs` and `lib/*.mjs` to `$PREFIX/lib/rogalddl`
and writes a launcher to `$PREFIX/bin/rogalddl`; `PREFIX` defaults to `$HOME/.local`. No root access and no service
([README.md](../../README.md), section "Optional installation").

| Location | Default | Contents |
| --- | --- | --- |
| Data | `~/.local/share/rogalddl` | `catalog.json`, `duplicates.json`, `review.json`, `long-form.json`, `rejected.json`, `fingerprints.json`, `summary.json`, `raw.json`, `playlist.m3u8` |
| Configuration | `~/.config/rogalddl` | `config.json`, `overrides.json` |
| Cache | `~/.cache/rogalddl` | `queries/`, `scan-state.json`, `fingerprints.json` |

Sources: `getPaths()` in [`lib/config.mjs`](../../lib/config.mjs), `OUTPUT_NAMES` and `runScanPipelineUnlocked()`
in [`lib/pipeline.mjs`](../../lib/pipeline.mjs). CI: GitLab CI with image `node:22-bookworm`
([`.gitlab-ci.yml`](../../.gitlab-ci.yml)) and GitHub Actions with Node 22
([`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)); both run `./test-all.sh` and define no deployment job.

## 8. Crosscutting concepts

- **Cancellation.** 1 `AbortSignal` from the entry point reaches the pipeline, the processes and the player; an
  abort before publication keeps the previous catalog ([`rogalddl.mjs`](../../rogalddl.mjs),
  [`lib/pipeline.mjs`](../../lib/pipeline.mjs)).
- **Validation.** Unknown options, invalid limits, malformed configuration and conflicting overrides are rejected
  ([`lib/cli.mjs`](../../lib/cli.mjs), [`lib/config.mjs`](../../lib/config.mjs), `normalizeOverrides()` in
  [`lib/dedupe.mjs`](../../lib/dedupe.mjs)).
- **Redaction.** Diagnostics and artifacts pass through `redactSensitive()` or `sanitizeMetadata()`
  ([`lib/security.mjs`](../../lib/security.mjs)).
- **File safety.** Private permissions, owner checks, symlink refusal, `fsync` of files and directories
  ([`lib/io.mjs`](../../lib/io.mjs)).
- **Determinism.** Reports are schema-versioned (`SCHEMA_VERSION = 1`) and sorted
  ([`lib/catalog.mjs`](../../lib/catalog.mjs)).
- **Partial results.** A failed query, enrichment or fingerprint is recorded in `summary.json`; the summary status
  becomes `partial` and the exit code 2.

## 9. Architecture decisions

- [ADR 0001: No npm dependencies; external tools run without a shell](adr/0001-no-npm-dependencies-external-tools-without-shell.md)
- [ADR 0002: Publish reports by staged directory replacement under a scan lock](adr/0002-staged-directory-publication.md)
- [ADR 0003: Merge different video IDs only on fingerprint evidence or a manual override](adr/0003-fingerprint-evidence-for-deduplication.md)
- [ADR 0004: 1 offline test gate for every CI](adr/0004-offline-test-gate.md)

## 10. Quality requirements

| Quality | Scenario | Test |
| --- | --- | --- |
| Reliability | "an unsuccessful scan leaves the previous output untouched"; "abort at the publication boundary preserves the previous generation" | [`test/pipeline.test.mjs`](../../test/pipeline.test.mjs) |
| Reliability | "an interrupted directory swap is recovered before the next publication attempt" | [`test/io-player.test.mjs`](../../test/io-player.test.mjs) |
| Reliability | "SIGTERM aborts discovery, stops its child and preserves the published catalog" | [`test/signals.test.mjs`](../../test/signals.test.mjs) |
| Concurrency | "a scan lock rejects overlapping writers and is released after completion" | [`test/pipeline.test.mjs`](../../test/pipeline.test.mjs) |
| Correctness | "two uploads of the same master are merged by fingerprint with an auditable decision"; "an uncertain metadata-only duplicate stays in catalog and goes to review" | [`test/catalog.test.mjs`](../../test/catalog.test.mjs) |
| Determinism | "artifacts are deterministic, sorted and schema-versioned" | [`test/catalog.test.mjs`](../../test/catalog.test.mjs) |
| Security | "runProcess never invokes a shell for hostile arguments"; "external tools receive an allowlisted environment without credentials or loader injection" | [`test/io-player.test.mjs`](../../test/io-player.test.mjs) |
| Security | "parsed metadata retains useful format facts but drops signed media URLs and headers" | [`test/ytdlp.test.mjs`](../../test/ytdlp.test.mjs) |
| Bounded cost | "query budget caps both passes and cached jobs are not executed again" | [`test/discovery.test.mjs`](../../test/discovery.test.mjs) |
| Bounded cost | "fingerprint downloads have a hard size ceiling before fpcalc runs" | [`test/fingerprint.test.mjs`](../../test/fingerprint.test.mjs) |
| Usability | "CLI rejects unknown options, unsupported fingerprint modes and unsafe numbers" | [`test/cli.test.mjs`](../../test/cli.test.mjs) |
| Installability | "installer creates a working launcher under a PREFIX containing spaces" | [`test/signals.test.mjs`](../../test/signals.test.mjs) |

## 11. Risks and technical debt

| Risk or debt | Evidence |
| --- | --- |
| YouTube's terms restrict automated access; live use needs a rights check | [README.md](../../README.md), section "Rights and privacy" |
| A change in `yt-dlp` or YouTube output breaks discovery; offline tests do not prove live compatibility | [README.md](../../README.md), section "Rights and privacy" |
| Classification and chapter mapping are heuristics | [README.md](../../README.md), section "Files and review decisions" |
| Expired cache files, observations and fingerprints have no automatic purge | [README.md](../../README.md), section "Rights and privacy" |
| `SIGKILL` or power loss can leave temporary audio files | [README.md](../../README.md), section "Rights and privacy" |
| Redaction is not anonymisation | [README.md](../../README.md), section "Rights and privacy" |
| No license file | [README.md](../../README.md), [CHANGELOG.md](../../CHANGELOG.md) |
| A failure after publication (checkpoint cleanup, playback) makes the command fail although a new catalog is live | [README.md](../../README.md), section "Commands", [SECURITY.md](../../SECURITY.md) |

### Open questions

- [SECURITY.md](../../SECURITY.md) and [CHANGELOG.md](../../CHANGELOG.md) name GitLab as the reporting and release
  channel, while the README clones from GitHub. Which host is primary for releases is not recorded.

## 12. Glossary

| Term | Meaning |
| --- | --- |
| Discovery job | 1 channel listing or 1 search query run through `yt-dlp` |
| Query budget | The maximum number of discovery jobs per run (`--query-budget`, default 60) |
| Second pass | Extra search jobs built from titles and collaborators found in the first pass |
| Enrichment | A full metadata lookup for a long-form item (`--enrichment-limit`, default 20) |
| Fingerprint | A Chromaprint fingerprint from `fpcalc` over a temporary audio sample |
| Variant | A remix, live, instrumental or other version that stays a separate catalog entry |
| Review candidate | A pair with similar metadata but no fingerprint evidence, written to `review.json` |
| Override | A manual `keep`, `merge` or `reject` decision in `overrides.json` |
| Stale record | A record from an earlier run that the current snapshot did not return |
| Generation | 1 published set of data files |
