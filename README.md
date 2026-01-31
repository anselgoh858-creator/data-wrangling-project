Got it — you want it in **GitHub README Markdown** with `##` headings, `---` separators, and **bold**.

---

# Formula 1 Safety-Car Strategy — Data Wrangling & Baseline Model Validation

This project builds an end-to-end **data wrangling + validation pipeline** on multi-table F1 data to answer a strategy question:

> **At the first lap of a Safety-Car (SC) window, should a car *PIT* or *STAY*?**

Raw relational CSVs are transformed into a clean **decision table** and validated with simple **baseline models** so that performance reflects **data quality, feature relevance, and pipeline robustness**.

---

## Project Overview

### Data Wrangling & Integration

* **Multi-table ingest & schema alignment:** `laps`, `pit_stops`, `results/standings`, `races`, `drivers`, `constructors`, `circuits`

  * Safe dtypes and consistent keys (e.g., `raceId`, `driverId`)

* **Context-aware imputation:**

  * **Year/date mapping:** `year` / `date` mapped from `races` via `raceId`; `year` derived from `date` as fallback
  * **Season/qual fields** (e.g., `season_points`, `qual_pos`): median within **(year, circuitId)**, then global median
  * **Driver car number:** driver-wise **mode**
  * **`q_best_ms`:** built from **q3 → q2 → q1**, parsed to ms, filled by **race-median → year-median → global median**
  * **Safety-Car flags:** scraped SC lap intervals from race Wikipedia pages (rate-limited), merged to create `under_sc` per lap

---

### Feature Engineering at SC Start

At the **first SC lap**, features include:

* **Race context:** `pos_at_sc`, `laps_remaining`, `sc_lap_bucket` (early/mid/late)
* **Tyre & pit context:** `tyre_age_laps` (laps since last pit), `cars_pitting_this_lap_all`, `teammate_pitting_flag`
* **Track position:** `gap_ahead_ms`, `gap_behind_ms`
* **Pit-lane loss prior:** `pit_loss_s`

  * Median Δ vs non-pitters on the same SC lap, with **race/circuit/global** fallbacks
* **Recent pace proxy:** `pace_rank_last5`

  * Rank of median of last 5 **green-flag** laps (lower = faster)

---

## Decision Table & Label

* **One row per driver × SC window**, captured at the **first SC lap**
* **Action actually taken:**

  * `t = 1` if pitted during the SC window, else `t = 0`
* **Outcome label:**

  * `y_gain = 1` if position at **SC end + 3 laps** improves vs `pos_at_sc`, else `0`

---

## Baseline Model as a Data-Quality Validator

Instead of treating modeling as the end goal, baselines validate the wrangled dataset:

* **Logistic Regression (policy simulation):**

  * Uses numeric features + interaction terms with `t` to estimate **P(gain | features, action)**
  * Recommendation:

    * Compute **P(gain | PIT)** and **P(gain | STAY)** by toggling `t`
    * Choose the higher probability
    * Report **uplift = P(gain|PIT) − P(gain|STAY)**

* **Naive “Always PIT” baseline:**

  * Evaluates the trivial policy on the same splits

* **Simple Random Forest:**

  * Non-linear reference to check whether patterns persist beyond linear assumptions

---

## Evaluation Protocol & Metrics

* **Leakage-safe splitting:** train/test by `raceId`

  * No lap/driver from a test race appears in training
* **Metrics:** **Accuracy**, **Balanced Accuracy** (handles gain/no-gain imbalance)
* **Diagnostics:** confusion matrix (test), uplift distribution, recommendation counts

---

## Technical Highlights

* Multi-table joins into a unified lap-level base with SC context
* Deterministic, context-aware imputation & mapping for `year`, `date`, `q_best_ms`, standings, driver number
* SC-specific feature engineering (gaps, pace rank, pit-loss priors)
* Counterfactual policy estimation via **action toggling**
* Race-level splits to prevent temporal/identity leakage

---

## Tech & Tools

* **Python**
* **Pandas, NumPy**
* **scikit-learn**
* **Matplotlib, Seaborn**
* **BeautifulSoup / Requests** (SC scraping)
* **Jupyter Notebook**

