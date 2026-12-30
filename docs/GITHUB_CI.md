# GitHub Actions CI — requirements and configuration

Operator guide for the CI of this repository and for **REQ-GIT-001** (no AI co-author trailers in commit messages).

## Table of contents

- [Workflows](#workflows)
- [CI jobs](#ci-jobs)
- [REQ-GIT-001: history without AI co-author trailers](#req-git-001-history-without-ai-co-author-trailers)
  - [Files](#files)
  - [Makefile targets](#makefile-targets)
  - [CI job](#ci-job)
- [Verify](#verify)
- [Clean already-published history](#clean-already-published-history)
- [Common pitfalls](#common-pitfalls)

## Workflows

| Workflow | Runs on | Purpose |
| --- | --- | --- |
| [`ci.yml`](../.github/workflows/ci.yml) | push and pull request to `main` | Tests, quality, parity, coverage, history check |
| [`forward-compat.yml`](../.github/workflows/forward-compat.yml) | push and pull request to `main` / `master` | Forward compatibility of PHP and Symfony versions |
| [`pr-lint.yml`](../.github/workflows/pr-lint.yml) | pull requests | Semantic pull request title |
| [`release.yml`](../.github/workflows/release.yml) | `v*` tags | Creates the GitHub Release |
| [`sync-releases.yml`](../.github/workflows/sync-releases.yml) | weekly schedule and manual | Backfills GitHub Releases from `v*` tags |
| [`stale.yml`](../.github/workflows/stale.yml) | daily schedule | Marks and closes stale issues and pull requests |

## CI jobs

| Job | What it runs |
| --- | --- |
| Git history (no agent co-author) | `.scripts/check-no-cursor-coauthor.sh HEAD` on the full history |
| PHP 8.2, 8.3, 8.4, 8.5 | `composer validate --strict`, `composer audit --locked`, `composer test` |
| Without ext-mbstring (PHP 8.2) | The tests with the polyfill |
| Monolog 2 (PHP 8.2) | The version-neutral Monolog test with `monolog/monolog:^2.9` |
| Byte parity with BeaconBundle | The `parity` and `golden` test suites against a pinned BeaconBundle tag |
| Code style, PHPStan (max), Rector | `composer cs-check`, `phpstan`, `rector-dry`, `igor` |
| Code Coverage (100% lines) | `composer test-coverage`, minimum 100 % of lines |

## REQ-GIT-001: history without AI co-author trailers

Commit messages **must not** contain `Co-authored-by` trailers that attribute AI tooling (Cursor, Claude or any
`anthropic.com` address). Commits list human authors only; tooling attribution belongs in pull request descriptions,
release notes or changelogs. Local hooks are not enough (a clone without `make setup-hooks` has none), so CI checks a
fresh clone with the full history.

### Files

| Path | Role |
| --- | --- |
| `.scripts/check-no-cursor-coauthor.sh` | Fails on Cursor trailers in any reachable commit; also runs the Claude check |
| `.scripts/check-no-claude-coauthor.sh` | Fails on Claude trailers; with `.scripts/claude-coauthor-baseline`, only after that commit (this repository has no baseline file, so the whole history is checked) |
| `.scripts/strip-cursor-coauthor-from-history.sh` | Rewrites local commit messages |
| `.githooks/commit-msg` | Removes the trailers before the commit is created |
| `.cursor/rules/01-git-commits.mdc` | Rule for coding agents |

### Makefile targets

```bash
make setup-hooks                          # once per clone: core.hooksPath = .githooks
make check-no-cursor-coauthor             # both checks on HEAD
make strip-cursor-coauthor-from-history   # rewrite main when the check fails
```

`make release-check` runs `check-no-cursor-coauthor` as one of its first steps. The release commit can be created
after `release-check`, so run `make check-no-cursor-coauthor` again after it and **before** `git push`
(see [RELEASE.md](RELEASE.md)).

### CI job

The `git-hygiene` job of `ci.yml` checks out with `fetch-depth: 0` and runs the check script. A shallow clone can hide
older commits and make the job pass by mistake.

## Verify

```bash
make check-no-cursor-coauthor
git replace -l                      # should print nothing
```

The scripts use `git --no-replace-objects`, so local `git replace` refs cannot hide what CI sees.

## Clean already-published history

1. Start from a clean working tree and remove replace refs (`git replace -d <ref>`).
2. Run `make strip-cursor-coauthor-from-history`, then `make check-no-cursor-coauthor`.
3. Agree the rewrite with the other maintainers before publishing it with `git push --force-with-lease origin main`.
4. If release tags pointed at rewritten commits, create them again on the new commits.

## Common pitfalls

| Gap | Symptom | Fix |
| --- | --- | --- |
| `make setup-hooks` never run | A trailer reaches a pushed commit | Run it once per clone |
| Check run only before the release commit | The last commit on `main` carries a trailer | Run the check again after every release commit |
| Shallow CI checkout | Job passes while the history has trailers | `fetch-depth: 0` |
| Local `git replace` | Local check passes, CI fails | Delete the replace refs and rewrite the history |
| Uncommitted changes during the rewrite | The strip script stops | Commit or stash first |
