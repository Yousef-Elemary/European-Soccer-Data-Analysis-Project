# ⚽ European Soccer Data Analysis (2008–2016)

Exploratory data analysis of **25,979 matches** from **11 European leagues** over **8 seasons**: who scores, who defends, and whether the two go together.

![Attack vs defence](images/03_attack_vs_defence.png)

## Key findings

| Question | Answer |
|---|---|
| Top-scoring teams | **FC Barcelona** and **Real Madrid CF**, about 2.8 goals per match |
| Best defence | **FC Porto**, 0.65 goals conceded per match (teams with ≥ 100 matches) |
| Do high scorers concede less? | **Yes.** Spearman ρ = −0.54 (n = 210 teams) |
| Highest-scoring league | La Liga in *total*, but the **Eredivisie per match** (3.08 goals/game) |
| Home advantage | Home teams win ~46% of matches vs ~29% for away teams |

## What makes this analysis careful
- **Per-match rates instead of raw totals.** Teams and leagues play different numbers of matches, so totals mislead. The naive "fewest goals conceded" ranking returns clubs that only played one season.
- **Minimum sample size** (≥ 100 matches) before ranking teams.
- **Rank-based correlation** with a clear plot instead of an unsupported claim.
- **Validated logic:** the reusable `league_table()` reproduces Leicester City's 81-point 2015/16 Premier League title.
- **Data checks:** nulls, duplicates, score ranges and incomplete league-seasons are documented.

## Repository structure
```
├── soccer_analysis.ipynb   # full analysis (already executed, outputs visible on GitHub)
├── data/match.csv.zip      # Match table from the European Soccer Database (Kaggle)
├── images/                 # charts exported from the notebook
├── requirements.txt
└── README.md
```

## Run it yourself
```bash
pip install -r requirements.txt
jupyter notebook soccer_analysis.ipynb
```
The notebook reads the CSV directly from the zip file, so there is nothing to unzip.

## Tech stack
Python · pandas · NumPy · Matplotlib · Seaborn

## Limitations & next steps
Only final scores are used (no shots/xG), and leagues are not strength-adjusted. Next steps: add Elo/xG for cross-league comparisons, link `Player_Attributes` to results, and model match outcomes with the line-up and betting-odds columns.
