# Ultima Chess

**Offline · Private · Open** — a complete chess application in a single HTML file.

Play against your pick of engines, analyze games, train puzzles with spaced repetition, drill endgames, build an opening repertoire, and get engine-grounded coaching — with no account, no server, and (if you want) no internet at all.

Ultima Chess is free software licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE). You are free to use, study, modify and redistribute it.

---

## Table of contents

- [Quick start](#quick-start)
- [The engines](#the-engines)
- [Modes](#modes)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Data & privacy](#data--privacy)
- [Tech notes](#tech-notes)
- [License](#license)

## Quick start

1. Get `Index.html` — it is the entire app (UI, rules engine, built-in chess engine, puzzles, drills).
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari). Double-clicking works: it runs straight from disk, no web server needed.
3. Play.

No installation, no build step, no dependencies, no account. Put it on a USB stick, email it to yourself, keep it on an air-gapped machine — it keeps working.

**Tip:** for the strongest opponents (Stockfish), pick one of the Stockfish engines from the engine dropdown; those are downloaded from a public CDN the first time you select them, so they need a one-time internet connection. If you have no internet, just stay on **Ultima 1.0 (built-in)** — it lives inside the file.

## The engines

Pick any engine from the dropdown in the header. The selected engine powers play, analysis, review, hints, coaching and drills.

| Engine | Approx. strength | How it loads | Internet needed |
|---|---|---|---|
| **Stockfish 11** | ~3350 Elo | WASM build from CDN (~3.7 MB), automatic fallback to the self-contained asm.js build | Yes (one-time download) |
| **Stockfish 10** | ~3300 Elo | Self-contained asm.js build from CDN (~1.6 MB), three mirrors tried in turn | Yes (one-time download) |
| **Ultima 1.0** (built-in) | ~1900 Elo | Embedded in `Index.html` itself | **No — ever** |

- **Ultima 1.0 is the offline engine.** It is a complete chess engine written directly into the HTML file: alpha-beta search with iterative deepening, transposition table, killer moves, history heuristic, null-move pruning, quiescence search, and a tapered (midgame/endgame) piece-square evaluation. It runs in a Web Worker so the board and UI never freeze; in environments without worker support it falls back to the main thread and still yields to keep the UI responsive.
- **Stockfish builds** are fetched on demand from public CDNs (jsDelivr, cdnjs, unpkg), verified by querying the worker before use, and cached by your browser. If a download fails — you are offline, behind a firewall, or the CDN is down — the app simply stays on the built-in engine and keeps working.
- Strength in **Play** mode is set with the **Level 1–12** slider, whichever engine you chose: low levels play quickly and loosely, high levels think longer and play near their best.
- The built-in engine also accepts standard UCI-style commands (`position`, `go`, `stop`, `ucinewgame`, …) and includes a `perft` mode used by the project's own tests to validate its move generation.

## Modes

### Play
Play the engine as White or Black at level 1–12. Live evaluation bar, multi-line engine output, move list with navigation, **Undo**, **New game**, and a **Hint** (the engine's best move, which you can play with one click). Save any game as PGN, restore it later, or paste in PGN/FEN from elsewhere.

### Analysis
Browse any position move by move and watch the engine's evaluation and best lines update. On-board arrows show the engine's suggestions (toggleable in settings), including the principal variation for each line.

### Puzzles
A personal puzzle trainer with **SM-2 spaced repetition**: grade yourself after each solve, and puzzles resurface exactly when you are about to forget them. The tab badge shows how many are due today. Add puzzles manually (FEN + solution moves), or — after reviewing a game — turn every blunder and mistake of yours into a puzzle with one click.

### Review
Paste a PGN (or review the game you just played) and the engine walks through every move, classifying each one:

| Symbol | Meaning |
|---|---|
| `!!` | Brilliant |
| `!` | Great |
| — | Best / Excellent / Good |
| `?!` | Inaccuracy |
| `?` | Mistake |
| `??` | Blunder |

For every non-perfect move you also see what the engine preferred, so the review doubles as a lesson.

### Endgames
Six guided endgame drills with a goal and a technique tip for each: King + Queen vs King, King + Rook vs King, the Lucena position (build the bridge), King + Pawn vs King (win), King + two connected pawns, and defending King + Pawn vs King for a draw. The engine defends at high strength, so the drill is only passed by using proper technique.

### Openings
Build your repertoire: add lines with a name, the move sequence and the side you train. The app plays the opponent's moves, tracks your mistakes per line, and walks you through the theory until it sticks.

### Coach
Play a real game against the coach. Pick your color and a level (1–12) from the **Game vs coach** card; after every move you make, the coach analyzes the position, critiques your move in plain language — what the engine preferred, the idea behind it, which of your pieces hang — and then plays its own reply. The evaluation bar and engine lines stay live throughout, **Undo** (U) takes back both the coach's answer and your move, **New game** (N) starts over, and finished games are saved automatically. Switching to the Coach tab mid-game lets the coach take over whichever seat is to move, so you can bring a position in from Play mode (or a PGN) and be coached from there.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `F` | Flip board |
| `←` / `→` | Previous / next move |
| `H` | Show best move (Play mode) |
| `U` | Undo (Play / Coach mode) |
| `N` | New game (Play / Coach mode) |

Right-click (or right-drag) on the board to draw your own planning arrows and square highlights; click a second time to clear them.

## Data & privacy

- All of your data — settings, saved games, puzzles, opening lines, SRS schedule — lives in your browser's `localStorage`. Nothing is ever uploaded anywhere.
- The only network requests the app can ever make are the optional, one-time Stockfish engine downloads from public CDNs. Everything else works with the network cable unplugged.
- Use **Copy PGN** / **Copy FEN** to back games up, or to move them between browsers and machines.
- Dark and light themes, sound effects synthesized on the fly with the Web Audio API (no audio files fetched).

## Tech notes

- **One file, ~215 KB.** `Index.html` contains everything: markup, styles, logic, the inlined rules library, and the built-in engine. No build tooling, no framework, no server-side component.
- **Rules engine:** [chess.js 0.13.4](https://github.com/jhlywa/chess.js) by Jeff Hlywa (BSD-2-Clause), inlined and exposed as a browser global so the app works fully offline.
- **Engine layer:** all engines speak a UCI command subset and run inside Web Workers created from blobs; a main-thread fallback keeps even exotic embedded browsers supported. Per-task search budgets (depth / movetime) are tuned separately for play, analysis, review, hints, coaching and drills.
- **UI:** pure DOM + SVG — SVG piece set, drag-and-drop or click-to-move, glide animations, captured-material bars, promotion dialog, evaluation bar, arrows layer.
- **Persistence:** a single JSON blob in `localStorage`, saved on every meaningful change.

### File layout

```
Index.html   the whole application (UI + rules + built-in Ultima 1.0 engine)
LICENSE      GNU General Public License v3.0
README.md    this file
```

## License

Copyright (C) 2026 Ultima Chess contributors.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the [GNU General Public License](LICENSE) for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.

### Third-party components

| Component | License | How it is used |
|---|---|---|
| [chess.js 0.13.4](https://github.com/jhlywa/chess.js) — Jeff Hlywa | BSD-2-Clause | Inlined in `Index.html`; provides move generation and validation. BSD-2-Clause is GPL-compatible. |
| [Stockfish](https://stockfishchess.org/) 10 / 11 | GPL-3.0 | **Not distributed in this file.** Loaded at runtime from public CDNs only when you select a Stockfish engine. |

The GNU General Public License grants everyone the freedom to run, study, share and modify this software — learning from and hacking on the built-in engine is explicitly encouraged.
