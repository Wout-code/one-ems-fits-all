# one-ems-fits-all

Does one EMS strategy for battery control work for many different companies, or does it have to be tuned
for each one?

> **Status:** exploring the data. No strategies are implemented yet, and the question may still change.

It follows [bess-office](https://github.com/Wout-code/bess-office), where I compared control strategies
for a single office with a standard load profile. Here I use measured consumption from real companies.

## Plan

1. Explore the load data and choose a varied selection of sites.
2. Give each site a simulated battery and solar panels, with Dutch prices and grid tariffs.
3. Run strategies from a commercial EMS (Sungrow EMS300CP), with the same settings for every site and
   with the best settings per site.
4. Compare the savings: how much does tuning add, and for which sites?

The consumption is measured, and the prices and weather are real. The battery and the solar panels are
assumed: the sites do not actually have them. The results will therefore be suited to comparing
strategies, not to predicting what a company would save.

## Notebooks

| Notebook | Question | Outcome |
|---|---|---|
| `0.5-vea-exploration` | How large are the sites, and how flat is their load? | Exploration only |
| `0.6-vea-intensive` | Which sites qualify for the German discount for intensive grid usage? | 31 sites, in the rest group |
| `0.7-vea-atypical` | Which sites qualify for the German discount for atypical grid usage? | 416 sites, in the rest group with 140 that cannot be assessed |

The discounts matter because they can change how a company uses electricity, and they do not apply under
the Dutch tariffs used here.

The sites in the rest group are not used for now. Which sites belong there may still change: some of them
probably meet the rules by coincidence, without adapting their load to the discount.

## Data

The load profiles come from
[5359 industrial VEA load profiles](https://doi.org/10.5281/zenodo.13910298) (P. H. Tiemann, OFFIS e. V.,
CC BY 4.0): one year (2016) of quarter-hourly consumption in kW for 5,359 German company sites.

The data is not in this repository, because it is about 2 GB unpacked. To set it up:

1. Download `load-profile-data.zip` (about 300 MB) from Zenodo and put the csv files directly in
   `data/vea/`.
2. Convert them to parquet, which takes about 3 minutes:

   ```bash
   uv sync
   uv run python scripts/convert_vea.py
   ```

This needs [uv](https://docs.astral.sh/uv/) and Python ≥ 3.12.