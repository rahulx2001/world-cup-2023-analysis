# ICC Cricket World Cup 2023 Analysis — Presentation Transcript

Timestamped presentation script paired with [`World_Cup_2023_Analysis_Presentation.mp4`](./World_Cup_2023_Analysis_Presentation.mp4) and the interactive slide deck [`index.html`](./index.html). Tournament figures on batting leaders and India's consecutive wins are cross-checked against official ICC tournament records to document specific discrepancies in [`ICC_Cricket_World_Cup_2023_Analysis_Report.ipynb`](./ICC_Cricket_World_Cup_2023_Analysis_Report.ipynb).

## Slide 1 — Introduction (`00:00 – 00:13`)

Hello. In this presentation, I'll share a Python analysis of the ICC Men's Cricket World Cup 2023. I'll cover the batting and bowling leaders, team results, and several checks against official records.

## Slide 2 — Method (`00:13 – 00:37`)

The notebook combines four tables: batting summaries, bowling summaries, match results, and player information. Using Pandas, it standardizes column names, cleans player and team text, converts statistics to numeric values, and joins player roles and countries to the performance data. It then groups and summarizes the records, with Matplotlib and Seaborn used for charts. The notebook reports 48 matches, 146 batters, and 102 bowlers.

## Slide 3 — Batting Leaders (`00:37 – 01:02`)

Virat Kohli led the official tournament run chart with 765 runs, followed by Rohit Sharma with 597 and Quinton de Kock with 594. Kohli's average was 95.62. The notebook chart instead lists de Kock at 706, a difference of 112 runs. That mismatch needs an audit of the source rows and aggregations before trusting all player totals.

## Slide 4 — Bowling Leaders (`01:02 – 01:18`)

Mohammed Shami led the wicket chart with 24 wickets, with Adam Zampa close behind on 23. Dilshan Madushanka had 21, while Gerald Coetzee and Jasprit Bumrah each took 20. These totals agree with the tournament's official statistics.

## Slide 5 — Team Results (`01:18 – 01:42`)

The notebook reports nine India wins, but ICC reporting says India won ten consecutive games before the final. That means at least one match result is missing or incorrect in the notebook's winner summary. Australia's nine wins and South Africa's seven are shown for comparison, but all result rows should be checked against scorecards.

## Slide 6 — Data Quality Checks (`01:42 – 02:23`)

Before drawing conclusions about chasing or venues, I checked how the notebook assigned innings. Its code assumes that the first team listed in the schedule always bats first. That is not reliable. In Match 5, the notebook labels India as batting first, but the scorecard shows Australia batting first and scoring 199, followed by India chasing 201 for 4. Team totals are also summed from batter runs without extras, which can shift target bands. Together with the player-total and win-count mismatches, this means the chase, target, and venue results need to be rerun.

## Slide 7 — Takeaways (`02:23 – 02:47`)

The official leaderboards show Kohli at the top for runs and Shami at the top for wickets. The notebook is a useful starting point, but the checks found player-total, match-result, and innings-assignment mismatches. The next step is to validate the source records, then rerun the team, chase, and venue analysis. Thank you.
