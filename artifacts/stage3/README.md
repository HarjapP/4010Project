# artifacts

- `stage2_checkpoint.pt` (~0.5 MB): Stage 2 selected model (TCN, HPO-tuned) with
  architecture spec, weights, scaler and imputation state. Written by the notebook
  (section 26) to the repository root; copy it here if you want it under `models/`
  and update `CHECKPOINT_PATH` accordingly.
- `artifacts/stage3/` (written by the notebook): `locked_finalist.pt`,
  `final_test_predictions.npz`, `lock_manifest.json`, result CSV tables,
  `environment.json`, `requirements-executed.txt`.
