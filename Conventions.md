# Conventions — branch · commit · PR · review

`CONTRIBUTING.md` in the repo is the source. This page is the short version.

## Branch
- `main` is protected. No direct push. PRs only.
- One feature = one branch: `hello-world/<feature>` (lowercase, hyphens)
- Delete the branch after merge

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
- Squash and merge → delete branch

## Review — Pn rule
Start every comment with a priority tag so the author knows what is required.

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
