# A6 companion: Power BI report

Active screening of bacterial drug pairs: which order of experiments finds synergies fastest, and when data from other strains helps.

GitHub shows the files, not a live dashboard. To use the report, open it in Power BI Desktop. An interactive version runs in the browser on [Tableau Public](https://public.tableau.com/app/profile/md.abul.bashar3321/viz/Activescreeningofbacterialdrugpairsinteractivecompanion/1_Whichorderingwins).

## Pages

1. **Which ordering wins**: nAUC by policy, and cumulative synergies against experiments spent
2. **When transfer helps**: transfer gain with 95% seed intervals, and gain against source-target conservation
3. **Baselines and design**: three within-target model classes, and simulated power of a prospective comparison
4. **Data and spread**: synergy prevalence by strain, and the spread over 100 replay seeds

**nAUC** is the share of the gap between random ordering and a perfect oracle that a policy recovers: 0 is random, 1 is the oracle. **Transfer gain** is the nAUC of Transfer LR minus that of No-transfer LR.

## How to open it

**Quickest:** download `A6_companion.pbix` and open it in a recent version of Power BI Desktop (built with the December 2026 release). The data are inside. No sign-in is needed.

**As a project:**

1. Download the whole `Bio_4_A6` folder and keep its structure. Its folder paths are long, so save it somewhere short, such as `C:\A1_PowerBI`.
2. Open `A6_companion.pbip`.
3. If the folder is not `C:\A1_PowerBI\Bio_4_A6`, go to **Transform data > Edit parameters** and set `DataFolder` to the full path of the `data` folder, ending with a backslash.
4. Click **Refresh**. The charts are empty until the data is loaded.

To refresh the `.pbix`, set `DataFolder` in the same way first.

## Data

| File | One row per | Used on page |
|---|---|---|
| `01_label_matrix.csv` | strain | 4 |
| `02_nauc_by_policy.csv` | strain, scenario and policy | 1 |
| `03_cumulative_curves.csv` | strain, scenario, policy and budget | 1 |
| `04_paired_comparisons.csv` | strain, scenario and comparison | 2 |
| `05_conservation.csv` | strain and scenario | 2 |
| `06_conservation_by_relation.csv` | source relation | loaded, not shown |
| `07_fm_nauc.csv` | strain and policy | 3 |
| `08_fm_comparisons.csv` | strain and comparison | loaded, not shown |
| `09_prospective_power.csv` | strain, comparator and arm size | 3 |
| `10_per_seed_nauc.csv` | strain, policy and seed | 4 |

The files hold replay summaries only: no interaction matrices and no pair-level labels. Blank cells are real missing values.

## Reading the charts

- The replay reveals archived labels in a chosen order. It does not show realised laboratory savings.
- Seed intervals describe algorithmic variability only, not biological generality.
- The conservation analysis and the factorization-machine baseline are post hoc.
- The discovery and replication screens are different experiments, so the charts never average across strains.
- The per-seed spread is split into two charts because a Power BI scatter chart draws at most 10,000 points and there are 11,000. Vertical position within a policy row only separates the strains.
