# Obby Chess

Classical chess paired with live Roblox obstacle-course duels, built in strict vanilla Luau (`--!strict`). Plan openings and tactics on a full 3D chessboard—and whenever one piece attempts to capture another, both players compete on a class-chosen obby to decide who keeps the square.

- **Player Guide:** [`COGNOTIK.md`](./COGNOTIK.md)
- **Repo & Toolchain Guide:** [`TOOLCHAIN.md`](./TOOLCHAIN.md) *(setup, `rojo serve`, Lune tests, `.rbxl` builds, and releasing)*
- **Latest `.rbxl` Release:** [GitHub Releases](https://github.com/SimiaCryptus/obby-chess/releases)

## Highlights

- **Class-Based Capture Obbies:** The attacking piece class selects the obstacle course type, rewarding pieces whose stats excel on that arena.
- **Mirror-Match Debuffs:** When a piece attacks an identical piece type, a random debuff is applied to the defending player.
- **Tunable Difficulty & Handicaps:** Agree on per-player obby handicaps so friends of different chess or platforming skill levels can play balanced matches.
- **Built-In Chess Assistants:** Optional move advisors warn about threats and recommend strong chess moves directly from the board view.
- **Headless Chess & Duel Logic (`src/shared/`, `tests/run.luau`):** Strict Luau chess rules, dense piece serialization, and Lune unit tests.

## Concept Notes

- [`idea.md`](./idea.md) — Original Obby Chess game concept

## Quick Start

```bash
rokit install
./validate.sh
rojo serve
```

See [`TOOLCHAIN.md`](./TOOLCHAIN.md) for full Windows/Linux/macOS instructions, CI details, and Open Cloud publishing.
