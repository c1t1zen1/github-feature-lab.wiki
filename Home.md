# GitHub Feature Lab wiki

Longer-form notes that don't belong in the README.

## Runbook: cutting a release

1. Make sure `main` is green (the `ci-ok` check).
2. `git tag -a vX.Y.Z -m "..." && git push origin vX.Y.Z`
3. Two workflows start from the same tag push:
   - **Release** creates the GitHub Release with generated notes, the site zip, the labkit zip and `SHA256SUMS.txt`.
   - **Container** pushes `ghcr.io/c1t1zen1/github-feature-lab:X.Y.Z`, `:X.Y` and `:latest`.
4. The SBOM workflow attaches a fresh SPDX SBOM artifact on release.

## Gotchas learned building this lab

- **`GITHUB_TOKEN` events don't chain workflows.** A release created by a workflow with `GITHUB_TOKEN` will not trigger `on: release`. Trigger downstream jobs from the tag push instead (see PR #21).
- **Require one aggregator check, not every matrix job.** The ruleset requires `ci-ok`, so the matrix can change without editing the ruleset.
- **Required review thread resolution** blocks merges until every review conversation is resolved. Committing a suggestion resolves its thread automatically.
- **Merge queues** need an organization-owned repository. `ci.yml` already listens for `merge_group`, so it's ready when the repo moves to an org.

## Pages in this wiki

- [[Home]]: this page
