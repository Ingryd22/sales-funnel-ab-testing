# Mobile App | Sales Funnel and A/A/B Testing

**Author:** Ingryd Oliveira · TripleTen Data Analyst bootcamp (educational project)

## Business objective
Understand user behavior in a food retail app and assess a font-change experiment.

## Methodology
Cleaned event logs, compared unique-user counts across funnel steps, checked experimental groups, and performed proportion tests.

## Key findings
Analyzed 240,887 events from 7,534 users. The largest observed drop was between the main screen and offers screen (61.91% ratio of unique users). Recommended investigating this transition. Event counts do not establish individual sequential journeys.

## Technologies
pandas, numpy, matplotlib, seaborn, scipy, statsmodels.

## Project files
- `analysis.ipynb`: original analysis, with reviewer feedback removed and local data paths adapted.
- `requirements.txt`: required Python packages (versions not pinned).

## Data and reproducibility
The original TripleTen datasets were not present in the recovered files. To reproduce the analysis, place the following files in a `data/` directory next to the notebook:

- `logs_exp_us.csv`

## How to run
From this repository's directory, create and activate a Python virtual environment, then run:

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

The saved results are from the educational notebook; this portfolio copy has not been rerun against the original data.

## Contributions
Suggestions and feedback are welcome via repository issues.
