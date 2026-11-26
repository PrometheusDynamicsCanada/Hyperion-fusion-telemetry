# Hyperion: Retrospective Tokamak Disruption Warning Archive

*Standalone Fusion Research Archive by [Prometheus Dynamics](https://prometheusdynamics.ca/hyperion/) · [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)*

Sudden plasma disruptions can damage tokamak vessel components unless mitigation systems receive at least 30 milliseconds of advance warning before thermal quench. Using strictly causal diagnostic histories (only past measurements available at each timestamp), we evaluated Hyperion warning performance across archived discharges from four tokamaks.

Across 4,121 supervised holdout evaluations (4,114 unique discharges), Hyperion detected 80.62% of disruptions on ASIPP EAST (3.88% false-alarm rate, 168.50 ms median warning lead time) and 63.98% on General Atomics DIII-D (1.93% false-alarm rate, 164.50 ms median lead time), alongside 61.65% to 73.17% recall on MIT Alcator C-Mod and 98.66% capture (1,990 of 2,017 disruptions, 151.18 ms mean lead time) in a separate disruptive-only scan of 12,693 UKAEA MAST discharges.

All results are retrospective offline archive replays rather than live reactor control; the two C-Mod cohorts use different flattop versus ramp-down window definitions (with only 6 non-disruptive shots in the 47-shot full-window subset), and the MAST capture scan did not score non-disruptive false alarms.

This repository contains the shot-level CSV evaluation matrices, figures, and offline verification scripts across all four tokamak archives.

![Multi-Tokamak Detection Rate, False-Alarm Rate, and Warning Horizons](figures/reactor_operational_comparison.png)
*Summary figure: Supervised holdout recall, false-alarm rate, and pre-quench warning lead times relative to the 30 ms mitigation valve reference.*

**[Read the detailed results](#detailed-results) · [Verify the data](#verify-the-data) · [Research inquiries](mailto:william@prometheusdynamics.ca?subject=Hyperion%20Archive%20Inquiry) · [Program overview](https://prometheusdynamics.ca/hyperion/)**

---

<a id="detailed-results"></a>
## Executive Summary (`4,121` Supervised Evaluations Across `4,114` Unique Discharges + `12,693`-Discharge MAST Scan)

| Tokamak Cohort | Grid | Evaluated (`N`) | `TP / FP / FN / TN` | Recall `(↑)` | False-Alarm Rate `(↓)` | Precision `(↑)` | F1 `(↑)` | Warning Lead Time `(↑)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ASIPP EAST** *(flattop)* | `50 ms` | **`2,124`** | `549 / 56 / 132 / 1,387` | **`80.62%`** | `3.88%` | `90.74%` | **`85.38%`** | `168.50 ms` *(med)* / **`524.02 ms`** *(mean)* |
| **GA DIII-D** *(flattop)* | `20 ms` | `1,276` | `119 / 21 / 67 / 1,069` | `63.98%` | **`1.93%`** | `85.00%` | `73.01%` | `164.50 ms` *(med)* / `302.67 ms` *(mean)* |
| **MIT C-Mod Vault** *(full)* | `1.0 ms` | `47` | `30 / 2 / 11 / 4` | `73.17%` | `33.33%` *(`n=6` non-disr)* | **`93.75%`** | `82.19%` | **`195.10 ms`** *(med)* / `264.43 ms` *(mean)* |
| **MIT C-Mod Archive** *(flattop)* | `10 ms` | `674` | `82 / 37 / 51 / 504` | `61.65%` | `6.84%` | `68.91%` | `65.08%` | `142.50 ms` *(med)* / `186.46 ms` *(mean)* |
| **UKAEA MAST** *(capture scan)* | `L2` | `2,017` *(of 12,693)* | `1,990` TP / `27` FN *(disr-only)* | `98.66%` | Unscored *(disr-only)* | Unscored | Unscored | `151.18 ms` *(mean)* (`5.04x` `30 ms` ref) |

---

<a id="verify-the-data"></a>
## Inspect the Evidence & Reproduce Supported Checks Offline

- **Commands:** `python scripts/verify_classification_metrics.py` & `python scripts/audit_anomalies.py`
- **Dependencies & measured runtime:** Python 3 + `numpy` + `pandas` (`0` credentials, **`~0.45 s`** measured runtime; verifies confusion matrices, causal lead times, `(tokamak, SHOT_ID)` deduplication, and `7`-shot C-Mod reconciliation).
- **Archive evaluation inquiries:** [william@prometheusdynamics.ca](mailto:william@prometheusdynamics.ca) | [prometheusdynamics.ca/hyperion](https://prometheusdynamics.ca/hyperion)

---

## Lead-Time Horizons, C-Mod 7-Shot Reconciliation, MAST Cohorts & Figures

<details>
<summary><strong>1. Operational Lead-Time Horizons (>= 30/50/100/200 ms) & C-Mod 7-Shot Reconciliation - Click to expand</strong></summary>

| Supervised Cohort | Disruptions | `>= 30 ms` (`All / TP`) | `>= 50 ms` (`All / TP`) | `>= 100 ms` (`All / TP`) | `>= 200 ms` (`All / TP`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **ASIPP EAST (`N = 2,124`)** | `681` | **`80.62%`** (`100.0%`) | **`80.62%`** (`100.0%`) | **`67.99%`** (`84.3%`) | `33.92%` (`42.1%`) |
| **GA DIII-D (`N = 1,276`)** | `186` | `61.83%` (`96.6%`) | `57.53%` (`89.9%`) | `41.94%` (`65.5%`) | `28.49%` (`44.5%`) |
| **MIT C-Mod Vault (`N = 47`)** | `41` | `68.29%` (`93.3%`) | `63.41%` (`86.7%`) | `56.10%` (`76.7%`) | **`34.15%`** (`46.7%`) |
| **MIT C-Mod Archive (`N = 674`)** | `133` | `54.89%` (`89.0%`) | `50.38%` (`81.7%`) | `42.11%` (`68.3%`) | `21.80%` (`35.4%`) |

- **C-Mod 7-shot reconciliation ([`cmod_cross_cohort_reconciliation.csv`](data/holdout/cmod_cross_cohort_reconciliation.csv)):** `5` post-flattop ramp-down quenches (`1150505013`, `1150731016`, `1160413033`, `1160426005`, `1160615026` at `1,607.8-1,928.0 ms` above the `1,540.3 ms` flattop ceiling), `1` flattop-end boundary quench (`1140731003` at `1,442.7 ms`), and `1` concordant flattop disruption (`1140808001` at `1,293.9 ms` lab clock). Disjoint sensitivity (`4,107` shots): `< 1.2 pp` shift.

</details>

<details>
<summary><strong>2. UKAEA MAST 7-Cohort Breakdown (12,693 Discharges), Shot #30421 & Figures - Click to expand</strong></summary>

| MAST Shot Range | Scanned | Disruptions | Detected `(↑)` | Missed `(↓)` | Capture Recall `(↑)` | Warning *(mean)* `(↑)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **10000-19999** | `5,626` | `740` | `738` | `2` | `99.73%` | `115.6 ms` |
| **20000-20999** | `749` | `130` | `129` | `1` | `99.23%` | `162.6 ms` |
| **21000-23999** *(3 cohorts)* | `1,753` | `329` | `329` | **`0`** | **`100.00%`** | `173.0-188.1 ms` |
| **24000-24999** | `752` | `97` | `94` | `3` | `96.91%` | **`196.1 ms`** |
| **25000-30000** | `3,813` | `721` | `700` | `21` | `97.09%` | `167.5 ms` |
| **Total / Weighted** | **`12,693`** | **`2,017`** | **`1,990`** | **`27`** | **`98.66%`** | **`151.18 ms`** |

*(UKAEA MAST Shot `#30421` [`shot_30421_discharge_outcome.json`](data/MAST/shot_30421_discharge_outcome.json): `362.50 ms` verified warning lead time. Internal PINN architectures, channel formulas, normalization constants, and thresholds are withheld. Upstream citations: UKAEA MAST CC-BY-4.0; Montes et al. 2019 & Zhu et al. 2021 `doi:10.7910/DVN/XIOHW1`; MIT PSFC C-Mod.)*

![Multi-Tokamak Benchmark](figures/cross_reactor_benchmark.png)

![Precision-Recall Curve](figures/precision_recall.png)

![Warning Window Distribution](figures/warning_window_distribution.png)

</details>
