# Building Data Genome 2 – Where Does the Energy Bill Go Above Normal?

**Question:** How much of the electricity bill is above what each building *should* use, and in which building?

We learned each building's normal electricity use from 2016, predicted what it should use in 2017, and compared that with what it actually used. The gap is shown in kWh and in dollars, and turned into a monthly check that a facilities team can run.

> Workintech Data Analyst Bootcamp (DATA0826.2) team project · Tansu Uludağ, Furkan Yurtbak, Ümit Kargacı

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tansuuludag/building-data-genome-2-dbt/blob/main/notebooks/bdg2_enerji_analizi_ve_tahmin.ipynb)

📄 [Full presentation (PDF)](docs/BDG2_Enerji_Analizi.pdf)

## Key findings

| | |
|---|---|
| Buildings in the scorecard | 1,505 (1,423 with a full year of 2017 data) |
| Electricity cost, 2016–2017 | $406.5 million |
| Reliable model (CV(RMSE) < 25%) | 890 buildings |
| Flagged (more than 10% above expected) | **42 buildings** |
| Gap in flagged buildings | **6.94 GWh ≈ $874,543** (2017) |
| Share of the gap in the top 10 buildings | **69%** |

- **Calendar:** the median building uses 12.5% less on weekends and 13.4% less on public holidays. Offices drop most (18.5%), lodging barely changes (2.0%).
- **Temperature:** 29.6% of buildings use more in heat, 24.5% more in cold. Climate decides the direction: 55.6% of Washington buildings react to heat, 54.2% of Cardiff buildings to cold.
- **Concentration:** the gap is not spread evenly. Ten buildings carry 69% of it; one campus (Berkeley) carries 42%.
- **Monthly check:** a simple rule (cumulative gap above 10% for two months in a row) catches 41 of the 42 flagged buildings, on average 4.5 months into the year.

**Recommendation:** start with the top 10 buildings, run the monthly check, and measure after one quarter whether the gap closed. The other 32 flagged buildings serve as the comparison group.

![Flagged buildings](docs/images/42_bina.png)
![Top 10 buildings](docs/images/ilk_10_bina.png)
![Monthly check for one building](docs/images/chad.png)

## Pipeline

```
GitHub (BDG2 raw CSV)
   │  Colab: load
   ▼
BigQuery  bdg2_raw
   │  dbt: staging → intermediate → marts
   ▼
BigQuery  marts (dim_building, fct_building_daily)
   │  Colab: LightGBM model
   ▼
BigQuery  bdg2_ml.predictions_daily
   │  dbt
   ▼
BigQuery  fct_building_scorecard  ──►  Power BI
```

## dbt layers

| Layer | Models | What it does |
|---|---|---|
| **Sources** | `bdg2_raw` (4 tables), `bdg2_ml` (1 table) | Raw data and model output |
| **Seeds** | `holidays`, `site_locations`, `electricity_prices` | Public holidays (US, GB, IE, CA-ON), site cities, commercial electricity prices |
| **Staging** | `stg_metadata`, `stg_weather`, `stg_electricity_raw`, `stg_electricity_clean`, `stg_ml_predictions_daily` | Rename columns, fix codes, wide → long (UNPIVOT) |
| **Intermediate** | `int_electricity_cleaned`, `int_weather_daily`, `int_building_daily` | Cleaning rule, hourly → daily, join weather, holidays and prices |
| **Marts** | `dim_building`, `fct_building_daily`, `fct_building_scorecard` | Star schema for analysis and dashboards |

### Cleaning rule

The ready-made "clean" version of BDG2 only removes all zero readings. We use our own rule:

- Zero runs of **24 hours or more** → NULL (meter or data failure). Shorter zero runs are kept (the building may really be closed).
- Readings above **5 × the building's 99th percentile** → NULL (spikes).
- A day counts only if **at least 20 of 24 hours** have data.

### Prices

| Region | Source |
|---|---|
| US states | EIA Electric Power Annual, Table 2.10 (commercial) |
| GB | BEIS Quarterly Energy Prices, Table 3.4.1 (non-domestic, excl. CCL) |
| IE | SEAI / Eurostat (non-household, excl. VAT) |
| CA-ON (Ottawa) | Hydro-Québec, Comparison of Electricity Prices 2016 and 2017 (medium power, 100,000 kWh / 500 kW, excl. tax) |

Local currencies are converted to USD with yearly average exchange rates (Federal Reserve G.5A).

## Model

This is a **regression problem**: the target is daily kWh.

- **Baseline model:** the building's 2016 average for the same day of the week (holidays excluded). It knows nothing about weather and is the benchmark the ML model has to beat.
- **LightGBM regression:** a gradient-boosted tree model that corrects the baseline for weather, calendar and season. The target is *actual / baseline*, so one model learns all buildings together while each building keeps its own level. Features: temperature (mean, max, min), dew point, heating and cooling degree days, day of week, weekend, holiday, month, week of year, site, primary use, floor area.
- **Model choice per building:** both models were trained on January–September 2016 and tested on October–December 2016. Each building uses the model with the lower error. LightGBM won in 864 buildings, the baseline in 559. 2017 was not used for this choice, so there is no leakage.
- **Metric:** CV(RMSE) = RMSE / mean daily use. ASHRAE Guideline 14 uses 15% for monthly and 30% for hourly data; for daily data we use 25%.

| 2017 median CV(RMSE), 1,423 buildings | |
|---|---|
| Baseline | 22.7% |
| LightGBM | 20.8% |
| Chosen per building | **19.7%** |

**Threshold sensitivity:** between 20% and 30% the number of flagged buildings moves from 26 to 62, and the flag rate rises with the threshold. Above 25%, model error starts to mix into the gap, so 25% is used.

## Limits

- A flagged building is a **candidate for review**, not proven waste. Its use may have changed.
- 2016 is taken as normal, so the gap is a **lower bound**.
- Cost = measured kWh × official commercial price (no taxes or demand charges), not the real bill.
- 29 buildings with a gap above 25% are kept on a separate list: most likely meter or data issues, to be checked first.
- Only electricity is modelled; many buildings heat with steam or gas.

## How to run

```bash
dbt deps
dbt seed
dbt build
```

`fct_building_scorecard` needs `bdg2_ml.predictions_daily`. Run the Colab notebook (section 9) before building it.

## Data

Miller, C. et al. (2020). *The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition.* Scientific Data. [GitHub](https://github.com/buds-lab/building-data-genome-project-2)
