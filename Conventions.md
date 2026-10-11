# Conventions — branch · commit · PR · review

`CONTRIBUTING.md` in the repo is the source. This page is the short version.

## Branch
- `main` is protected. No direct push. PRs only.
- One feature = one branch: `hello-world/<feature>` (lowercase, hyphens)
- The branch is deleted automatically after merge

## Commit
```
<type>: <what you did>      ← max 50 chars, English, imperative (add, fix)

<why>                       ← optional, wrap at 72

Closes #12                  ← optional, related issue
```
Types: `feat` `fix` `refactor` `docs` `test` `ci` `chore` `style`

- If the subject needs "and", split the commit
- Run `git config commit.template .gitmessage.txt` once and the format appears when you commit

## PR
- One feature, under ~400 changed lines
- Fill the template. Screenshot if anything on screen changed
- Base = **our fork `main`**. Upstream only when a requirement is done and the leaders' channel knows
- Merge latest `main` into your branch before asking for review. PRs with conflicts are not reviewed
- Request 1–2 reviewers, not everyone
- Click **Enable auto-merge** (squash). It merges once approved and CI is green, and the branch is deleted automatically
- **Upstream PR title:** `type(requirement): subject` — e.g. `feat(main-menu): menu item list and screen shells`. Nine teams share one PR list; the scope says whose it is
- **Upstream PR body:** template as usual. If it needs another team's PR first, first line is `Depends on: <upstream PR #>`

The template appears automatically when you open a PR on our fork. Fill what applies, delete what doesn't — **except the Checklist, which always stays.** A finished one looks like this:

```
docs: add upstream PR title and dependency rule        ← title

## What
Add the upstream PR title and dependency rule to CONTRIBUTING and the PR template checklist.

## Why
Nine teams share one upstream PR list. A `type(requirement):` title shows which team a PR belongs to.

## Changes
- `CONTRIBUTING.md`: one line under Pull requests
- `.github/pull_request_template.md`: one checklist item

## How to test
Docs only. Open the files and read the added lines.

## Checklist
- [x] Branch is `<team>/<feature>` and based on latest `main`
- [x] One feature per PR, under ~400 changed lines
- [x] CI is green
- [ ] Touches `DrawManager` / `Core` / `GameScreen`? → explained above   ← n/a, leave unchecked
- [ ] I ran the game after my change                                     ← n/a
```

For a code PR, **How to test** is what to press to see the change, and **Screenshots** is required.
Checkboxes can be ticked after the PR is open — click them in the description.

## Review — Pn rule
Start every comment with a priority tag so the author knows what is required.

**Copilot review** runs on every PR. Treat it like any other reviewer: fix what is right, ignore what is wrong.
Never click **Apply Suggestion** or **Fix with Copilot** — that commit gets a Copilot co-author line. Fix locally, commit with our format, push.

| Tag | Meaning | Reviewer action |
|---|---|---|
| **P1** | Must fix — breaks behaviour or a rule | Request changes |
| **P2** | Should fix — strong recommendation | Request changes |
| **P3** | Consider — fix now or leave a note | Comment |
| **P4** | Optional | Approve |
| **P5** | Nit / opinion | Approve |

Check in this order: ① does it run ② does it touch shared files more than needed ③ consistent with existing code ④ naming

**When you approve, write one line about what you checked.** "LGTM" alone is not a review.

## Shared files — be careful
`DrawManager.java` · `Core.java` · `GameScreen.java` are used by all 9 teams.
If you change them: say so in the PR, and the menu-framework owner (Junwoo) must review.

## Definition of Done
- CI green, game runs
- Reviewed and approved
- (screen work) reachable from the menu, ESC goes back
- Wiki updated if behaviour changed
