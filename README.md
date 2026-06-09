# FIFA World Cup 2026 — Prediction Model ⚽

Predicting all 104 matches of the first 48-team World Cup using team-strength ratings and a Monte Carlo simulation. Built as an entry for the [DataCamp World Cup 2026 prediction competition](https://www.datacamp.com/).

![Predicted knockout bracket](images/wc2026_knockout_bracket.png)

## What it does

The 2026 World Cup is the first with 48 teams: 12 groups of 4, with the top 2 of each group plus the 8 best third-placed teams advancing to a 32-team knockout. This model:

1. **Rates every team** using World Football Elo ratings.
2. **Turns each matchup into goals.** The Elo gap between two teams is mapped to expected goals through a log-linear link, and a Poisson model expands that into a full scoreline distribution (every plausible 1-0, 2-1, 3-2, and so on).
3. **Plays the whole tournament 10,000 times.** Each simulation runs the group stage with real FIFA tiebreakers, applies the 8-best-third-place rule, and resolves knockouts including penalty shootouts. Aggregating across runs gives each team's odds of winning its group, reaching each round, and lifting the trophy.

## Headline predictions

- **Champion:** Spain, in roughly 35% of simulations
- **Final:** Spain vs Argentina, the two top seeds kept in opposite halves of the draw
- **Group of death:** Türkiye edges a wide-open Group D at just 38%, the least confident group call on the board

![Predicted group winners](images/wc2026_group_winners.png)

## How to run

Open `notebook.ipynb` in DataCamp DataLab, Google Colab, or Jupyter, then run all cells top to bottom. The notebook reads the three CSVs in `data/`.

```bash
pip install -r requirements.txt
```

## Project structure

```
world-cup-2026-prediction/
├── notebook.ipynb                  # full model: Elo → Poisson → Monte Carlo
├── data/
│   ├── group_fixtures.csv          # 72 group-stage matches
│   ├── knockout_slots.csv          # bracket structure (R32 → final)
│   ├── elo_ratings_wc2026.csv      # team ratings (see DATA_SOURCES.md)
│   └── DATA_SOURCES.md
├── images/
│   ├── wc2026_knockout_bracket.png
│   └── wc2026_group_winners.png
├── requirements.txt
└── README.md
```

## Method notes

- **Ratings, not records.** Elo captures current team strength and updates after every international, which has a stronger track record than group-stage form or FIFA ranking points.
- **Scorelines, not just win/loss.** Modelling goals with a Poisson distribution gives exact-score and goal-difference probabilities, not only the chance of a win, which matters for group tiebreakers.
- **Simulation over a single bracket.** One "most likely" bracket hides how fragile deep runs are. Running 10,000 tournaments turns the question from "who wins?" into "how often does each team win?"
- **Host edge.** A modest home-advantage bump is applied to the United States, Mexico, and Canada in their group matches.

## Data & credits

- **Team ratings:** World Football Elo Ratings, [eloratings.net](https://www.eloratings.net), accessed via a Kaggle dataset released under **CC BY-SA 4.0**. See `data/DATA_SOURCES.md` for full attribution.
- **Format & fixtures:** 2026 FIFA World Cup, 48-team format.
- Built for the DataCamp 2026 World Cup prediction competition.

*Predictions are for fun and portfolio purposes. The model does not know about injuries, suspensions, or a striker having a bad day.*
