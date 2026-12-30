---
name: address-review
description: Work through the review comments on your own pull request — triage each against the code and the contract, fix what holds, push, and draft replies for what doesn't. Replies post only on the user's yes. Use when a teammate has reviewed your PR. Use as `/slyno:address-review` for the current branch's PR, or `/slyno:address-review <number>`.
user-invocable: true
arguments: PR number (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(gh:*), Bash(git:*), Bash(dotnet build:*), Bash(dotnet test:*)
---

# Address Review

A reviewer reads the diff and not the contract, so a comment is a lead, not an order. Each one is checked against the code and the issue before anything changes.

**Pushing fixes to your own PR branch is the job. Replying, resolving a thread and requesting re-review speak for you, so they wait for a yes.**

## 1. Read every comment

```bash
gh pr view <n> --json number,title,headRefName,closingIssuesReferences,reviews,comments
gh api repos/{owner}/{repo}/pulls/<n>/comments
```

Check out the PR's branch if it is not current. Read the linked issue's Definition of Done and its `<!-- tree -->` comment first — decisions already made there are not reopened by a comment.

## 2. Triage each comment in the code

Give every comment exactly one outcome, checked against the code and not from memory:

- **Fix** — it names a real defect or a written rule broken, and the fix is within the PR's contract.
- **Already decided** — the contract, a tree decision or a rule says otherwise. Cite it.
- **Disagree** — the code is right and the reviewer's reading is wrong. Say why in a line.
- **Needs the user** — it asks for something beyond the contract (a new capability, a schema or API shape change) or is a judgement between two reasonable ways. Never decided here.

A comment that is taste with no rule behind it is a *Disagree* or a question to the user, never a silent change.

## 3. Show the triage before touching anything

One line per comment: who, where, the outcome and what you will do. Ask only about the *Needs the user* ones, one at a time with your recommendation first. Then proceed on the rest without waiting — fixing a confirmed defect needs no ask.

## 4. Fix and push

Apply each *Fix* in the project's style. A fix that changes a screen is re-shot in the project's harness and shown; a fix that changes a signature or what a method reads has its tests read again, not just re-run. Build and tests green, then one commit matching the repo's `git log` style and a push.

## 5. Draft the replies

Write one short reply per comment into a scratchpad file, in the reviewer's thread: what changed and where for a *Fix*, the cited reason for the others. Show them and ask before posting. On a yes, post with `gh api` to each thread; never resolve a thread — that is the reviewer's to close.

Print the PR URL and stop. Never request re-review or merge unasked.
