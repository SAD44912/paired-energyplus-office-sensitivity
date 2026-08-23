# Data dictionary

## Paired parameter and simulation tables

The principal files are `output_v4/params_all_v4.csv` and `output_v4/simulation_results_v4_final.csv`.

| Field | Meaning | Unit |
|---|---|---|
| `sample_id` | Indexed paired simulation case | none |
| `city` | Climate-condition label (`Harbin`, `Shanghai`, or `Guangzhou`) | none |
| `wall_u` | Exterior-wall thermal transmittance | W/(m2 K) |
| `roof_u` | Roof thermal transmittance | W/(m2 K) |
| `window_u` | Exterior-window thermal transmittance | W/(m2 K) |
| `wwr_actual` | Verified geometric window-to-wall ratio | fraction |
| `lighting_lpd` | Lighting power density | W/m2 |
| `equipment_lpd` | Plug/process equipment power density | W/m2 |
| `cooling_setpoint` | Cooling temperature setpoint | degC |
| `heating_setpoint` | Heating temperature setpoint | degC |
| `EUI` | Annual Total Site Energy divided by Total Building Area | kWh/(m2 yr) |

## Direct-validation files

`output_v4/single_measure_validation_v7/scenario_manifest_v7.csv` defines 42 fixed-target cases: one baseline, eight single-parameter cases, four cumulative cases, and one all-eight-parameter case per city. `simulation_results_v7.csv` records their EnergyPlus outcomes, while `energy_saving_summary_v7.csv` contains savings relative to each city's fixed baseline.

## Sensitivity and robustness outputs

- `model_performance_nested_cv.csv`: outer-fold model metrics for MLR, RF, and XGBoost.
- `linear_shap_importance_by_city.csv`: mean absolute centered MLR contributions used for the main ranking.
- `bootstrap_rank_stability_summary_v4.csv`: 2,000-resample rank-frequency summaries.
- `nested_subsample_convergence.csv`: within-design convergence across nested sample sizes.
- `standardized_coefficients_and_intervals.csv`: standardized coefficients and bootstrap intervals.
- `xgb_surrogate_sobol.csv`: surrogate-based first- and total-order indices.
- `mlr_xgboost_rank_comparison.csv`: MLR and XGBoost ranking comparison.
- `guangzhou_window_u_end_use.csv`: end-use decomposition for the reported Guangzhou window-U response.

Field names are retained from the executable analysis files. The manuscript's phrase “window U-value” refers to the exterior-window system; exterior-door thermal resistance was held fixed and was not sampled.
