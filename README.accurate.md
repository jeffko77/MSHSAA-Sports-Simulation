# MSHSAA Sports Simulation — accurate project overview

This file documents **what exists in this repository today**. The root `README.md` describes a larger Flask-based layout (`app.py`, `requirements.txt`, `models/`, etc.) that is **not present** here; use this document when orienting to the current code.

## What this project does

This is a **Python prototype** for simulating **high school sports seasons** in an **MSHSAA** (Missouri State High School Activities Association) context. It:

1. Defines **teams** with records, schedules, match history, and a composite **rating**.
2. Builds a **round-robin schedule** (circle method) so every team plays every other team once.
3. Simulates **matches** using win probabilities derived from ratings, adjusted for **home field** and **win-streak momentum**, then draws **Poisson** scores to produce a result.
4. Advances **matchdays**, updates standings-style stats (wins, losses, draws, point differential, win percentage), and recomputes ratings after each game.

The practical entry point is a short script that instantiates named schools and runs one full season simulation.

## Repository layout (current)

| Path | Role |
|------|------|
| `README.md` | High-level goals; structure and setup do not match the tree below. |
| `README.accurate.md` | This file — aligned with the code as it exists. |
| `App Dev MSHSAA Coaches/team.py` | `Team`: rating inputs, Elo-style `probability_of_beating`, streaks, home split. |
| `App Dev MSHSAA Coaches/match.py` | `Match`: probabilities, boosts, Poisson scoring, `play_match` state updates. |
| `App Dev MSHSAA Coaches/season.py` | `Season`: schedule generation, `forward()` / `play_season()` loop. |
| `App Dev MSHSAA Coaches/rating_simulation.py` | Wires ~16 St. Louis–area school names into a `Season` and prints outcomes. |

There is no `requirements.txt`, `app.py`, or web UI in this workspace.

## Model sketch

### Team (`team.py`)

- **Record** `[wins, losses, draws]` and **win percentage** (ties count as half-wins).
- **Point differential** updated from simulated score margins.
- **Strength of schedule** and **experience** are initialized as random values in a band, then held fixed for that run (not learned from real data).
- **Rating** is a weighted blend of win %, normalized point differential, strength of schedule, and experience (fixed weights in code).
- **Win probability vs opponent** uses a logistic form: rating gap maps to a probability (similar in spirit to Elo).

### Match (`match.py`)

- Base home/away probabilities from each team’s view of the rating matchup.
- **Home boost** if the designated home team’s historical home win rate exceeds 50%.
- **Momentum boost** from comparing **current win streaks** (thresholded; uses a saturating exponential on streak difference).
- **Result**: independent Poisson draws for each side; expected “goals” scale with a league average and the adjusted win probabilities.
- **Draws** are represented as the string `"DRAW"`; wins are `(winner, loser, (home_score, away_score))`.

### Season (`season.py`)

- Generates symmetric opponent lists for a single round-robin.
- Each matchday, for each pairing not yet processed that day, randomly assigns **home vs away**, constructs a `Match`, records it on both teams, and calls `play_match()`.

## How to run

From the folder that contains the modules (so `import team` resolves):

```bash
cd "App Dev MSHSAA Coaches"
python rating_simulation.py
```

If you prefer running from the repo root, set `PYTHONPATH` to that directory, for example:

```bash
PYTHONPATH="App Dev MSHSAA Coaches" python "App Dev MSHSAA Coaches/rating_simulation.py"
```

Requires **Python 3** (type hints use `list[...]` syntax, so **3.9+** is appropriate).

## Intent vs production

**Intent:** explore how composite ratings, home and streak adjustments, and a simple score model behave over a full round-robin.

**Not yet here:** real schedules or results, calibration to historical data, persistence, APIs, or a user-facing app. The school names are labels for demo runs, not wired to live MSHSAA feeds.

## Implementation notes (useful for contributors)

- **`Team.home_win_pct`** inspects `match_result` as either a tuple (decided game) or `"DRAW"`; any change to `match_result` shape must stay consistent across `Match` and `Team`.
- **`Match.apply_momentum_boost`**: the `else` branch applies whenever the home streak is not strictly greater than the away streak (including equal streaks); verify that matches the desired tie-break behavior before extending the model.
- **Imports** are sibling-module style (`import team`); the simulation is not packaged as an installable module yet.

## Relationship to `README.md`

Keep `README.md` if you still want a vision statement or placeholder clone URL; treat **`README.accurate.md` as the source of truth** for structure, run instructions, and what the Python files actually implement until the repo and the original README are brought back in sync.
