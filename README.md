# CFB27 Dynasty Tournament (Grok edition)

World Cup–style warmup tournament for a College Football 27 Dynasty with friends.

This is the **Grok Build** home for the app you originally built in **OpenAI Codex**.

## Quick start

```bash
cd ~/Documents/Grok/cfb27-dynasty-tournament
open src/index.html          # use in browser
grok                        # edit / improve with Grok Build
```

Or start Grok with a first task:

```bash
cd ~/Documents/Grok/cfb27-dynasty-tournament
grok "Read AGENTS.md and src/index.html. Summarize what works and what could improve."
```

## Layout

| Path | Purpose |
|------|---------|
| `src/index.html` | **Live app** — edit this |
| `reference/codex-cfb27-dynasty-tournament.html` | Frozen Codex snapshot (don’t edit) |
| `reference/recreation-prompt.txt` | Spec Codex wrote for rebuilding from scratch |
| `AGENTS.md` | Project rules for Grok (and compatible agents) |

## Origin (Codex)

- Codex session: **Build round robin playoff app**
- Codex output: `~/Documents/Codex/2026-06-22/i-w/outputs/cfb27-dynasty-tournament.html`
- Players: Jonathon, Jason, Jeremy
- Format: Power Four vs Rest of FBS pools → knockout bracket

## Typical Grok prompts

```
Fix home/away balance so each player gets similar H/A games.
Add solo mode: me vs computer controllers.
When Force Rivalries is on, show rivalry name on every rivalry game card.
Refactor index.html into clearer sections without changing behavior.
Rebuild from reference/recreation-prompt.txt into a cleaner Grok version.
```
