# Friend-style additions (original notebooks unchanged)

This package preserves **every byte of every original file** and adds a friend-style result folder per model, copied saved model/metrics/prediction files, model metadata, comparison figures and one additional dashboard notebook.

**No existing code cells, output cells, models, train/test data or data-loading paths have been edited.**

## Run order
Member 1 (Drive original CSV) → Members 2–6 (result/shared_data) → final comparison → optional dashboard.

## Important limitation
Existing metrics contain CV MAE and test MAE but not independent *before vs after hyperparameter tuning* results. The new dashboard shows only genuine saved comparisons, labeled accordingly. Do not interpret CV-vs-test as before-vs-after tuning. Feature importance and best-hyperparameter files have not been invented.

The newly added dashboard notebook contains code and pre-generated comparison PNGs are in result/before_after_tuning/figures/. To see the notebook's own cell outputs, run the dashboard in Colab. Existing eight notebooks retain all their saved outputs.
