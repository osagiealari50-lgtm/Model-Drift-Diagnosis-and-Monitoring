# Task 4: Model Drift Diagnosis and Monitoring

An end-to-end data drift investigation and automated monitoring pipeline for a predictive loom-health vibration model (**Tantuvi Textiles** case study).

## Project Overview
A predictive maintenance model (`v1`) trained on vibration sensor data (`rms_g`, `kurtosis`, `spectral_centroid_hz`) performed well initially but degraded in production. This project diagnoses the root cause of the model's performance drop by joining production logs with verified technician labels, comparing feature distributions against the training reference window, correlating weekly sensor shifts with plant maintenance logs, and building a Z-score drift alarm system.

## Key Findings

### 1. Baseline vs. Production Feature Shift
Comparing the training baseline (`reference_window.csv`) against `1,087` deduplicated production readings:

| Feature | Reference Mean (Old) | Production Mean (New) | Difference | % Change |
| :--- | :---: | :---: | :---: | :---: |
| **`rms_g`** | `0.3109` | `0.3844` | `+0.0735` | **+23.65%** |
| **`kurtosis`** | `5.7557` | `5.6685` | `-0.0872` | **-1.52%** |
| **`spectral_centroid_hz`** | `150.9814` | `154.3156` | `+3.3343` | **+2.21%** |

### 2. Root Cause Analysis
* **Primary Drift (Hall B — Oct 5, 2026):** Weekly average `rms_g` in Hall B nearly doubled from `0.3369` to `0.6110`. Cross-referencing `docs/plant_change_log.md` revealed that IT updated all Hall B vibration loggers from **firmware 2.2 to firmware 2.3** on `05 Oct 2026`. Because `v1` was trained exclusively on RL-6 looms running firmware 2.2, the firmware change shifted sensor readings out of distribution.
* **Secondary Drift (Hall C — Oct 26, 2026):** A smaller upward shift occurred in Hall C (`rms_g` rising to `0.3501–0.3960` and `spectral_centroid_hz` reaching `171.61`) after six new **RL-9 looms** (`C-13` to `C-18`) were commissioned.
* **Week 13 Rollout (Hall A — Nov 30, 2026):** IT updated Hall A loggers to firmware 2.3 on `30 Nov 2026`, triggering immediate drift alarms in Week 13.

### 3. Drift Scoring & Week 13 Alarm Results
Using Z-score thresholds calculated from `reference_window.csv` (`OK`: $Z < 2.0$, `watch`: $2.0 \le Z < 3.0$, `alarm`: $Z \ge 3.0$):
* **Hall A:** `alarm` (`rms_g = 0.6010`)
* **Hall B:** `alarm` (`rms_g = 0.6215`)
* **Hall C:** `OK` (`rms_g = 0.3936`)

## Repository Structure
* `notebooks/model_drift_diagnosis.ipynb` — Complete Google Colab / Jupyter Notebook with data cleaning, EDA, weekly visualizations, drift alarm function, and management summary.
* `data/` — Reference window, production logs, verified technician labels, and Week 13 test batch.
* `docs/` — Model handover documentation (`handover_note_v1.md`) and factory event log (`plant_change_log.md`).
* `requirements.txt` — Python dependencies required to reproduce the analysis.

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com<your-username>/Task-4-Model-Drift-Diagnosis-and-Monitoring.git
   cd Task-4-Model-Drift-Diagnosis-and-Monitoring
