# IPL Match Analysis & Visualization

A Python-based data analysis project exploring IPL (Indian Premier League) match data using Pandas, NumPy, and Matplotlib.  
This project focuses on uncovering insights from ball-by-ball IPL datasets through statistical analysis and visual storytelling.

---

## Features

- Toss impact analysis
  - Win rate after winning toss
  - Win rate after losing toss
  - Toss winner vs match winner comparison

- Phase-wise scoring analysis
  - Powerplay (Overs 1–6)
  - Middle Overs (Overs 7–15)
  - Death Overs (Overs 16–20)

- Match insights
  - Average runs scored by winning and losing teams in each phase
  - Total matches and tied matches analysis

- Player statistics
  - Top 5 batters by total runs
  - Top 5 bowlers by wickets

- Data visualization
  - Bar charts
  - Comparative visualizations
  - Storytelling-style cricket analytics graphs

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib

---

## Dataset

The dataset contains ball-by-ball IPL match information including:

- Match details
- Toss information
- Batting statistics
- Bowling statistics
- Match results
- Wicket information

### Main Columns

```python
[
 'match_id',
 'date',
 'season',
 'event',
 'venue',
 'city',
 'team1',
 'team2',
 'toss_winner',
 'toss_decision',
 'winner',
 'win_by_runs',
 'win_by_wickets',
 'player_of_match',
 'innings',
 'batting_team',
 'over',
 'ball',
 'batter',
 'bowler',
 'runs_total',
 'wicket_kind'
]
```

---

## Sample Visualizations

- Toss impact on winning percentage
- Average phase-wise runs comparison
- Top batters by runs
- Top bowlers by wickets

---

## Project Goals

This project aims to:
- Practice real-world sports data analysis
- Improve Pandas data manipulation skills
- Build storytelling-style visualizations
- Extract meaningful cricket insights from raw datasets

---

## Future Improvements

- Strike rate analysis
- Economy rate analysis
- Team-wise comparisons
- Interactive dashboards using Plotly or Streamlit
- Win probability analysis

---

## How to Run

### Clone the repository

```bash
git clone https://github.com/NotRemit/IPL-Crunch-26.git
```

### Install dependencies

```bash
pip install pandas numpy matplotlib
```

---
