# Meetings

Newest first. Decisions only — not a chat summary. One entry per planning (Tue) and review (Fri).

## 2026-09-16 (Wed) — Sprint 3: roles and dates

Decided:
- Scope: we build the "door" only — menu item → titled empty screen → ESC back. Screen contents come from the owning team (Ship Variety, Currency + Item, Records). Settings is the exception: we build its contents.
- Roles (self-selected):
  1. Menu framework — Hyeokjun
  2. Settings UI — Yongtae
  3. Mouse support — Myeongho
  4. Shop shell — Junwoo
  5. Achievements shell — Junhyeok
  6. Ship select shell — Taehyun
  7. Key hints + exit confirmation — Jaeone
  8. Docs & wiki — Changyong
- Dates: framework merged to fork by Fri 9/18. All tasks done and one upstream PR by Mon 9/21.
- Tasks 2–7 start only after the framework is merged. Until then: run the game, read `Core` → `TitleScreen` → `DrawManager`.
- Shared rules (CONTRIBUTING, PR template, CI) merged to upstream as #20. Slack channel `#team9-main-menu` created; PR notifications subscribed.

Owners: Byeongjoo (leader, CI, leaders' channel), Yongtae (upstream access).

Open questions:
- `MenuItem` fields — Hyeokjun posts a proposal on Slack before Thursday.
- `teams/HelloWorld.md` role table is outdated — Changyong's first PR.
