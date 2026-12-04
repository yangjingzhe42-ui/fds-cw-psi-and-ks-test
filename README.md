# fds-cw-psi-and-ks-test
# Group C experiment: KS vs PSI on synthetic blood pressure

COMP6235 Foundations of Data Science, group coursework, Topic 12 (Responsible AI Engineering).

This folder has the code and results behind the experiment part of our presentation *Watching the Data, Not the Patients* (slides 5, 6 and 8).

## What the experiment is about

In our case study a hospital uses a heart-risk model and pays an outside company to check it for data drift every month. A drift monitor needs a reference to compare new data with, so we wanted to know how much patient data the hospital actually has to send.

We made up systolic blood pressure data, added a known +6 mmHg shift from month 7, and checked whether two monitors catch it:

- **KS test on raw values:** the company gets every reading (the amber route in our data flow diagram)
- **PSI and binned KS on bin counts:** the hospital bins its own data and only sends how many records fall in each bin (the teal route)

Then we looked at what the counts still leak (differencing), what adding noise costs, and what per-feature tests miss (joint drift).

## How to run it

You need Python 3 with `numpy`, `pandas`, `scipy`, `matplotlib` and Jupyter.

1. Open `PSI_fds.ipynb` in Jupyter, VS Code or Colab.
2. Run all cells from top to bottom. It takes about 30 seconds.

The seeds are fixed, so you should get exactly the same numbers as on the slides. The notebook creates `figures_simple/` and `results_simple/` if they are not there, and writes all outputs into them.

## What is in the folder

| File | What it is |
|---|---|
| `PSI_fds.ipynb` | The notebook (code, outputs and explanations) |
| `dfd_psi.png` | Our data flow diagram, the same one as on slide 7 |
| `figures_simple/` | All figures made by the notebook |
| `results_simple/` | All tables and data made by the notebook |

The notebook follows the order of the slides:

| Section | What it does | Slide | Outputs |
|---|---|---|---|
| 1 | Makes the synthetic data | 5 | `synthetic_reference.csv`, `synthetic_monthly_data.csv` |
| 2 | Hospital bins the data, company computes PSI from counts | 4, 7 | `reference_summary.json`, `monthly_releases.json`, `monthly_psi.csv`, `raw_vs_summary.csv`, `psi_over_time.png` |
| 3 | KS vs PSI in one example run | 5 (chart) | `monthly_ks.csv`, `ks_vs_psi_summary.csv`, `ks_vs_psi.png` |
| 4 | The same experiment repeated 200 times | 5 (table) | `ks_repeated_runs.csv`, `ks_detection_rates.csv`, `ks_repeated_rates.png` |
| 5 | Changing sample size, shift, alpha and bins | 5 (box) | `ks_sensitivity_summary.csv`, `ks_sensitivity.png` |
| 6 | Differencing: removing one record shows its bin | 6 (chart) | `differencing_example.csv`, `psi_differencing.png` |
| 7 | Adding Laplace noise to the reference counts | 6 | `time_simulations.csv`, `noise_comparison.csv`, `psi_noise_rates.png` |
| 8 | Joint drift: correlation change between two features | 8 | `multivariate_blind_spot.csv`, `multivariate_blind_spot.png` |
| 9 | Summary: where each slide number comes from | all | none |
| Extra | 20 features and multiple testing (not on the slides) | none | `multiple_testing.csv`, `multiple_testing.png` |

`reference_summary.json` and `monthly_releases.json` are exactly what the company would receive on the teal route: the bin edges and reference counts once, then 7 counts a month. No raw values are in them.

## Main results

| Method (200 runs) | Raw records? | Detection | False alarms |
|---|---|---|---|
| KS, raw values | Yes | 97% | 3.4% |
| KS, bin counts | No | 91% | 0.8% |
| PSI, bin counts | No | 90% | 1.3% |

Detection is the share of months 7-12 that raised an alarm, and false alarms are the share of months 1-6. All three monitors caught the drift in every run.

- For one feature, counts were enough to detect drift, so patient records do not have to leave the hospital.
- Counts still leak. With two versions of the reference counts and one known removal, the 130-140 mmHg count goes from 426 to 425, which shows that record's bin.
- Noise costs accuracy. Laplace noise with ε = 0.1 on the reference counts raised PSI false alarms from 1.3% to 9.3%.
- Settings matter. KS caught a +3 mmHg shift in 21% of months at n = 50 but 91% at n = 500. PSI's fixed 0.1 rule gave 74% false alarms at n = 50 with 10 bins.
- Joint drift is missed. When the correlation between two features goes from 0 to 0.8, per-feature tests alarm in only 2.5-5% of runs, while a joint chi-square test catches it in 100%.

## Limits

- All data is synthetic. There are no real patients, names or IDs.
- The main experiment uses one feature and a sudden +6 mmHg jump. The +6 and the 7 bins were our own choices, not clinical rules.
- Binned KS is an indicative check, not a formal test.
- We did not test any identity attack, any attack using the raw KS values, or any attack after adding noise.
- The two sides (hospital and company) run in one notebook, so the trust boundary is only simulated.
