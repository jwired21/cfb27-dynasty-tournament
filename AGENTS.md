# CFB27 Dynasty Tournament — agent rules

## What this is

Single-file offline HTML/CSS/JS app (`src/index.html`) that generates a World Cup–style college football warmup tournament for dynasty friends (default: Jonathon, Jason, Jeremy).

## Source of truth

1. **Working code:** `src/index.html` (edit this)
2. **Codex baseline (read-only):** `reference/codex-cfb27-dynasty-tournament.html`
3. **Full product spec:** `reference/recreation-prompt.txt`

Prefer improving `src/index.html` over rewriting unless the user asks for a clean rebuild.

## Product requirements (must preserve)

### Sides & data

- **Power Four:** ACC, Big Ten, Big 12, SEC (+ Notre Dame treated as Power Four side)
- **Rest of FBS:** American, CUSA, MAC, Mountain West, Pac-12, Sun Belt, remaining independents
- Teams/conferences should match **2026 FBS** membership as closely as practical

### Controls

- Editable player list (comma-separated)
- Pools per side
- Teams per pool (**2–6**)
- Single / double round robin
- Teams advancing per pool
- **Force rivalries** toggle
- **Same-conference pools** toggle (off = mix within the same side only)
- **Bracket view** toggle (layout only; do not rebuild tournament when toggling view)
- Optional: **solo / vs computer** mode
- Generate Cup / Clear Results

### Pool rules

- Default: same-conference pools; avoid repeating a conference on a side when possible
- Mixed mode: mix only within Power Four, and only within Rest of FBS (both sides must respect the toggle)
- No duplicate teams across pools unless unavoidable
- Rivalry force: maximize rivalry matchups; label games (e.g. `Game 1: Iron Bowl`); gold/highlight rivalry cards

### Scheduling & fairness

- Round robin pool play; random controllers per game
- Balance **games played** across human players
- Balance **home / away** assignments across players
- Track per player: W-L total, home W-L, away W-L
- Championship / final pairing should favor stronger **user records** when that logic exists

### UI

- Sports tournament dashboard (ESPN-ish), not a bland form
- Panels: Power Four pools, Rest of FBS pools, User Records, Advancement, Knockout Bracket
- Summary ticker after generation
- Offline, no external dependencies

## Engineering conventions

- Keep the app a **single offline HTML file** unless the user asks to split modules
- Vanilla JS only
- After logic changes: smoke-test generate → enter scores → advance → bracket
- Do not overwrite `reference/` files
- Prefer small, testable changes; call out behavior changes in the response

## When rebuilding from scratch

Use `reference/recreation-prompt.txt` plus the “later features” notes in the README, then replace `src/index.html` with the new implementation. Keep the Codex file under `reference/` for diffing.
