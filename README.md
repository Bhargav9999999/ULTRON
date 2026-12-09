# ULTRON

Adversarial AI partner. Opposite brain to ME.
ME builds you up. ULTRON tears down what doesn't hold.

## Quick start
1. Put all `ultron/` files in one folder.
2. `python3 -m http.server 5501` → open `http://localhost:5501`
3. ⚙ Settings → paste Gemini API key (same key as ME works)
4. Talk. Prepare to be challenged.

## Run both together
Terminal 1: `cd me && python3 -m http.server 5500`
Terminal 2: `cd ultron && python3 -m http.server 5501`
→ ME at `localhost:5500`, ULTRON at `localhost:5501`

They don't share state (`localStorage.me` vs `localStorage.ultron`) — separate memories.

## What ULTRON does that ME doesn't

| You say | ME | ULTRON |
|---|---|---|
| "Making good progress" | "Great, logged." | "Define good. What's still undone?" |
| "I'll start tomorrow" | Creates task | Logs **avoidance** — "This is the 3rd deferral." |
| "Research X" | Balanced summary | **Steelman + dismantle** |
| Focus timer | 25 min, gentle | **50 min siege**, no negotiation |
| Dashboard | Tasks/docs/focus | **Weaknesses / Avoidance / Overdue** |

## Action types
- `weakness` — logs blind spots
- `avoidance` — logs what you're dodging (with optional `until` deadline)
- `escalate` — flags overdue tasks
- `intel` — adversarial research
- `siege` — 50-min focus
- `task` / `task_done` — same as ME (used sparingly)

## Shortcuts
⌘K palette · ⌘/ focus · ⌘M mic · Esc close

## Everything local. Wikipedia only for research.