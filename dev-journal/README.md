# Dev journal

A running log of notable **visual / UX changes** to [rtslab](https://github.com/theurgistic/rtslab),
kept here in the galleries repo alongside the unit turntables. One
self-contained HTML page per change, so we can pull up how the game looked
and felt at each step. It's easy to forget how fast this moves; this is the
receipt.

## How it works

- Each entry is a single, self-contained HTML file named
  `YYYY-MM-DD-<slug>.html`. Screenshots are embedded as `data:` URIs so the
  page works offline and needs no assets alongside it.
- Every screenshot is a **real render from the running game** (usually
  captured by a `--*shot` dev harness), never a mockup.
- [`index.html`](index.html) lists the entries, newest first. Add a card
  there when you add an entry.
- Served as part of the GitHub Pages site (linked from the gallery root).

## Adding an entry

The trigger is **right before merging a feature to `main`** in the `rtslab`
repo — its `CLAUDE.md` (Conventions) tells the agent to *suggest* an entry
then, not do it automatically. When Nick says yes:

1. Capture fresh screenshots of the feature from the running game.
2. Write `dev-journal/YYYY-MM-DD-<slug>.html` here (embed the images).
3. Add a card for it to `index.html`.
4. Commit + push this repo.

## Entries

- **2026-08-08 — The bot plays itself: `--aivsai` spectator mode**
  ([`2026-08-08-ai-vs-ai-spectator.html`](2026-08-08-ai-vs-ai-spectator.html))
  — a brain on both seats and no player at all: the bot banks toward its tier
  unlock, masses a wave, and A-moves it into the enemy base. Plus the director
  camera that had to exist once nobody was driving — contested-neighbourhood
  scoring with a dwell timer and switch margin. Shots pulled from a
  `--write-movie` capture.

- **2026-07-17 — Deck-building v1: pick your deck, then tech into it**
  ([`2026-07-17-deck-building-v1.html`](2026-07-17-deck-building-v1.html))
  — the deck system lands: pre-queue picker (2 units × 3 tiers, unlimited
  time, saved locally), slot-based training on Q/W · E/R · D/F, timed paid
  tier research (15s/20s) with public start/finish announcements, the
  placeholder Titan, and protocol v4 carrying decks over the wire.

- **2026-07-17 — Audio integration v1: the game learns to make noise**
  ([`2026-07-17-audio-integration.html`](2026-07-17-audio-integration.html))
  — the event-driven audio system: AudioManager event registry with
  choke/overlap policies, positional battle sounds, espeak-ng-synthesized
  unit voices (five talking units), under-attack warning, Basilisk siege
  sound kit, and a Steam-clean licensing story. Embedded audio players
  instead of screenshots.

- **2026-07-17 — The Basilisk: siege modes land**
  ([`2026-07-17-basilisk-siege-tank.html`](2026-07-17-basilisk-siege-tank.html))
  — first brand-new unit on three new generalized systems: unit modes
  (Q/W siege toggle, deploy clip both ways), damage kinds, and splash
  (locked-impact ground shells, friendly fire, radius-true blast ring).

- **2026-07-14 — Selection panel redesign**
  ([`2026-07-14-info-panel-redesign.html`](2026-07-14-info-panel-redesign.html))
  — replaced the text-button info panel with SC2-style command + stats
  panels (portrait train grid, hotkey badges, tin/juice/supply cost chips,
  per-type count tiles, live-rendered unit portraits).
- **2026-07-11 – 14 — Inaugural / the story so far**
  ([`2026-07-11-the-story-so-far.html`](2026-07-11-the-story-so-far.html))
  — retrospective catch-up covering everything before the first entry: the
  modes, a day-by-day timeline of the first four days, the determinism +
  art-pipeline architecture, and the unit roster.
