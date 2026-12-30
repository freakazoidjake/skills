# skills

A collection of skills to help with building software.

## Install

```
/plugin marketplace add SlynoSolutions/skills
/plugin install slyno@slyno
```

Skills are invoked as `/slyno:<skill>`.

## How they fit together

The skills form a lifecycle: **ground → plan → build → review → sync**. Planning and building never chain in one context — every path from an issue to code runs through `/slyno:work-issue`, the single build loop. `/slyno:plan` is that stage — every walk ends in GitHub issues.

| Type | Skill | What it's for |
|---|---|---|
| Grounding | [`audit-context`](#audit-context) | Stress-test terms, land glossary changes and ADRs as issues |
| Planning | [`plan`](#plan) | Durable decision tree that lands a plan as GitHub issues |
| Planning | [`quick-issue`](#quick-issue) | Capture a finding or an idea mid-session in one shot |
| Building | [`work-issue`](#work-issue) | The build loop, from a `ready` issue to PR |
| Building | [`quick-code`](#quick-code) | A loose build with no issue, from idea to PR |
| Review | [`audit-conventions`](#audit-conventions) | Sweep code for drift from existing precedent |
| Review | [`review-pr`](#review-pr) | Review a teammate's PR against the repo's written rules |
| Review | [`address-review`](#address-review) | Triage and fix review comments on your own PR |
| Team | [`claim`](#claim) | Take an issue or hand it to a teammate, with a trail |
| Team | [`status`](#status) | Who has what, what is blocked, what waits for review |
| Utility | [`release`](#release) | Version PR, then a tag on its merge commit |
| Utility | [`sync-default`](#sync-default) | Back to the default branch after a merge |

---

## Grounding

### audit-context

Audit project context and domain language — stress-test terminology against the codebase and the glossary, and land the glossary changes and ADR-worthy decisions as issues through `plan`. It changes nothing itself, so it can run again any time. Use to ground a repo that has no `CONTEXT.md` yet (it drafts a first glossary from the domain layer), or when terms conflict and you're introducing new concepts.

**Usage:** `/slyno:audit-context`

---

## Planning

### plan

Keep a durable decision tree for a software planning conversation. One question per turn with a recommended answer, and every decision, open branch and parked item flushed to `<repo>/.claude/trees/<slug>.md` — a file that survives `/clear`, so a capped question list never costs a branch. Always asks before resuming an existing tree, and adopts whatever the current conversation has already settled. `pause` can share the tree as a draft issue so teammates see what is being planned, and `/slyno:plan <n>` resumes it from any machine. A finished walk lands on GitHub — one issue per item, each carrying its part of the tree in a comment — or, on your ask, as one artifact page with the full tree at the bottom, and the local file is deleted; each issue builds with `/slyno:work-issue <n>`.

**Usage:** `/slyno:plan`, `/slyno:plan <number>` to resume from an issue, `/slyno:plan <artifact-url>` to resume from an artifact, or just talk — `pause` preps for a cold resume, `share` pauses and shares the draft, `skip` parks a branch, `new` starts a fresh one.

### quick-issue

Capture a finding or an idea in one shot from the current session — no exploration, no clarifiers, no approval gate. It picks the label itself: a `planning` issue by default, a real thing to do, walked and built soon-ish via `/slyno:plan <number>`; an `idea` issue when you say idea or it's vague — any size, from a UI tweak to a hosting move, and it may never be done. `/slyno:plan` offers a ranked pick of open `planning` and `idea` issues on invoke, walks one when picked, and closes it when the walk lands.

**Usage:** `/slyno:quick-issue` or `/slyno:quick-issue <one-liner>`

---

## Building

### work-issue

The build loop, and the only one — grill the decisions code can't answer per increment, build it, show it in the project's harness, react, iterate, ship a PR. Auto-branches at the first line of code. A `ready` issue's Definition of Done is the contract; a not-ready one goes back to `/slyno:plan <n>`.

**Usage:**
- `/slyno:work-issue` — pick the next `ready` issue
- `/slyno:work-issue <number>` — build that issue

### quick-code

A loose build with no issue behind it — grill, build, show, react, iterate, ship a PR. For prototypes, POCs and UI ideas you only discover by building. Posts its own approach gate, then runs `/slyno:work-issue`'s build loop, reviews and PR included.

**Usage:**
- `/slyno:quick-code` — pick up the current conversation
- `/slyno:quick-code <title>` — start fresh

---

## Review

### audit-conventions

Sweep code against the precedent already in the repo — for each construct, find the closest existing implementation and report where the new code drifts from it. Use before writing a new surface, after a build lands, or when you suspect drift in DTO shapes, naming, route shapes, error wording, or domain language. Reports; never codifies.

**Usage:** `/slyno:audit-conventions`

### review-pr

Review a teammate's pull request against the repo's own written rules — `CLAUDE.md`, the rule files that match the touched paths, `CONTEXT.md` and ADRs — and the Definition of Done of the issue it closes. Findings are leads checked for reachability before they are reported, and it can pull the branch and run it. It reports in chat and posts to GitHub only when you ask.

**Usage:** `/slyno:review-pr <number>`

### address-review

Work through review comments on your own PR. Each comment is checked against the code and the issue's contract, then fixed, answered with a cited reason, or put to you if it asks for more than the contract. Fixes are pushed; replies are drafted and posted only on your yes, and threads are never resolved for the reviewer.

**Usage:** `/slyno:address-review` or `/slyno:address-review <number>`

---

## Team

### claim

Take an issue or hand it to a teammate. It checks who holds it and whether a branch or PR already exists before assigning, never reassigns silently, and leaves a hand-off comment pointing the next person at the plan's tree comment, branch and open questions.

**Usage:** `/slyno:claim <number>` or `/slyno:claim <number> --to <login>`

### status

A read-only picture of the repo's work by person: open issues and PRs in flight, PRs waiting for review, issues blocked and on whom, planned issues nobody holds, and what just merged. `@me` cuts it to you and ends with the next most useful thing to do.

**Usage:** `/slyno:status`, `/slyno:status @me` or `/slyno:status <login>`

---

## Utility

### release

Cut a release in the repo's own two steps — one PR that sets the version, then a tag on its merge commit. It checks the default branch is clean and green first, never merges, and asks before pushing the tag.

**Usage:** `/slyno:release <version>`


### sync-default

Switch to the default branch and pull latest after a PR has been merged.

**Usage:** `/slyno:sync-default`

---

## Team config

Skills assign every issue they create to the person running them, and share a plan draft only when asked. A repo changes that with a `## Slyno` section in its `CLAUDE.md`:

```markdown
## Slyno

- assign: self
- share-drafts: ask
```

| Key | Values | Effect |
|---|---|---|
| `assign` | `self` (default), `none` | `self` assigns each issue `plan` and `quick-issue` create to whoever ran them; `none` leaves them unassigned |
| `share-drafts` | `ask` (default), `pause` | `pause` makes every `/slyno:plan` `pause` share the draft without asking |

Label names (`ready`, `planning`, `idea`) are not configurable.

---

## Per-project skills

To use a skill in a specific repo instead of globally:

```bash
cp -r plugins/slyno/skills/work-issue /path/to/your/project/.claude/skills/
```
