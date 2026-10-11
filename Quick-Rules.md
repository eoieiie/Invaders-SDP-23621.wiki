# Quick Rules

The three things you have to remember. Everything else is checked for you.

## 1. Start from a fresh main

```bash
git checkout main && git pull
git checkout -b hello-world/<what-you-are-doing>
```

## 2. Open a pull request to our fork

- Base is **eoieiie/Invaders-SDP-23621**, not oh-gnues.
- Fill in the template. How to test is the part reviewers actually use.
- Click **Enable auto-merge**. It merges itself once it is approved and green.

## 3. Fix your own conflicts

If GitHub says your branch has conflicts:

```bash
git checkout main && git pull
git checkout <your-branch>
git merge main
```

Keep both sides where they are both needed, compile, run the game, push.

---

## What the tools check, so you don't have to

| You used to have to remember | Now |
|---|---|
| Title format `type: subject` | **title** check fails the PR |
| It compiles | **build** check, required |
| It actually starts, no crash | **smoke** check runs the game, required |
| Who to ask for review | **CODEOWNERS** adds them |
| Chasing a reviewer | the reminder bot pings them after 6 hours |
| Pressing merge after approval | **auto-merge** |
| Deleting the branch | automatic |
| Not pushing to main | blocked |

Upstream is handled by our access holder. You don't need to do anything there.

The full reasoning behind each rule is in [[Git‐Workflow‐Plan]].
