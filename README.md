# Labor-Force-Participation-Rate-CPS

This repo produces descriptive statistics and figures for the U.S. labor force participation rate (LFPR) using CPS microdata (December extracts for 1999 and 2024).

## Contents

-   Quarto/R Markdown analysis that:
    -   Filters to the adult civilian population ages 16+
    -   Defines LFPR as the weighted share in the labor force
    -   Produces LFPR age-profile figures (Overall / Male / Female)
    -   Computes overall LFPR (ages 16+) by sex and overall
    -   Computes a counterfactual 2024 LFPR using the 1999 age distribution to compute population aging effect

## Data

Input file - `cps_dec_1999_2024.csv`

## View the report

The rendered HTML is published via GitHub Pages: - Open: <https://dorisyan1122.github.io/Labor-Force-Participation-Rate-CPS/>

## Notes

-   This analysis uses CPS final person weights (`WTFINL`) for population-representative estimates.
-   The extract contains December data only; `MONTH` is dropped because it does not vary.
