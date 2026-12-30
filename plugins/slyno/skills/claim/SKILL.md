---
name: claim
description: Take an issue or hand it to a teammate — checks who owns it and whether a branch or PR already exists before assigning, and leaves a hand-off comment pointing the next person at the plan. Use before starting work on an issue someone may hold, when passing a half-walked plan or a build to someone else, or when asking who has what. Use as `/slyno:claim <number>` or `/slyno:claim <number> --to <login>`.
user-invocable: true
arguments: issue number, optionally --to <login>
allowed-tools: Read, Bash(gh:*), Bash(git:*)
---

# Claim

On a team an issue has one owner at a time. Landing assigns each issue to the person who planned it; this skill moves that ownership on purpose, so nobody builds what a teammate already holds and nobody inherits work with no trail.

**Never reassign silently.** Taking an issue from someone, or giving one away, changes who is expected to ship it. The only assignment made without asking is to an issue nobody holds.

## What it reads

One call carries everything the decision needs:
```bash
gh issue view <n> --json number,title,state,labels,assignees,comments
gh issue develop --list <n>
gh pr list --search "<n> in:body" --state open --json number,title,author,headRefName
```
Plus the issue's blocked-by, as `/slyno:work-issue` checks it. A `<!-- tree -->` comment means a plan exists behind the issue.

## `/slyno:claim <n>` — take it

1. **Closed** → say so and stop.
2. **Report who holds it and what exists** in one short block: assignees, any linked branch, any open PR with its author, any blocker.
3. **Decide by what it found:**
   - **Unassigned, no branch, no PR** → assign it: `gh issue edit <n> --add-assignee "@me"`. Print the URL and stop.
   - **Already yours** → say so and stop.
   - **Assigned to someone else, or a branch or PR exists** → stop and put the choice to the user, recommending to ask the holder first: *take it over* (assign you, remove them, leave a hand-off comment), *work beside them* (add you, keep them), or *leave it*. A branch or PR by someone else is never built on top of without the user's yes.
4. **Taking over** → `gh issue edit <n> --add-assignee "@me" --remove-assignee <login>`, then a comment naming the previous holder and where the work stands (*The hand-off comment*).

## `/slyno:claim <n> --to <login>` — hand it over

1. Confirm `<login>` can be assigned (`gh api repos/{owner}/{repo}/assignees/<login>` returns 204). If not, say so and stop.
2. **A plan only on this machine** — a tree file for this issue under `.claude/trees/` that was never landed or shared — is lost to the next person. Say so and recommend `/slyno:plan <n>` with `pause`, which shares it, before handing over.
3. `gh issue edit <n> --add-assignee <login> --remove-assignee "@me"`, then the hand-off comment.

## The hand-off comment

Written for someone cold, from what was read, never from memory:

```markdown
Handed to @<login> by @<previous>.

- Plan: the `<!-- tree -->` comment above is the contract; resume it with `/slyno:plan <n>`.
- Branch: `<name>`, <N> commits ahead of the default branch — or: none yet.
- PR: #<m> — or: none.
- Open questions: <ids and titles from the tree comment> — or: none.
```

A line with nothing to say is omitted. Print the issue URL in one line and stop.
