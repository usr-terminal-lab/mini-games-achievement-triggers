# Mini Games · Achievement Triggers

The achievement trigger condition table for **Mini Games** (the 17-game single-file browser collection).

- **Frozen at v1.0.0** — this repository is a reference document, not the game itself. The table here describes what actually happens in the game code, it does not change it.
- **Contributions are welcome** — open an issue with the achievement id, the game, the exact condition you think it should have, and how you verified it. Pull requests that only edit the table (correct a condition, add a missing trigger point, mark a known bug) are accepted.
- **No new versions of this repo** — v1.0.0 stays the latest release. The table keeps evolving in `main`; the release is a snapshot, not a version line.

## Files

| File | What it is |
|---|---|
| `ACHIEVEMENTS.md` | The full 20-achievement table: id, name, exact trigger condition, where in the code it fires, current status |
| `CONTRIBUTING.md` | How to report a wrong or missing trigger |

## Related

- Game repository: https://github.com/usr-terminal-lab/mini-games
- Latest game release: https://github.com/usr-terminal-lab/mini-games/releases

## Scoring model (for reference)

- Each achievement: **+50 points**
- Each finished game: **+10 points**
- Daily challenge completion: **+120 points**
- Level formula: `level = floor(sqrt(points / 100)) + 1`, so level 5 needs 1600 points
