# Power BI research companions

Interactive Power BI reports that present results from two computational biology analyses. Both are part of my work with the ARC Centre of Excellence for the Mathematical Analysis of Cellular Systems (MACSYS) at Queensland University of Technology.

GitHub shows the report files, not live dashboards. To explore the results in your browser, use the Tableau versions.

| Report | Question | Pages | In your browser | Files |
|---|---|---|---|---|
| **Growth laws vs proteome regression** | How well do simple growth laws predict *E. coli* growth rate, compared with regression on the whole proteome? | 7 | [Tableau Public](https://public.tableau.com/app/profile/md.abul.bashar3321/viz/GrowthlawsvsproteomeregressioninE_coliinteractivecompanion/A1companion) | [`Bio_4_A1`](Bio_4_A1) |
| **Active screening of bacterial drug pairs** | Which order of experiments finds synergies fastest, and when does data from other strains help? | 4 | [Tableau Public](https://public.tableau.com/app/profile/md.abul.bashar3321/viz/Activescreeningofbacterialdrugpairsinteractivecompanion/1_Whichorderingwins) | [`Bio_4_A6`](Bio_4_A6) |

## Growth laws vs proteome regression

Compares regression on protein measurements with simpler baselines, including growth laws. The pages cover the available samples, accuracy against the best baseline, transfer between laboratories, and two sealed tests (continuous and batch culture).

[Pages, data and how to open it](Bio_4_A1/README.md)

## Active screening of bacterial drug pairs

Replays archived screening results in different orders to compare ways of choosing the next experiments. The pages cover which ordering wins, when transfer from other strains helps, baselines and study design, and the spread across strains and seeds.

[Pages, data and how to open it](Bio_4_A6/README.md)

## Open a report

You need a recent version of Power BI Desktop (the reports were built with the December 2026 release).

- **Drug pairs, quickest:** download [`A6_companion.pbix`](Bio_4_A6/A6_companion.pbix) and open it. The data are inside.
- **Either report, as a project:** download its folder, open the `.pbip` file, set the `DataFolder` parameter to the full path of its `data` folder, ending with a backslash, and click **Refresh**. The charts are empty until you do.

## Author

Md Abul Bashar, Queensland University of Technology · [GitHub](https://github.com/mdabashar) · [Tableau Public](https://public.tableau.com/app/profile/md.abul.bashar3321/vizzes)
