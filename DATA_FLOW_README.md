# Seoul Bike data flow — Member 1 Drive, Members 2–6 Result

1. Upload the ZIP contents to Google Drive folder `MyDrive/aiml project/`.
2. Member 1 notebook `01_Member1_Linear_Regression.ipynb` reads `/content/drive/MyDrive/aiml project/SeoulBikeData (2).csv` and exports `result/shared_data/SeoulBikeData_from_Member1.csv`, `X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv`.
3. Members 2–6 **do not read the original Drive CSV**. They read Member 1's exported source CSV and shared chronological split under `result/shared_data/`.
4. Preprocessing imputation/scaling/encoding remains in each sklearn pipeline and is fitted only on training folds.
5. Run final comparison last.

The ZIP contains an initial set of shared CSVs prepared from the supplied dataset, so members can inspect the structure. Run Member 1 in Colab to regenerate them from your Drive source.

**Outputs note:** Existing saved notebook graphs and model artifacts are retained from the prior verified ZIP. The modified data-loading cells were not fully rerun in Colab in this update. Verify by running all notebooks in order before submitting.
