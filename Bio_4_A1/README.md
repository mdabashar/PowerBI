# A1 companion: Power BI report

Growth laws versus proteome-wide regression for predicting *E. coli* growth rate.

This is a Power BI project (`.pbip`). GitHub shows its files, not a live dashboard. To use the report, open it in Power BI Desktop.

## Pages

1. **Only one study pairs RNA and protein**: sample counts by cohort and modality
2. **Regression vs best baseline**: difference in MAE with 95% intervals
3. **Transfer between laboratories**: MAE by transfer and model
4. **Sealed test 1, continuous culture**: MAE and offset-removed MAE
5. **Sealed test 2, batch culture**: MAE by subset, model and protein features
6. **Test 1**: predicted vs measured growth rate, with a y = x line
7. **Test 2**: predicted vs measured growth rate, with a y = x line

Growth rates and mean absolute errors (MAE) are in 1/h. The charts show stored MAE values; none are summed or averaged in the report.

## How to open it

1. Download the whole `Bio_4_A1` folder and keep its structure. Its folder paths are long, so save it somewhere short, such as `C:\A1_PowerBI`.
2. Open `A1_companion.pbip` in a recent version of Power BI Desktop (built with the December 2026 release).
3. If the folder is not `C:\A1_PowerBI`, go to **Transform data > Edit parameters** and set `DataFolder` to the full path of the `data` folder, ending with a backslash.
4. Click **Refresh**. The charts are empty until the data is loaded.

## Data

| File | One row per | Used on page |
|---|---|---|
| `01_observability_samples.csv` | sample | 1 |
| `03_t1_comparisons.csv` | dataset, split and comparison | 2 |
| `05_cross_lab_mae.csv` | transfer and model | 3 |
| `07_external1_metrics.csv` | series and model | 4 |
| `09_external2_metrics.csv` | protein features, subset and model | 5 |
| `08_external1_predictions.csv` | sample and model | 6 |
| `11_external2_units.csv` | protein features, culture condition and model | 7 |

- **Difference in MAE** is the regression's MAE minus the baseline's. Negative means the regression is more accurate.
- On page 2, two Mori 2021 comparisons use the pooled growth law, which is not the strongest baseline for that dataset. The other Mori 2021 rows use the regime-aware law.
- The grey y = x points on pages 6 and 7 are added when the data loads. They are not in the CSV files.
