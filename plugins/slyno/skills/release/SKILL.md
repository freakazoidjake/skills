---
name: release
description: Cut a release the way the repo's rules say — one final PR that sets the version, then a tag on the merge commit. Checks the default branch is clean and green first, never merges, and asks before pushing the tag. Use when the user wants to cut, tag or ship a version. Use as `/slyno:release <version>`.
user-invocable: true
arguments: version
allowed-tools: Read, Edit, Grep, Glob, Bash(git:*), Bash(gh:*)
---

# Release

A release is two steps with a human merge between them: **a PR that sets the version, then a tag on the commit it merged as.** The version only changes in that PR, and the tag only lands on its merge commit, so the tag and the version in the tree can never disagree.

**Never merge, and never push a tag unasked.** Merging is the user's call, and a pushed tag is public and hard to take back.

## Before anything

Read the repo's `CLAUDE.md` for its own release rule and follow it where it differs from this skill. Then check, in parallel:
```bash
git fetch origin
git status --short
git rev-list --left-right --count origin/<default>...<default>
gh run list --branch <default> --limit 1 --json conclusion,status
git tag --list --sort=-v:refname | head -5
```
Stop and say what is wrong if the tree is dirty, the default branch is behind or ahead of its remote, the last run on it failed, or the requested version already exists as a tag or is not newer than the latest.

## Phase 1 — The version PR

1. **Find where the version lives** — Grep for the current version string in manifests (`plugin.json`, `package.json`, `*.csproj`, `pyproject.toml`, `Cargo.toml`). Every hit that states the release version is changed, nothing else.
2. **Branch** `release-<version>` from the up-to-date default branch.
3. **Edit** the version in each file with Edit. No other change rides in this PR, no changelog rewrite unless the repo keeps one by hand.
4. **Commit and push**, matching the repo's `git log` style (`release: <version>`), then `gh pr create --title "release: <version>"` with a one-line body.
5. Print the PR URL and stop: *"Merge it, then tell me and I'll tag the merge commit."*

## Phase 2 — The tag

Only after the user says the PR is merged:

1. `git switch <default> && git pull`, then confirm HEAD is the release PR's merge commit (`gh pr view <n> --json mergeCommit`). If it is not, stop and say which commit is.
2. Show the tag that would be created, the commit it points at, and the remote it goes to, and **ask for a yes**.
3. On yes: `git tag -a v<version> -m "v<version>"` then `git push origin v<version>`.
4. A GitHub release is created only when asked: `gh release create v<version> --generate-notes`.

Print the tag URL in one line and stop.
