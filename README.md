# ECOG-Surv-MBC

R Markdown code and data for a trial-level analysis of how the ECOG performance status mix of metastatic breast cancer phase II trial arms relates to median progression-free survival (mPFS), post-progression survival (PPS), median overall survival (mOS) and objective response rate (ORR). It accompanies the manuscript "Performance status mix and survival before and after progression in metastatic breast cancer: a trial-level analysis of 575 phase II arms".

## Files

```text
ECOG-Surv-MBC/
├── README.md
├── LICENSE
├── ECOG_PPS_analysis.Rmd             # the whole analysis: imputation, models, tables, figures, numbers in the text
├── MBC_Dataset_ecog_pps.xlsx         # arm-level data: dataset_ecog (all 1,087 arms), df_ecog_pps (575 analyzed arms)
├── ECOG_PPS_output/
│   ├── imputation_mice.rds           # saved imputations (mice 3.16.0, seed 329), loaded by default
│   ├── figures/                      # created by the knit
│   │   ├── Figure_1.jpg
│   │   ├── Figure_2.jpg
│   │   ├── Figure_3.jpg
│   │   ├── Figure_S1.jpg
│   │   └── Figure_S2.jpg
│   └── tables/                       # created by the knit
│       ├── Table_1.docx
│       ├── Table_2.docx
│       ├── Table_S1.docx
│       ├── Table_S2.docx
│       ├── Table_S3.docx
│       ├── Table_S4.docx
│       ├── Table_S5.docx
│       └── Table_S6.docx
├── TrialMix-MBC_app/                 # created by the knit
│   └── model_estimates.rds           # model summary used by the TrialMix-MBC web calculator (app code not included)
└── ECOG_PPS_analysis.html            # created by the knit: the full report
```

## How to run

1. Download the repository (Code > Download ZIP) and keep its folder layout, so that `ECOG_PPS_output/imputation_mice.rds` stays where the code looks for it.
2. Install the packages (R 4.1 or later, because the code uses the native pipe):

   ```r
   install.packages(c("rmarkdown", "readxl", "dplyr", "tidyr", "purrr", "tibble", "stringr", "forcats",
                      "mice", "sandwich", "ggplot2", "patchwork", "scales", "ggrepel", "flextable", "officer", "ragg"))
   ```

3. Open `ECOG_PPS_analysis.Rmd` in RStudio and click Knit, or run `rmarkdown::render("ECOG_PPS_analysis.Rmd")` from the repository folder. A full run takes a few minutes.

## Reproducing the published results

By default (`reuse_imputation: true` in the YAML header), the document loads the saved imputations and reproduces every table and number in the paper exactly. With `reuse_imputation: false`, or if the .rds file is missing, mice re-creates the imputations from seed 329 and saves them to that file, replacing the supplied one. The re-created imputations match the published ones exactly with mice 3.16.0; mice 3.20.0 gives different imputations and slightly different estimates.

With ggplot2 4, keep the S7 package up to date (`install.packages("S7")`). With an old S7 (0.2.0), the figures fail with the error "no applicable method for `@` applied to an object of class "NULL"".

## Software

The published results were produced with R 4.3.3, mice 3.16.0, sandwich 3.1-0, readxl 1.4.3, dplyr 1.1.4, tidyr 1.3.1, ggplot2 3.4.4, patchwork 1.2.0, ragg 1.2.7, flextable 0.9.4 and officer 0.6.4. The document also runs in R 4.5.1 (RStudio 2026.07.0) with mice 3.20.0, sandwich 3.1-3, readxl 1.6.0, dplyr 1.2.1, tidyr 1.3.2, ggplot2 4.0.5, S7 1.0.1, patchwork 1.3.2, ragg 1.6.0, flextable 0.10.5 and officer 0.7.9, and with the saved imputations it gives the same results.

## License

MIT License (see LICENSE).
