# Contributing to m3u8dl

First off, thank you for taking the time to contribute! 🎉

The following guide describes how to contribute to m3u8dl. Please read it and
follow the spirit and the letter of the guidelines. M3u8dl is a small, focused
tool, so keep your changes aligned with its scope.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Features](#suggesting-features)
  - [Your First Code Contribution](#your-first-code-contribution)
  - [Pull Requests](#pull-requests)
- [Development Workflow](#development-workflow)
  - [Build & Test](#build--test)
  - [Commit Messages](#commit-messages)
  - [Code Style](#code-style)
  - [Adding a Release](#adding-a-release)
- [Project Layout](#project-layout)

## Code of Conduct

By participating in this project, you agree to abide by the
[Contributor Covenant](CODE_OF_CONDUCT.md). Please report unacceptable behavior
via GitHub issues.

## Getting Started

1. Fork the repository.
2. Clone your fork:
   ```bash
   git clone https://github.com/<your-username>/m3u8dl.git
   cd m3u8dl
   ```
3. Add the upstream remote:
   ```bash
   git remote add upstream https://github.com/dingdayu/m3u8dl.git
   git fetch upstream
   ```
4. Create a branch for your work:
   ```bash
   git checkout -b feature/my-feature
   ```

## How to Contribute

### Reporting Bugs

Before reporting, check the [issues](../../issues) to avoid duplicates. When you
open a new issue, please use the **Bug report** template and include:

- m3u8dl version (`m3u8dl --version`)
- OS / architecture
- The m3u8 URL (or sanitized sample) and the exact command used
- Full output (use `--json` where possible) and expected vs. actual behavior
- Any relevant log lines

### Suggesting Features

Open a **Feature request** issue. Describe the problem you want to solve, how you
envision the feature working, and ideally how it fits the existing CLI/api
shapes. Small, well-scoped features are most likely to be accepted.

### Your First Code Contribution

1. Grab an issue labeled `good first issue` or `help wanted`.
2. Comment on it that you're working on it to avoid duplicate effort.
3. Follow the [Development Workflow](#development-workflow).

### Pull Requests

1. Make sure your branch is up to date with `main`:
   ```bash
   git pull upstream main
   ```
2. Commit your changes with a clear [message](#commit-messages).
3. Push and open a **Pull Request** against `main` using the PR template.
4. Ensure CI passes (golangci-lint, `go vet`, tests, `gofmt`).
5. Respond to review feedback; keep the scope tight.

## Development Workflow

### Build & Test

```bash
make build        # gofmt check + vet + build to ./bin/m3u8dl
make test         # go test ./...
make lint         # golangci-lint run
```

Requirements: Go 1.27+ (see `go.mod`).

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) spec:

```
<type>(<scope>): <subject>

<body>
```

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`.
- Keep the subject under 72 chars and lowercase; do not end with punctuation.
- Examples:
  - `feat: support per-segment AES keys`
  - `fix(download): resume missing segments on re-run`
  - `docs: add quick-start examples`

### Atomic Commits (one logical change per commit)

Keep commits **atomic and self-contained**: each commit should represent exactly
one logical change, be independent, complete, and standalone-revertible, so the
history stays easy to review, bisect, and roll back.

What "atomic" means in practice:

- **One commit per logical unit.** If your work mixes a bug fix and a new feature,
  split them: `fix: ...` and `feat: ...`. Do not bundle unrelated edits into one
  commit.
- **Every commit builds and passes.** A commit should leave the tree in a working
  state (compiles, `make hooks-run` + `go vet` pass) so any intermediate commit
  can be checked out or bisected safely.
- **Atomic at the line/file level.** Prefer staging only the files/lines that
  belong to the change (`git add <file>` or `git add -p`). Avoid committing
  incidental formatting, whitespace, or refactor noise in the same commit unless
  it is part of the change.
- **A clear, scoped subject.** Each commit message's `<scope>` and body should
  describe exactly what that one change does, so a reader can understand it in
  isolation.
- **Keep it reversible.** Avoid a commit whose revert would break or lose data.

Example — instead of one big commit, prefer:

```bash
git add m3u8dl.go          # add the fix only
git commit -m "fix(download): resume missing segments on re-run"
git add README.md          # then the docs
git commit -m "docs: document resume behavior"
```

### Code Style

- Run `gofmt` (Go uses tabs for indentation).
- Comments are in English.
- Keep the codebase **single-file, single-package**.
- Use atomic counters in concurrent paths; avoid data races (run `go test -race`).
- New user-facing strings: keep them consistent with the project's current
  target language as configured (run `m3u8dl --help` in a working build).

### Adding a Release

Releases are fully automated and **driven by pushes to `main`, not by tags** —
never create or push a `v*` tag by hand.

1. Merge normal work into `main` with [Conventional Commits](#commit-messages)
   and keep CI green.
2. [release-please](https://github.com/googleapis/release-please) keeps an open
   **release PR** (`chore(main): release X.Y.Z`) updated with the version bump
   and `CHANGELOG.md` entries.
3. Merge that release PR. The push to `main` starts the `release` workflow:

   | Stage | What it does |
   | --- | --- |
   | `release-please` job | creates a **draft** GitHub release and the `vX.Y.Z` tag at the merge commit (`force-tag-creation`, so the tag is public immediately) |
   | `build` job | checks out that commit, builds the artifacts **once** (`goreleaser --skip=publish`), attests them, publishes npm via OIDC, then uploads the exact same bytes to the draft and **publishes** it |

   Nothing is user-visible until the last step, so a failed stage leaves a
   draft release rather than a half-published one.

Do not hand-edit the release-please sections of `CHANGELOG.md`, edit `dist/`,
or commit binaries.

#### Recovering a failed release

A failed `build` stage leaves the release as a draft. Recover it by replaying
that tag — do **not** push a new tag, delete the old one, or hand-edit
release-please labels.

**Preferred: replay the workflow for the tag.** The workflow definition comes
from the ref you dispatch from (`main`), so a fixed pipeline repairs a tag
released by an older definition.

```bash
gh workflow run release.yml -f tag=v0.1.8
# equivalent: Actions → release → Run workflow → branch: main → tag: v0.1.8
```

This skips release-please and repeats the build/publish stages, all of which
are safe to re-run:

| Stage | Behaviour on a replay |
| --- | --- |
| tag check | verifies the existing tag resolves to the checked-out commit; never moves or deletes it |
| goreleaser | reproducible build (`-trimpath`, `mod_timestamp` = commit time, pinned toolchain) |
| attestation | records attestations for the same digests |
| npm publish | skips any `pkg@version` already on the registry |
| `gh release upload` | `--clobber` replaces assets |
| `gh release edit --draft=false` | no-op if it is already published |

**Re-running the original run** works too — GitHub keeps the outputs of jobs
that succeeded, so `release_created` is still available — but it replays the
**old** workflow definition and only within 30 days of the original run, so it
cannot help when the failure was a pipeline bug.

```bash
gh run rerun <run-id> --failed
```

Do **not** use *Re-run all jobs*: release-please creates no new release on the
second pass (the release PR is already tagged), so `release_created` stays
empty and the `build` job is skipped, leaving the draft stuck.

**If the draft release does not exist at all** (release-please failed before
creating it), the replay stops with an explicit error. Create the draft, then
replay; edit the body afterwards if you want the changelog instead of GitHub's
generated notes:

```bash
gh release create v0.1.8 --draft --title v0.1.8 --generate-notes
gh workflow run release.yml -f tag=v0.1.8
```

**If npm published but the release did not:** replay anyway — npm skips the
already-published version and the release is completed from the same bytes.

#### Release prerequisites (maintainers)

- `RELEASE_PLEASE_PAT` (fine-grained PAT, *Contents* + *Pull requests*:
  read/write) must stay valid. A PAT is required instead of `GITHUB_TOKEN` so
  the release PR's events trigger CI; if it expires, the run fails at the
  `release-please` job.
- Every npm package must be linked to this repo and the `release.yml` workflow
  in its Trusted Publishers settings — there is no `NPM_TOKEN`.

Preview a build locally without publishing:

```bash
make release-snapshot   # builds cross-platform archives under ./dist
```

> Note: `make app-version` prints the version derived from the latest tag
> (e.g. `1.2.3`) — useful for shell scripts that need it.

## Project Layout

- `m3u8dl.go` — entire CLI (cobra) and core download logic.
- `go.mod` / `go.sum` — module and dependencies.
- `.goreleaser.yml` — release build configuration.
- `.github/workflows/` — CI/CD pipelines.
- `bin/` — build output (gitignored).

_Questions? Open an issue tagged `question`._
