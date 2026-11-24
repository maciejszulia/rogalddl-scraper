# ADR 0001: No npm dependencies; external tools run without a shell

## Status

Accepted. Visible since commit `a33f20e`.

## Context

The tool needs YouTube metadata, audio fingerprints and a media player. Libraries for these would add npm
dependencies; calling programs through a shell would let a crafted title or URL inject commands.

## Decision

`package.json` declares no dependencies; the code uses only Node.js built-in modules. YouTube access, fingerprinting
and playback go through external programs (`yt-dlp`, `fpcalc`, `ffmpeg`, `mpv`). `lib/process.mjs` spawns them with
`shell: false`, an argument array, a filtered environment (`safeProcessEnv()`), a timeout, an output limit and a
process-group kill. `yt-dlp` gets `--ignore-config` and a `--` before the locator. Output passes through redaction
before it reaches the terminal or a file.

## Consequences

- No install step and no supply chain beyond Node.js and the external programs.
- Live features depend on the versions of the external programs; `doctor` checks them.
- Hostile titles or URLs reach external programs only as literal arguments.

## Evidence

- `package.json`
- `runProcess()` in `lib/process.mjs`
- `buildYtDlpArgs()` in `lib/ytdlp.mjs`
- `safeProcessEnv()` and `redactSensitive()` in `lib/security.mjs`
- `test/io-player.test.mjs`: "runProcess never invokes a shell for hostile arguments"
- commit `a33f20e`
