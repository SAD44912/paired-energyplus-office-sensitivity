# Paired EnergyPlus Office-Building Sensitivity Analysis

Reproducibility materials for the ICCREM 2026 paper **“Sensitivity Analysis of Energy-Efficiency Parameters for a Reference Office Building under the Climate Conditions of Three Chinese Cities.”**

Repository: <https://github.com/SAD44912/paired-energyplus-office-sensitivity>

## Download the complete package

Download `paired-energyplus-office-sensitivity-v1.0.0.zip` from this repository and extract it to retain the original directory structure. The archive contains all 50 versioned files described below.

- Version: `1.0.0`
- Archive SHA-256: `232C02E758D0074F680AD0E9FC65B44F90D89B24F875EF738C980E943CC4B8EC`

## What is included

- The EnergyPlus reference-office IDF used as the controlled simulation model.
- The exact 200-point, eight-variable Latin hypercube design reused in Harbin, Shanghai, and Guangzhou (600 paired annual cases).
- Accepted EnergyPlus EUI results supporting the reported city-level statistics.
- Nested cross-validation, 2,000-bootstrap rank-stability, within-design sample-size convergence, XGBoost total-effect, and fixed-target validation outputs.
- The 42-case direct EnergyPlus validation manifest and summary results.
- Scripts for regenerating the parameter design, analyses, verification tables, and revised figures.

The manuscript, author contact information, and CSWD/EPW files are **not** included.

## Reproducibility metadata

- EnergyPlus: 26.1.0, build `6f2e40d102`.
- Reported run environment: 64-bit Windows 11 Home, build 26200.
- Reference IDF: `model/ASHRAE901_OfficeMedium_STD2019_Denver.idf`.
- Simulation period: January 1–December 31 of the synthetic reference year encoded by each EPW.
- Sampling: `scipy.stats.qmc.LatinHypercube(d=8, seed=20260720)`, scrambled strength-1 design, 200 points, independent continuous uniform marginals, no imposed correlations.
- Sample-size check: 1,000 random paired orderings with nested prefixes of 50, 75, 100, 125, 150, 175, and 200 points.
- Rank uncertainty check: 2,000 nonparametric bootstrap resamples per city.
- Global robustness check: XGBoost surrogate evaluated with two eight-dimensional matrices obtained from one scrambled 16-dimensional Sobol design (`2^17` rows per base matrix). These are surrogate-based indices, not direct EnergyPlus Sobol runs.

## Weather inputs

The weather data are identified below but are not redistributed. Obtain the corresponding CSWD EPW files through an authorized source and place them in `weather/`, or set the `WEATHER_DIR` environment variable to their directory.

| City | Station ID | Required filename | SHA-256 |
|---|---:|---|---|
| Harbin | 509530 | `CHN_Heilongjiang.Harbin.509530_CSWD.epw` | `C6A8AB7F08E540E14853950BC5808BEF042D2007ACB19064B8B491B8C5B1C30F` |
| Shanghai | 583620 | `CHN_Shanghai.Shanghai.583620_CSWD.epw` | `ABA93C03542042B4DA278198119F5B6966AFF75E1B2C1EB04ACD749F5E5671F3` |
| Guangzhou | 592870 | `CHN_Guangdong.Guangzhou.592870_CSWD.epw` | `8ABA1405CF372B1266858ED2455D3B45D43A20315F9E450E72373D5A70B4A026` |

See `weather/README.md` for placement instructions.

## Directory map inside the archive

- `model/` and `templates/`: source IDF and the byte-identical script-compatible copy.
- `scripts/`: simulation, analysis, bootstrap, convergence, global-sensitivity, direct-validation, and figure scripts.
- `output_v4/params_all_v4.csv`: complete 600-row paired design table.
- `output_v4/simulation_results_v4_final.csv`: accepted annual EUI results.
- `output_v4/analysis_v4/tables/`: nested-CV, paired-comparison, bootstrap, and model-importance outputs.
- `output_v4/scenarios_v4/`: fixed baseline, operational, and combined scenario results.
- `output_v4/single_measure_validation_v7/`: 42-case manifest and archived direct-simulation results.
- `results/`: convergence, coefficient intervals, nonlinear/global comparisons, fixed-target rank comparison, and Guangzhou end-use decomposition.
- `figures/`: reviewer-revision figures and source tables.
- `DATA_DICTIONARY.md`: definitions of the principal input and result fields.

## Quick verification without rerunning EnergyPlus

Install Python 3.12 and the pinned packages:

```text
python -m pip install -r requirements.txt
python scripts/verify_inputs.py
python scripts/audit_existing_evidence.py
python scripts/sobol_xgb.py
python scripts/summarize_fixed_target_validation.py
python scripts/make_revision_figures.py
```

The accepted results allow all statistical checks to be rerun without repeating the 600 annual EnergyPlus simulations.

## Full EnergyPlus reproduction

Install EnergyPlus 26.1.0 and provide the executable and authorized weather-file directory. Example for Windows PowerShell:

```powershell
$env:ENERGYPLUS_EXE = 'C:\path\to\EnergyPlusV26-1-0\energyplus.exe'
$env:WEATHER_DIR = 'C:\path\to\CSWD_EPWs'
python scripts/run_pipeline_v4.py validate
```

Main commands:

```text
python scripts/run_pipeline_v4.py params
python scripts/run_pipeline_v4.py simulate
python scripts/run_pipeline_v4.py retry
python scripts/analyze_v4.py
python scripts/bootstrap_rank_stability_v4.py
python scripts/single_parameter_validation_v7.py
```

`simulate` performs 600 annual EnergyPlus runs and may take several hours. New direct-validation runs are written to `reproduction_runs/` so the archived reference tables are not overwritten.

## Key checksums

- Source IDF: `1D98D3BB808BA3CE69FE3200029A11552E4617FC3CBEEF0625C7AD41F03E0412`
- Paired sample matrix: `EEB07935BA815EB764E2BB1109C717D1F004ED83CCB5A2ADE3E7ACA9B07F799B`
- Accepted 600-run result table: `49C736679F8BACCA094D5340A037DCB53700FE5FB7533CA9BD518E01989C18C9`

## Interpretation boundary

These files document deterministic simulations of a public reference building. They are not measured building data and do not establish regulatory, technical, economic, comfort, carbon, or constructability feasibility. Equipment and lighting changes are internal-load scenarios; application to a real project requires measured-data calibration and project-specific evaluation.
