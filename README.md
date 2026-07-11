# CFB27 Dynasty Tournament (Grok edition)

World Cup–style warmup tournament for a College Football 27 Dynasty with friends.

**Clean rebuild** from the Codex product spec (not a copy-paste of the Codex HTML). Logic and UI were rewritten as a Grok-native single file.

## Play online

**Live site:** https://jwired21.github.io/cfb27-dynasty-tournament/

Works on phone, tablet, or any computer. Tournament data is stored in that browser only — use **Share Code / Import Code** to move a tournament between devices.

## Quick start (local)

```bash
cd ~/Documents/Grok/cfb27-dynasty-tournament
open src/index.html   # play in browser
grok                  # iterate with Grok Build
```

## Features

- Power Four vs Rest of FBS pools → side knockouts → **Dynasty Cup Final**
- Same-conference or mixed pools (mixed works on **both** sides)
- Force rivalries + rivalry game titles (e.g. Iron Bowl)
- Balanced controllers and home/away across players
- User records: overall + home/away W-L
- Championship controllers from top two user records
- Bracket list vs full **bracket board** view
- Solo vs computer mode
- Editable hero blurb
- ESPN-style dark dashboard UI
- 2026 FBS data; Notre Dame on Power Four side
- **Save / Load** (browser localStorage)
- **Share Code / Import Code** (copy-paste tournament state between friends)
- **Export Schedule** (downloadable text)
- **Score entry** on pool & knockout games (auto-picks winner when scores differ)
- **Manual controller override** (dropdowns per game; swaps if both sides pick the same player)
- **Trophy Cabinet** (local history of Dynasty Cup champions)
- **Sim Remaining Pool** for quick testing
- Progress bars + champion banner
- Sit-out labels on each game

## Layout

| Path | Purpose |
|------|---------|
| `src/index.html` | **Edit this** — source of truth |
| `docs/index.html` | **GitHub Pages** publish copy (keep in sync when you change the app) |
| `reference/codex-cfb27-dynasty-tournament.html` | Frozen Codex snapshot |
| `reference/recreation-prompt.txt` | Original rebuild spec |
| `reference/post-prompt-features.md` | Features added after that prompt |
| `AGENTS.md` | Project rules for agents |

After editing `src/index.html`, copy it to Pages before committing:

```bash
cp src/index.html docs/index.html
```

## Origin

- Codex session: **Build round robin playoff app**
- Original file: `~/Documents/Codex/2026-06-22/i-w/outputs/cfb27-dynasty-tournament.html`
