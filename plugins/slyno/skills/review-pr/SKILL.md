---
name: review-pr
description: Review a teammate's pull request against the repo's own written rules — CLAUDE.md, rule files that match the touched paths, CONTEXT.md and ADRs — and optionally pull the branch and run it. Reports locally; posts to GitHub only when asked. Use when the user wants to review, check out, test or give feedback on a PR by number, URL or branch. Use as `/slyno:review-pr <number>`.
user-invocable: true
arguments: PR number, URL or branch
allowed-tools: Read, Grep, Glob, Bash(gh:*), Bash(git:*)
---

# Review PR

A reviewer who has read the rules the author was meant to follow. The repo's records say what is right here; general taste does not.

**Reports locally. Never posts a review, a comment or an approval to GitHub unless the user asks** — a review speaks for the person running this.

## 1. Read the PR

```bash
gh pr view <n> --json number,title,body,author,baseRefName,headRefName,files,closingIssuesReferences,reviews,statusCheckRollup
gh pr diff <n>
```

If the PR closes an issue, read it: its Definition of Done is what the PR is for, and a `<!-- tree -->` comment binds where the body is silent.

## 2. Load only the rules that apply

Read the repo's `CLAUDE.md`, `CONTEXT.md` and any ADR whose subject the diff touches. If the repo keeps rule files (`.claude/rules/`), read only those whose path scope matches a touched file — loading all of them buries the ones that matter. Name each rule file you loaded.

## 3. Review against them

Form your own list before reading anything else the PR carries (its description, earlier review comments), so what you find is checked against theirs and not echoed from it.

- **Contract** — does each Definition of Done line hold, and is anything built beyond them?
- **Rules** — a written rule broken, cited by file and line.
- **Precedent** — a new shape where a sibling exists, with the sibling's `file:line`. The closest sibling by `git log` is the current house style.
- **Correctness** — a path a user can reach that gives a wrong result, traced from caller to the line.
- **Tests** — logic, calculations, state, security and data integrity covered where the repo's tests cover the like.

**A finding is a lead until it passes four questions, and the default is drop:** is it reachable, does a user see it, is it already decided by a rule or the contract, and is it more than taste? A style preference the repo does not write down is not a finding.

## 4. Optionally run it

Only when asked, or when a behaviour cannot be judged from the diff. Check out without disturbing local work:
```bash
git fetch origin pull/<n>/head:review-pr-<n>
git switch review-pr-<n>
```
Run it in the project's harness — see `/slyno:work-issue`'s step on showing it. Switch back and leave the branch for the user to delete.

## 5. Report

In chat, in this order, an empty section omitted:

1. **Verdict** — one line: ready to merge, changes needed, or a question for the author.
2. **Findings**, numbered, each with `file:line`, the rule or sibling it rests on, and what the author would change.
3. **Dropped** — leads you checked and discarded, one line each, so the user sees the check ran.
4. **Not verified** — what you could not run or trace.

End by offering to post it, as a review with the findings as inline comments, and wait for a yes.
