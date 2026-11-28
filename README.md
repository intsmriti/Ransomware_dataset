# Ransomware-Related Disruption in U.S. Hospitals — Replication Pack

Everything in the thesis and slides can be rebuilt from the three raw files with one command.
Nothing in this folder was typed by hand: every number comes from a script and an output file.

## 1. Quick start

```bash
pip install -r requirements.txt          # Python 3.10+
# put the 13 raw CSV files (see section 2) in  data_raw/
cd scripts
python run_all.py                        # about 5-10 minutes (permutation tests are the slow part)
```

Results land in `datasets/` (merged data) and `results/` (tables, figures, logs).
You can also skip the raw data and just open the finished datasets:

* `datasets/attack_level_dataset.csv`  - one row per hospital-attack (149 rows)
* `datasets/hospital_year_panel.csv`   - one row per hospital-year (19,281 rows)
* `thesis_dataset.xlsx`                - both tables plus the data dictionary in one workbook
* `datasets/data_dictionary.csv`       - what every column means


## 1b. Google Colab (shows the same charts as the slides)

1. Open https://colab.research.google.com -> File -> Upload notebook -> `Colab_Thesis_Results.ipynb`.
2. Run all cells (Runtime -> Run all). When asked, upload `thesis_replication_pack.zip`.
3. `MODE = "quick"` (default) displays the finished charts and tables in seconds.
   `MODE = "full"` first re-runs every script from `data_raw/` (5-10 min) - needs the raw CSVs inside the zip.
4. The last cell downloads `thesis_figures.zip` (the 5 slide charts as PNG).

Charts are also saved in `results/figures/` (fig1 ... fig5) and their numbers in `results/*.csv`.

## 2. The three raw datasets

| Dataset | Files | Rows | What one row is | Used for |
|---|---|---|---|---|
| **THREAT** ransomware incidents | `threat_database.csv` | 4,349 | a hospital (160 are attacked, the rest are nearby "neighbor" hospitals) | which hospitals were attacked, when, and the two disruption flags |
| **Medicare Inpatient Hospitals by Provider** | `Medicare_IP_Hospitals_by_Provider_2016..2021.csv` | 19,281 in total | a hospital-year | patient numbers: discharges, payments, risk score, length of stay |
| **CMS Hospital Cost Reports** | `CostReport_2016..2021_Final.csv` | about 6,100 per year | a hospital-fiscal-year report | beds, occupancy, finances, rural/urban, ownership, metro area (CBSA) |

## 3. How the three datasets are combined

```
THREAT (who/when)          Medicare (patients)             Cost reports (capacity)
 medicare_id  ---------->  Rndrng_Prvdr_CCN  <----------  Provider CCN
              same 6-digit CMS Certification Number (CCN) = the join key
```

**Step 1 - Build the attack table (THREAT only).** Keep rows with `attacked = 1` (160 records). Drop repeats of the
same hospital in the same attack (`ccn` + `threat_id`) -> **149 hospital-attack observations, 148 hospitals, 74
attack events.** Disruption category = `er_diversion + cancel_delay` -> 0 (neither documented), 1 (one), 2 (both):
64 / 51 / 34 observations.

**Step 2 - Align time. This is the most important step.** The three sources use different calendars, so every attack
is matched to the right period *before* it happened:

* Medicare: the **calendar year before the attack** (`pre_*` columns). Attacks in 2016 have no earlier file and
  drop out of the main prediction analysis. Same-year values are kept as `same_*` columns.
* Cost report: the **latest full fiscal year that ended before the attack date** (`c_*` columns). Only reports
  covering 300-400 days are kept; if a hospital has several reports in a file, the one with the latest year-end is kept.

Why: predictors must describe the hospital *before* the attack. Earlier versions of the thesis used 2024 hospital
data for 2016-2021 attacks, which cannot be pre-attack risk factors.

**Step 3 - Add the neighbors (cost reports).** For each attacked hospital, take the *other acute-care hospitals*
(facility types STH, CAH, CH) in the **same CBSA (metro area)** whose cost report ended in the 24 months before the
attack. Their spare beds = beds x (1 - their own observed occupancy), summed.
Occupancy = total inpatient days / bed-days available (from the cost report).

**Step 4 - Create the analysis samples.**

| Sample | Rule | Size |
|---|---|---|
| Classification (primary, S2) | attack in 2017-2021 with a Medicare file for the year before | 117 observations, 57 events |
| Classification (with cost-report predictors, S3 / O2) | plus a pre-attack cost report | 114 observations, 55 events |
| Stress test | pre-attack cost report with valid occupancy, metro CBSA code, >=1 acute-care neighbor | 84 observations (87 before the neighbor rule), 37 events |
| Event study | first attack in 2017-2021, hospital observed in every year of the window | 116 attacked hospitals vs 3,034 never-attacked comparison hospitals |

Comparison hospitals in the event study are never attacked **and** not flagged as neighbors in THREAT.

## 4. Where each number on the slides comes from

| Slide / thesis item | Script | Output file |
|---|---|---|
| Data counts (149 / 148 / 74; 64-51-34) | `build.py` | `results/logs/01_build.txt` |
| RQ1 prediction: S1, S2, S3 (balanced accuracy, permutation p) | `clf.py` | `results/logs/02_classification.txt` |
| RQ1 strengthening: ordinal, binary, extended, Holm p, time split | `strengthen.py` | `results/logs/07_strengthening.txt` |
| RQ2 stress test (assumed vs observed occupancy) | `stress.py` | `results/stress_results.csv` |
| RQ3 event study (discharges, payments, robustness) + figure | `eventstudy.py` | `results/eventstudy_results.csv`, `results/fig_eventstudy.png` |
| Subgroup Holm tests, leave-one-event-out | `extra_checks.py` | `results/subgroup_holm.csv`, `results/leave_one_event_out.csv` |
| Observed attacked/neighbor volume change, shortfall vs observed | `validate.py` | `results/logs/05_observed_validation.txt` |
| Merged datasets | `make_datasets.py` | `datasets/*.csv`, `thesis_dataset.xlsx` |
| Stress test: occupancy vs demand definition, and neighbour-definition robustness | `stress_robustness.py` | `results/stress_decomposition.csv`, `results/neighbor_robustness.csv` |
| Event-study validity: balance, pre-trends, clustering, pandemic split, leave-one-event-out, placebo | `event_validity.py` | `results/event_balance.csv`, `event_validity.csv`, `event_leave_one_out_all.csv`, `event_placebo_draws.csv`, `event_cluster_sizes.csv` |

## 5. Method definitions (short)

* **Prediction (RQ1):** class-balanced logistic regression, decision tree and a most-frequent baseline. Median imputation
  and scaling are fitted inside each training fold. 5-fold x 10 repeats, **grouped by attack event** so hospitals from one
  attack never sit in both training and test folds. Metric: balanced accuracy (chance = 0.333). Permutation test: labels
  shuffled 300 times. Six specifications are Holm-corrected together.
* **Stress test (RQ2):** displaced = attacked beds x its occupancy x loss rate (10/25/50%); spare = neighbors' beds x
  (1 - their occupancy); shortfall = max(displaced - spare, 0). Compared with assumed 70/85/95% occupancy. These are
  bed-equivalents, not real patients.
* **Event study (RQ3):** for each attack-year cohort, attacked hospitals vs never-attacked hospitals, years -2 to +1,
  year -1 as baseline, hospital and year fixed effects, errors clustered by attack event.

## 6. Limits to keep in mind

* Disruption labels record what was *reported*; "not documented" does not mean "did not happen".
* Annual Medicare data cannot see outages lasting days; the event study gives bounds, not proof of no effect.
* Capacity-loss rates are assumed; annual occupancy hides peak demand; cost-report beds are not staffed beds.
* 57 events is a small sample, and one event (27 Sep 2020, 22 hospitals) can dominate subgroup results.
