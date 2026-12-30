---
name: status
description: Show where the team's work stands — open issues and PRs per person, what is blocked on whom, which PRs wait for review, and which planned issues nobody holds. Read-only. Use for a standup, before picking what to build next, or when asking who has what. Use as `/slyno:status`, `/slyno:status @me`, or `/slyno:status <login>`.
user-invocable: true
arguments: login or @me (optional)
allowed-tools: Bash(gh:*), Bash(git:*)
---

# Status

A read-only picture of the repo's work, grouped by person. It changes nothing and posts nothing.

## What it reads

Two queries, both read-only:
```bash
gh api graphql -f query='{viewer{login} repository(owner:"<owner>",name:"<repo>"){issues(states:OPEN,first:100){nodes{number title labels(first:10){nodes{name}} assignees(first:5){nodes{login}} blockedBy(first:20){nodes{number state}}}} pullRequests(states:OPEN,first:50){nodes{number title isDraft author{login} reviewDecision reviewRequests(first:10){nodes{requestedReviewer{... on User{login}}}} headRefName}}}}'
gh pr list --state merged --limit 10 --json number,title,author,mergedAt
```

## What it prints

Sections in this order, each omitted when empty. One line per item — number, title, then only what matters:

1. **In flight, per person** — their open issues (by label: `ready`, `planning`, `idea`) and their open PRs with draft, review and CI state. With a login argument, only that person.
2. **Waiting on review** — open PRs that are not drafts and have no approving review, and who was asked.
3. **Blocked** — each open issue with an open blocked-by, named with its blocker and the blocker's holder, so a blocked person sees whom to ask.
4. **Unassigned** — open `ready` and `planning` issues nobody holds, the pool `/slyno:work-issue` and `/slyno:plan` draw from.
5. **Just merged** — the last few merged PRs and who shipped them.

With `@me`, the same sections cut to the viewer, ending with the one thing most worth doing next: a review that waits on them, then their `ready` issue with no blocker.

Never invent a state a query did not return — an unknown review state is shown as unknown. Stop after printing; offer nothing.
