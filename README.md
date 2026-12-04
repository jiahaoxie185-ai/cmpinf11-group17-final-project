# Finding the Best Neighborhood in Pittsburgh

**CMPINF 0011 – Big Ideas in Computing and Information**  
**University of Pittsburgh | Group 17**

## Project Overview

Our project uses data to compare Pittsburgh neighborhoods through three metrics: safety, environment, and recreation. Our goal is to combine these measures to identify the best overall neighborhood. Safety and environment analyses are available; recreation and the final combined ranking are pending.

## Team Members

| Team member | Responsibility | Notebook | Email |
| --- | --- | --- | --- |
| Jiahao Xie | Safety: crime reports per 1,000 residents | [safety.ipynb](safety.ipynb) | To be added |
| Mariama C. Dabo | Environment: number of inventoried city-managed trees | [environment.ipynb](environment.ipynb) | To be added |
| Quinten T. Tamasy | Recreation: recreational facilities, such as parks or playgrounds | Pending | To be added |

## Datasets

The existing analyses use datasets available through the Western Pennsylvania Regional Data Center (WPRDC).

| Dataset and source | Local file in `data/` | Use |
| --- | --- | --- |
| [Monthly Criminal Activity](https://data.wprdc.org/dataset/monthly-criminal-activity-dashboard) | `incidents_2024_oct2026.xlsx` | Police incident records; the safety notebook reads the `AllMergedTables` sheet and selects 2025. |
| [City of Pittsburgh Neighborhood Population 2020 — Census PL 94-171 extracts](https://data.wprdc.org/dataset/2020-census-redistricting-data-extracts) | `preliminarycitypittsburghneighborhood_pl94171summary-2.csv` | The `2020_Total_Population` column provides the denominator for crime report rates. |
| [City of Pittsburgh Trees](https://data.wprdc.org/dataset/city-trees) | `pittsburgh_tree_inventory.csv` | Local extract containing tree IDs and neighborhoods for city-managed trees. WPRDC notes that the inventory has not been updated since 2020. |

The recreation dataset has not yet been added. `safety_scores.csv` and `environment_scores.csv` are analysis outputs, rather than source datasets.

## Methodology

### Safety

The safety notebook selects 2025 records, removes rows missing a neighborhood or report number, and standardizes neighborhood names. It excludes records with a missing offense category or a category of `Not NIBRS Reportable`, then counts unique report numbers within each neighborhood. Arlington and Arlington Heights are combined to match the population data, producing 89 neighborhood groups.

```text
Crime_Rate = unique crime reports / 2020 population × 1,000
Safety_Score = 100 × (maximum Crime_Rate − Crime_Rate)
                   / (maximum Crime_Rate − minimum Crime_Rate)
```

Higher safety scores indicate lower crime report rates. The final ranking uses rates, rather than the raw report counts explored earlier in the notebook.

### Environment

The environment notebook removes records missing a tree ID or neighborhood, counts each tree ID once, and standardizes names for joining with safety scores. It combines Arlington and Arlington Heights and counts 45,450 trees across 89 neighborhood groups.

```text
Environment_Score = 100 × (Tree_Count − minimum Tree_Count)
                        / (maximum Tree_Count − minimum Tree_Count)
```

Higher environment scores indicate more inventoried city-managed trees. This metric measures tree counts, rather than canopy coverage or trees per resident.

### Recreation and Overall Ranking — Pending

Recreation will examine recreational facilities, such as parks or playgrounds. Its dataset, calculation, scoring method, and results are pending because no recreation notebook is currently present.

The overall ranking is also pending. The existing safety and environment scores both range from 0 to 100, with higher scores indicating better performance on each metric. No final combined notebook, weighting scheme, or aggregation formula is currently implemented, so an overall winner has not yet been determined.

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── safety.ipynb
├── environment.ipynb
└── data/
    ├── incidents_2024_oct2026.xlsx
    ├── preliminarycitypittsburghneighborhood_pl94171summary-2.csv
    ├── pittsburgh_tree_inventory.csv
    ├── safety_scores.csv
    └── environment_scores.csv
```

## Results

The notebooks' saved outputs and exported score files show the following leaders:

| Metric | Leading neighborhood | Finding |
| --- | --- | --- |
| Safety | Squirrel Hill North | 202 unique crime reports; approximately 17.00 reports per 1,000 residents; Safety Score of 100. |
| Environment | Squirrel Hill South | 5,073 inventoried trees; Environment Score of 100. Highland Park is second with 2,941 trees. |
| Recreation | Pending | No notebook or results available yet. |
| Overall | Pending | The three metrics have not yet been combined. |

The safety rates use 2020 population to evaluate 2025 reports, so they are estimates. Environment counts can favor larger neighborhoods or areas with large parks and exclude trees outside city care. These results describe the selected metrics, rather than every aspect of neighborhood quality.

## How to Run

1. Install Python 3, then download or clone this repository.
2. Open a terminal in the repository root and install the required packages:

   ```bash
   python3 -m pip install notebook pandas matplotlib openpyxl
   ```

3. Start Jupyter Notebook:

   ```bash
   python3 -m notebook
   ```

4. Open `safety.ipynb` or `environment.ipynb` and use a Python 3 kernel. Keep the working directory at the repository root.

### Current Setup Adjustments

The notebooks need these local adjustments before a full rerun with the current folder layout:

- **Environment:** The notebook sets `data_dir = Path("data/environment")`, but the supplied files are directly in `data/`. Change that assignment to `data_dir = Path("data")` in your working copy.
- **Safety:** The population-loading cell uses `csv_files[0]`. Since `data/` contains several CSV files, replace the population read in your working copy with an explicit filename:

  ```python
  pop_df = pd.read_csv(
      "data/preliminarycitypittsburghneighborhood_pl94171summary-2.csv"
  )
  ```

After these adjustments, run each notebook's cells from top to bottom. The export cells write the corresponding score CSV files. The supplied notebooks were left unchanged when this README was added; their saved outputs can be viewed without rerunning them.
