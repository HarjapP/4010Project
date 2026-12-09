# AISE 4010 Project - Group 08: Air-Quality Forecasting

Deep Learning for Time Series, Course Project 2026.

## Problem

Forecast the next **six hourly benzene concentrations** (`C6H6(GT)`, ug/m3) from the
preceding **72 hours** of seven lagged variables (`C6H6(GT)`, `PT08.S1(CO)`,
`PT08.S2(NMHC)`, `PT08.S5(O3)`, `T`, `RH`, `AH`).

## Dataset

UCI Air Quality (De Vito et al., 2008), hourly sensor/reference data from one Italian
city, 2004-2005. CC BY 4.0. Full details and download steps: [`data/README.md`](data/README.md).

## Repository contents

| Path                             | Purpose                                                                         |
| -------------------------------- | ------------------------------------------------------------------------------- |
| `AISE4010_Project_Group08.ipynb` | Single authoritative notebook (Stages 1-3, all modelling, analysis and figures) |
| `README.md`                      | This file                                                                       |
| `requirements.txt`               | Dependencies                                                                    |
| `data/README.md`                 | Data source, licence, placement                                                 |
| `models/README.md`               | Description of saved checkpoints/artifacts                                      |
| `artifacts/stage3/`              | Outputs written by the notebook (tables, locked finalist, manifest)             |

## Setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Tested with Python 3.13.1, Windows 11, **CPU only** (no GPU needed).

## Data placement

Put `AirQualityUCI.csv` at `data/AirQualityUCI.csv` (see `data/README.md`).

## Exact run order

1. Install requirements and place the data as above.
2. `jupyter lab` -> open `AISE4010_Project_Group08.ipynb`.
3. Kernel -> Restart Kernel and Run All Cells (top to bottom, once). Do not skip or reorder cells.
   Headless alternative:
   `jupyter nbconvert --to notebook --execute --inplace AISE4010_Project_Group08.ipynb`
4. Outputs: `stage2_checkpoint.pt` (repo root) and `artifacts/stage3/*`.

Seeds are fixed (seed 42). The Stage 3 final-test cell runs the frozen candidates against
the test split exactly once and caches predictions; re-running shows the cache and errors
out on an experiment-fingerprint mismatch instead of silently re-testing. To redo from
scratch, delete `artifacts/stage3/` and re-run.

## Expected runtime

**approx. 12 minutes on CPU.** Individual model
fits take seconds to a few minutes; the HPO grids and Stage 3 refits dominate.

## Headline results (test, observed origin/horizon pairs, RMSE in ug/m3)

Locked finalist (TCN, selected on validation only): test RMSE 3.95 / MAE 2.92, about
42% lower RMSE than persistence (6.84). See Table S3-6 in the notebook.

## Final commit

Final submission commit hash: Needs to be done

Repository URL: https://github.com/HarjapP/4010Project

## Group members

Haneen Altahan -- 251376108
Ghena Ellaw -- 251279687
Harjap Panaich -- 251375990
Sarah Nahshal --

## Notes

The optional Jetson edge-deployment work is in a separate notebook and is not part of the graded Stage 3 evidence (file name is jetson_deployment.ipynb).
