# Setup — do this once

## 1. JDK 17
```bash
brew install --cask temurin@17
java -version        # should print 17.x
```

## 2. Clone
```bash
git clone https://github.com/eoieiie/Invaders-SDP-23621.git
cd Invaders-SDP-23621
git remote add upstream https://github.com/oh-gnues/Invaders-SDP-23621.git
git config commit.template .gitmessage.txt
```

## 3. Font (important)
`res/font.ttf` is not in git (license). Without it the game still runs, but text is drawn in a plain default font instead of the pixel font.
Get `font.ttf` from the pinned message in our Slack channel and put it in `res/`.
Do not commit it — `.gitignore` already blocks it.

## 4. Run
```bash
javac -d bin $(find src -name "*.java") && java -cp bin:res engine.Core
```
If the game window opens, you are ready. `bin/` is ignored by git.

## 5. IDE
- **IntelliJ** (recommended by the professor): Open → project folder → `src/engine/Core.java` → ▶ next to `main`.
  Check that the working directory is the project root, or `res/` will not be found.
- VS Code / Antigravity: install "Extension Pack for Java", then the same.

## 6. Opening a PR (the one thing people get wrong)
GitHub defaults the PR target to the upstream repo. Always check **base repository = eoieiie/…**.
Shortcut — open this URL with your branch name and the base is already correct:
```
https://github.com/eoieiie/Invaders-SDP-23621/compare/main...hello-world/<your-branch>
```
Sanity check before you click Create: the bottom of the page should say **1 commit** (yours), not 2+.

## Common problems
| Symptom | Cause | Fix |
|---|---|---|
| Plain font instead of the pixel font | `res/font.ttf` missing | Step 3 |
| `res/graphics` not found | IDE working directory is not the project root | Run config → working directory = project root |
| `git push` to main rejected | main is protected | Make a branch and open a PR |
| `.idea/` or `.vscode/` shows in `git status` | You have not pulled the latest `.gitignore` | `git pull` |
