# Seoul Bike Sharing Demand Prediction 🚲📊
**SLIIT Faculty of Computing | Year 2 Semester 1 (2026)**  
**Module:** IT2011 – Artificial Intelligence and Machine Learning  
**Group ID:** 26-MTR-IT2011-29  

---

## 📌 Executive Summary & Project Overview
Public bike-sharing systems are an integral component of smart urban transit systems. Accurate hourly demand forecasting ensures optimal bicycle availability across docking stations, reducing commuter wait times and minimising expensive logistics/rebalancing costs.

This repository hosts the end-to-end Machine Learning pipeline developed to predict hourly rental demand using the **Seoul Bike Sharing Demand Dataset** from the UCI Machine Learning Repository. We systematically implement, tune, and evaluate **6 distinct regression algorithms** using a strictly leakage-safe chronological validation setup.

📄 **Full Project Report:** The comprehensive academic report is included directly in this repository: [Seoul_Bike_Demand_Prediction_Report.pdf](Seoul_Bike_Demand_Prediction_Report.pdf).

---

## 👥 Project Team & Model Allocations

| Student ID | Student Name | Assigned Regression Model |
| :--- | :--- | :--- |
| **IT25103925** | Dulshara W. K. D. | Linear Regression (Parametric Baseline) |
| **IT25103905** | Thrimavithana D. T. | Random Forest Regressor (Ensemble) |
| **IT25103892** | Usman M. N. M. | Decision Tree Regressor (CART) |
| **IT25104006** | Sandun A. W. A. | K-Nearest Neighbors Regressor (Instance-based) |
| **IT25103901** | Elpitiya E. B. K. S. | Support Vector Regression (SVR - RBF Kernel) |
| **IT25103937** | Jayasundara W. G. C. | Multi-Layer Perceptron (MLP Neural Network) |

---

## 📂 Dataset Architecture & Key Attributes
* **Source:** UCI Machine Learning Repository (ID: 560), originally compiled by V. E. Sathishkumar et al.
* **Granularity & Scope:** 8,760 hourly records spanning one full calendar year (December 1, 2017 – November 30, 2018; 365 days × 24 hours).
* **Missing Values / Duplicates:** 0 missing values, 0 duplicate records.
* **Target Feature:** `Rented Bike Count` (bikes rented per hour; mean: 704.6, std: 645.0, range: 0 – 3,556).

### Feature Groups
1. **Time & Calendar:** `Date` (dd/mm/yyyy), `Hour` (0–23), `Month`, `DayOfWeek`, `IsWeekend`.
2. **Weather Predictors:** `Temperature (°C)`, `Humidity (%)`, `Wind speed (m/s)`, `Visibility (10m)`, `Dew point temperature (°C)`, `Solar Radiation (MJ/m²)`, `Rainfall (mm)`, `Snowfall (cm)`.
3. **Operational Categoricals:** `Seasons` (Winter, Spring, Summer, Autumn), `Holiday` (Holiday / No Holiday), `Functioning Day` (Yes / No).

---

## ⚙️ Leakage-Safe Engineering & Preprocessing Pipeline
To prevent data snooping and optimistic temporal bias:
1. **Chronological 80/20 Train/Test Split:**
   - **Training Set (80%):** First 7,008 hours (2017-12-01 to 2018-09-18).
   - **Test Set (20%):** Held-out last 1,752 hours (2018-09-19 to 2018-11-30; entirely Autumn).
   - **No Shuffling:** Guarantees models train strictly on the past and forecast future demand.
2. **Standardised Pipelines:**
   - **Numeric Pipeline:** Median Imputation + `StandardScaler()`.
   - **Categorical Pipeline:** Most frequent Imputation + `OneHotEncoder(handle_unknown='ignore')`.
   - Pipeline fitting performed strictly on training splits.
3. **Cross-Validation Protocol:**
   - 3-fold expanding-window `TimeSeriesSplit` on the training set scored via Negative MAE (`scoring='neg_mean_absolute_error'`).

---

## 🏆 Comparative Model Performance & Results

The six independently tuned models evaluated on the identical holdout test set ($N = 1,752$ hours):

| Model | Member | Best Hyperparameters | CV MAE (Folds) | Test MAE | Test RMSE | Test $R^2$ |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **Random Forest** | Thrimavithana D. T. | `n_estimators=60, max_depth=None` | **304.37** | **216.80** | **314.66** | **0.737** |
| **Decision Tree** | Usman M. N. M. | `max_depth=20, min_samples_leaf=1` | 340.07 | 251.24 | 375.99 | 0.624 |
| **Neural Network (MLP)** | Jayasundara W. G. C. | `hidden_layer_sizes=(64,), alpha=0.0001` | 446.02 | 274.12 | 370.11 | 0.636 |
| **Linear Regression** | Dulshara W. K. D. | Baseline (Default OLS) | 456.75 | 314.29 | 412.12 | 0.549 |
| **Support Vector Regression** | Elpitiya E. B. K. S. | `C=10, epsilon=1.0` (RBF kernel) | 449.09 | 355.42 | 492.13 | 0.356 |
| **K-Nearest Neighbors** | Sandun A. W. A. | `n_neighbors=9, weights='distance'` | 402.95 | 385.17 | 511.40 | 0.305 |

### 📈 Key Visualizations

#### Test Mean Absolute Error (MAE) Comparison
![Test MAE Comparison](docs/figures/test_mae_comparison.png)

#### Test $R^2$ Comparison
![Test R2 Comparison](docs/figures/test_r2_comparison.png)

#### Cross-Validated vs Holdout Test MAE
![CV vs Test MAE](docs/figures/cv_vs_test_mae.png)

---

## 💡 Key Findings & Operational Takeaways
1. **Winning Model:** **Random Forest Regressor** achieved superior performance across all dimensions (Test MAE: 216.80, RMSE: 314.66, $R^2$: 0.737, Median Absolute Error: 147 bikes/hr), outperforming baseline linear regression by 31%.
2. **Key Feature Drivers:** `Temperature` (~38% importance) and `Hour of Day` (~28% importance) together account for over 66% of predictive power across tree models.
3. **Zero-Rental Business Rule Impact:**
   - The test set contained 223 non-functioning hours ($12.7\%$ of test period) where demand was strictly zero.
   - Applying a post-processing business domain rule (`if Functioning Day == 'No' -> count = 0`) reduced Random Forest test MAE from **216.80 down to 201.50** ($R^2$ improved to **0.748**), with dramatic improvements for distance/kernel models like KNN and SVR.
4. **Generalization Insights:**
   - Parametric Linear Regression exhibited virtually no train-test gap ($R^2_{train}=0.552$ vs $R^2_{test}=0.549$), but under-fits non-linear hourly rush hour peaks.
   - Instance/Tree models achieved near-perfect training fit ($R^2 \approx 1.0$) with moderate generalization gaps on unseen temporal shifts.

---

## 📁 Repository Structure
```text
seoul-bike-demand-prediction/
│
├── data/
│   └── SeoulBikeData.csv               # Primary UCI dataset (latin1 encoded)
│
├── docs/
│   └── figures/                        # Generated evaluation charts and plots
│       ├── cv_vs_test_mae.png
│       ├── test_mae_comparison.png
│       └── test_r2_comparison.png
│
├── notebooks/                          # Jupyter Notebooks for each pipeline component
│   ├── 00_Dataset_EDA.ipynb            # Exploratory Data Analysis
│   ├── 01_Member1_Linear_Regression.ipynb
│   ├── 02_Member2_Random_Forest.ipynb
│   ├── 03_Member3_Decision_Tree.ipynb
│   ├── 04_Member4_KNN.ipynb
│   ├── 05_Member5_SVR.ipynb
│   ├── 06_Member6_MLP.ipynb
│   ├── 07_All_Model_Comparison.ipynb
│   └── 08_Model_Comparison_Tuning_Dashboard.ipynb
│
├── result/                             # Serialized models, metadata, and split datasets
│   ├── decision_tree/
│   ├── knn/
│   ├── linear_regression/
│   ├── mlp/
│   ├── random_forest/
│   ├── svr/
│   ├── before_after_tuning/
│   └── shared_data/                    # Shared train/test splits (X_train, y_train, etc.)
│
├── SeoulBike_Results/                  # Consolidated benchmark CSVs and model artifacts
├── Seoul_Bike_Demand_Prediction_Report.pdf # Official project report
└── README.md                           # Documentation & project guide
```

---

## 🚀 How to Run & Reproduce
1. **Clone the repository:**
   ```bash
   git clone https://github.com/sandunawa/seoul-bike-demand-prediction-2nd-Year-1st-Sem-AI-ML-Project-.git
   cd seoul-bike-demand-prediction-2nd-Year-1st-Sem-AI-ML-Project-
   ```

2. **Install required packages:**
   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn jupyter joblib
   ```

3. **Explore Notebooks:**
   Run Jupyter Lab / Notebook to interact with any individual model notebook or the central dashboard:
   ```bash
   jupyter notebook notebooks/08_Model_Comparison_Tuning_Dashboard.ipynb
   ```

---

## 📜 References
1. V. E. Sathishkumar and Y. Cho, *"Seoul Bike Sharing Demand"*, UCI Machine Learning Repository, 2020.
2. V. E. Sathishkumar, J. Park and Y. Cho, *"Using data mining techniques for bike sharing demand prediction in metropolitan city"*, Computer Communications, vol. 153, pp. 353–366, 2020.
3. V. E. Sathishkumar and Y. Cho, *"A rule-based model for Seoul Bike sharing demand prediction using weather data"*, European Journal of Remote Sensing, vol. 53, no. sup1, pp. 166–183, 2020.
4. F. Pedregosa et al., *"Scikit-learn: Machine Learning in Python"*, Journal of Machine Learning Research, vol. 12, pp. 2825–2830, 2011.
