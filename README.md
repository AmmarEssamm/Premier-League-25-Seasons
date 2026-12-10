# Premier League: 25 Seasons of Trends (2000-01 → 2024-25)

What does it take to win the league, finish top four, or survive? Final league tables for 25 seasons — 500 team-seasons — answer all three, and show how the league itself is changing.

## Key findings (computed from the included CSVs)

- **A title takes ~89 points** (mean 88.9, range 80–100). Man City (8 titles) and Man United (7) own the era; Chelsea 5, Arsenal 2, Liverpool 2, Leicester 1
- **Top four needs ~70 points** (mean 69.6, range 60–79) — the Champions League line is remarkably stable
- **"40 points = safety" is a myth:** first-relegated teams averaged 34.0 points, but the maximum was 42
- **The league keeps getting more attacking:** total goals rose from 996/season (early 2000s) to 1,102 (recent), record 1,246 in 2023-24; goals per team by era: 49.3 (2000s) → 52.2 (2010s) → 55.1 (2020s)

For planning, these thresholds turn "we need a good season" into numbers: ~70 for Europe, ~89 for the title, 43 to be safe.

## Data & tools

- **Data:** `EPL.csv` + `EPL_2022_23_to_2024_25.csv` — final standings (Pos, W/D/L, GF/GA/GD, Pts) for every season 2000-01 → 2024-25
- **Tools:** Python, pandas, NumPy, matplotlib

## How to run

```bash
pip install -r requirements.txt
jupyter notebook EPL_25_Seasons_Analysis.ipynb
```
