# ADR 0004: 1 offline test gate for every CI

## Status

Accepted. GitLab CI added in commit `2983fa4`, GitHub Actions added in commit `3954fa2`.

## Context

The live tool talks to YouTube and starts real programs. A CI run must not depend on network access, on YouTube
or on a real player.

## Decision

`test-all.sh` is the single gate: syntax check of JavaScript and JSON, `bash -n` of the shell scripts, then
`node --test`. Tests use local fixtures and fake external tools. GitLab CI (image `node:22-bookworm`, merge
requests and the default branch) and GitHub Actions (Node 22, pushes to `main` and pull requests) both run only
`./test-all.sh`. Neither defines a deployment job.

## Consequences

- Local runs and both CIs use the same command.
- Tests prove local behaviour, not live compatibility with YouTube or legal compliance.

## Evidence

- `test-all.sh`, `scripts/check-syntax.mjs`
- `.gitlab-ci.yml`, `.github/workflows/ci.yml`
- `test/fixtures.mjs`, `test/signals.test.mjs`
- `README.md`, section "Offline quickstart"
- commits `2983fa4`, `3954fa2`
