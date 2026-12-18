# Pipeline

<img src="../figures/pipeline.png" alt="Pipeline" width="800">

Run the scripts from the repo root, in this order. Steps 1 and 8 are only
needed if you want new data; their results are already in the repo. Each
script lists the files it reads at the top.

| # | Script | What it does | Main output (in `data/`) |
|---|---|---|---|
| 1 | `fetch_nav.py` | downloads NAV postings. **Overwrites repo data** | `raw/nav_all.csv`, `raw/nav_history.csv` |
| 2 | `filter_health.py` | keeps health postings, links them to programmes | `processed/nav_health.csv` |
| 3 | `demand_history.py` | postings per programme, last 12 months | `processed/demand_history_by_programme.csv` |
| 4 | `build_supply.py` | study places per programme | `processed/supply_by_programme.csv` |
| 5 | `build_gap.py` | **the ranking (main result)** | `processed/gap_by_programme.csv` |
| 6 | `build_skills.py` | skills by ESCO word search | `processed/skills_by_programme.csv` |
| 7 | `evaluate_ranking.py` | evaluates the ranking | `eval/ranking_scores.csv` |
| 8 | `extract_skills_llm.py` | skills by LLM. Slow, needs Claude login | `processed/skills_by_programme_llm.csv` |
| 9 | `evaluate_skills.py score` | compares the skill methods | `eval/skills_scores.csv` |

Run `fetch_nav.py --history` for `nav_history.csv`. `evaluate_skills.py` also
has the steps `sample` and `sheet`, which made the hand-labelling sheet.
