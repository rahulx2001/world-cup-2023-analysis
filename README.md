# ICC Cricket World Cup 2023 Analysis (Python, Pandas & Data-Quality Audit)

Python exploratory analysis and presentation covering **48 matches**, **146 batters**, and **102 bowlers** from the **ICC Men's Cricket World Cup 2023**, pairing an interactive 87-cell Jupyter notebook ([`ICC_Cricket_World_Cup_2023_Analysis_Report.ipynb`](./ICC_Cricket_World_Cup_2023_Analysis_Report.ipynb)) built with **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn** alongside a narrated presentation walkthrough and record-level validation checks against official ICC tournament records.

## Video Presentation & Slide Deck
- **MP4 Presentation:** [`World_Cup_2023_Analysis_Presentation.mp4`](./World_Cup_2023_Analysis_Presentation.mp4) (2 min 46 sec, ~8.4 MB)
- **Interactive HTML Slides:** [`index.html`](./index.html) (7-slide keyboard-navigable presentation deck)
- **Presentation Transcript:** [`Presentation_Transcript.md`](./Presentation_Transcript.md)

---

## 1. Repository Deliverables
| File | Description |
| --- | --- |
| [`ICC_Cricket_World_Cup_2023_Analysis_Report.ipynb`](./ICC_Cricket_World_Cup_2023_Analysis_Report.ipynb) | 87-cell Jupyter notebook covering loading, preprocessing, team win %, batting depth, bowling efficiency, pressure scenarios, venue splits, and player leaderboards |
| [`World_Cup_2023_Analysis_Presentation.mp4`](./World_Cup_2023_Analysis_Presentation.mp4) | Narrated video walkthrough summarizing key batting, bowling, and team results alongside data-quality audits |
| [`index.html`](./index.html) | Standalone responsive HTML presentation deck |
| [`Presentation_Transcript.md`](./Presentation_Transcript.md) | Timestamped slide-by-slide transcript |

---

## 2. Analytical Workflow (`ICC_Cricket_World_Cup_2023_Analysis_Report.ipynb`)
1. **Inputs & Integration:** Combines four tables—batting summaries, bowling summaries, match results (`48` matches), and player profiles (`146` batters, `102` bowlers, full player-info merge match).
2. **Preprocessing & Standardization:** Lowercases and normalizes column headers, trims team/player text, parses match dates, converts numeric batting/bowling metrics (`runs`, `balls`, `4s`, `6s`, `strike_rate`, `overs`, `maidens`, `wickets`, `economy`), and groups batting positions (`Top Order (1-3)`, `Middle Order (4-7)`, `Lower Order (8+)`).
3. **Portfolio Analysis Sections:**
   - **Team Performance:** Team win counts & win percentages across the 48 matches
   - **Batting Strength & Depth:** Runs per wicket by team and batting order, `300+` team totals, centuries/half-centuries
   - **Bowling Strength:** Team total wickets, bowling out opponents, economy rate, bowling average, and strike rate
   - **Pressure Situations & Venues:** High chases (`300+`), low defenses (`<250`), chase vs. defend splits, target bands, and venue first-innings averages
   - **Player Leaderboards:** Top 10 batters (runs, average, strike rate, 50s/100s) and bowlers (wickets, average, economy, strike rate)

---

## 3. Core Tournament Findings & Official Cross-Checks

### Batting Leaders (Official ICC Records)
| Player | Official ICC Runs | Notes |
| --- | ---: | --- |
| **Virat Kohli** | **765** | Tournament leader (`95.62` batting average, `90.32` strike rate) |
| **Rohit Sharma** | **597** | Second place officially |
| **Quinton de Kock** | **594** | Notebook chart displays `706` (`+112` runs discrepancy; flagged for row/aggregation audit) |
| **Rachin Ravindra** | **578** | Fourth place officially |
| **Daryl Mitchell** | **552** | Fifth place officially |

### Bowling Leaders (Verified Match with Official ICC Records)
| Player | Wickets |
| --- | ---: |
| **Mohammed Shami** | **24** |
| **Adam Zampa** | **23** |
| **Dilshan Madushanka** | **21** |
| **Jasprit Bumrah** | **20** |
| **Gerald Coetzee** | **20** |

### Team Results Snapshot
- **India:** Official ICC tournament reporting records **10 consecutive wins (`10 / 11` before the final)**, whereas the notebook's `winner` aggregation outputs **`9 / 11` (`81.82%`)**—indicating at least one missing or mismatched match winner record.
- **Australia:** `9 / 11` wins (`81.82%`) in notebook output.
- **South Africa:** `7 / 10` wins (`70.0%`) in notebook output.

---

## 4. Data-Quality Audit & Validation Findings
Cross-checking the notebook output against official tournament scorecards uncovered specific issues that must be corrected before relying on chase, target-band, or venue conclusions:

1. **Innings Assignment Assumption (`team_1` bug):** The preprocessing code assigns innings based on whether a batting row matches the schedule's `team_1`. In **Match 5 (India vs. Australia)**, the Cricket Australia scorecard confirms Australia batted first (`199`) and India chased (`201/4`), whereas `team_1` labeling assigns India as batting first.
2. **Team Innings Totals Omit Extras:** `team_innings_summary` sums batter `runs` without including extras (`wides`, `no-balls`, `byes`, `leg-byes`), shifting match target bands (`Under 200`, `200-249`, `300+`).
3. **Batting & Winner Discrepancies:** Quinton de Kock's run overstatement (`706` vs. `594`, `+112` runs) and India's missing win (`9` vs. `10` wins pre-final) point to source-row duplicates or missing match records.

### Recommended Next Steps
- Audit raw CSV batting/match rows for duplicates and verify each `winner` entry against official scorecards.
- Assign `innings` (`1st` vs. `2nd`) directly from verified scorecard order rather than fixture `team_1` ordering, and compute full team totals including extras.
- Re-run Sections 3, 6, and 7 (team win totals, chasing vs. defending rates, target bands, and venue comparisons) on the validated dataset.

---

*Reference Sources: [ICC Men's Cricket World Cup 2023 Statistics](https://images.icc-cricket.com/image/upload/prd/kc2sf3ensgjaey5nf8uo.pdf) | [ICC Tournament Recap](https://www.icc-cricket.com/news/bcci-announces-contract-extension-of-india-coaching-staff) | [Cricket Australia Match 5 Scorecard](https://www.cricket.com.au/matches/CA%3A17174/india-men-australia-men-icc-men-s-odi-world-cup-2023)*
