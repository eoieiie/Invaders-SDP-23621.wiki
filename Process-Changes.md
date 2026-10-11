# Process Changes

Every change to how we work, newest first. Each one says what we did before, what we do now, why, and where it happened.

The other pages only show the current rules. This page is where the history lives. The wiki also keeps every old version of every page under Revisions.

---

## 11 October

### The font is in the repository
- **Before:** `res/font.ttf` was gitignored for licence reasons. Everyone had to get it from Slack, and anyone who didn't, including CI and the jar, had no font at all.
- **Now:** Silkscreen, an openly licensed pixel font, is committed under `res/silkscreen/`. A fresh clone, CI and the released jar all have it.
- **Why:** the missing font caused the crash in #60, and every team was hitting some version of it. Fixing it in our fork alone would have left the other eight teams with the same problem, so we proposed in the leaders' channel to switch to a font that can be committed, and asked that the file itself be committed and the ignore rule lifted, since that is the part that fixes it for everyone. The Visual Effects team implemented it.
- **See:** #60, #61, upstream #136, #68

### Approved pull requests merge themselves
- **Before:** after approval, the author had to come back and press merge.
- **Now:** auto-merge. Click Enable auto-merge when you open the PR.
- **Why:** we measured it. Opening a PR to getting approved took 8 hours on average, but approved to merged took 16. Nothing happens in those 16 hours. One PR sat approved for a week.
- **See:** #31, #21

### CI checks that the game actually starts
- **Before:** CI only compiled. A missing font made the game crash on its first frame, and it still passed.
- **Now:** a required **smoke** check runs the game for 10 seconds and fails on any exception.
- **Why:** compiling is not the same as running, and week 9 needs the whole game running. The check went red on the crash and green once it was fixed, which is how we know it works.
- **See:** #60, #61

### Reviewers get reminded automatically
- **Before:** if a review sat for a day, someone had to chase it.
- **Now:** a bot comments on the PR when a review request is 6 hours old.
- **See:** #52

### A missing font no longer means a white screen
- **Before:** Setup said "without the font the game shows a white screen".
- **Now:** the game falls back to a default font and keeps running.
- **Why:** the "white screen" was actually a crash. The window stayed open after the main thread died.
- **See:** #60

### One page of rules
- **Before:** the only reference was the full workflow plan, about 220 lines.
- **Now:** [[Quick-Rules]] lists the three things you have to remember. Everything else is checked by a tool.
- **Why:** feedback from our week 6 presentation was that nine people cannot follow rules that long.

---

## 9 October

### Sync pull requests use a merge commit
- **Before:** every PR into our main was squashed.
- **Now:** a PR that brings in upstream changes is merged with a merge commit.
- **Why:** squashing gives upstream's commits new hashes, so our fork kept showing as behind and the next sync hit the same conflict again.
- **See:** #59

---

## 6 and 7 October

### PR titles are checked
- **Before:** title format was something reviewers had to notice.
- **Now:** a check fails the PR if the title isn't `type: subject`.
- **Why:** the title becomes the commit on main, and two had already gone in too long.
- **See:** #47, #12, #23

### Every team is listed in CODEOWNERS
- **Before:** only our own files had owners.
- **Now:** every team's access holder is in the file, with their likely files sketched in.
- **Why:** another team rewrote our achievements screen without us seeing it first, and it came back to us as a sync conflict.
- **See:** #50, upstream #99

### "Require branches to be up to date" turned off
- **Before:** on. Every merge made every other open PR out of date.
- **Now:** off. The required checks still run on every PR.
- **Why:** with five PRs open, each merge forced four people to update and wait for CI again.

---

## 15 to 21 September

The first week. These are also in section 7 of [[Git‐Workflow‐Plan]].

- **Upstream merges keep each author's commits.** Squashing there would have put four people's work under one name. *(upstream #20, #22)*
- **Screen return codes come from one table.** Two people were about to use the same number. *(#6)*
- **Upstream PRs come from a frozen branch, not from main.** An open PR from main silently picked up the next merge. *(upstream #22, #23)*
- **No develop branch.** Our fork's main already does that job.
- **A shared helper draws screen titles.** One review comment applied to every screen. *(#9, #10)*
- **Tasks live in GitHub Issues.** People were asking in chat who was doing what. *(#14 to #20)*
