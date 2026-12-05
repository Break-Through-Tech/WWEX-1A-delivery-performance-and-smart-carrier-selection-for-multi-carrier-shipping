[README_Mermaid.md](https://github.com/user-attachments/files/35919352/README_Mermaid.md)
# Delivery Performance & Smart Carrier Selection for Multi-Carrier Shipping

Break Through Tech AI Studio | Fall 2026 | Host Company: **WWEX (Worldwide Express)**

An industry-sponsored machine learning project developed in # Delivery Performance & Smart Carrier Selection for Multi-Carrier Shipping

Break Through Tech AI Studio | Fall 2026 | Host Company: **WWEX (Worldwide Express)**

An industry-sponsored machine learning project developed in collaboration with Worldwide Express (WWEX) through the Break Through Tech AI Studio program. The project focuses on predicting shipment transit times, identifying delivery risks, and improving carrier selection through data-driven modeling.

## Team Members

| Name | GitHub Handle | Contribution |
|---|---|---|
| Tejas Lalwani | [@Tejaslalwani24](https://github.com/Tejaslalwani24) | Train/validation protocol and baseline (#4); feature engineering and model comparison (#7); carrier recommendation; calibration and fairness checks (assigned) |
| Hannah Mathew | [@hmathew](https://github.com/hmathew) | Address missing values and outliers; error analysis by mode, lane, and carrier (#6); README completion; calibration and fairness checks (assigned) |
| Evelyn Fang | [@fang-evelyn](https://github.com/fang-evelyn) | Address missing values and outliers; error analysis by mode, lane, and carrier (#6); quantile delivery-window prediction; calibration and fairness checks (assigned) |
| Sargun Bhatia | [@SargunB](https://github.com/SargunB) | Onboard to the shipping domain; feature engineering and model comparison (#7); calibration and fairness checks (assigned) |
| Andrew Skoblov | [@andrewskoblov](https://github.com/andrewskoblov) | Corrected chronological train/validation split to prevent date leakage ([PR #10](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/10)); implemented Track B on-time risk classifier, including data preprocessing, leakage prevention, model training, and evaluation ([PR #11](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/11)); achieved 0.891 ROC-AUC and 0.949 PR-AUC using Random Forest; contributed to README documentation (#16) |
| Chiagoziem Onwubuya | [@altairify](https://github.com/altairify) | Onboard to the shipping domain; on-time risk classification and late-delivery evaluation ([PR #12](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/12)); quantile delivery-window prediction; calibration and fairness checks (assigned) |

**Challenge Advisor:** Arjun Srinivasan, SVP AI & Data Science, WWEX ([@arjunsr82](https://github.com/arjunsr82))

**AI Studio Coach:** Ayush Amberkar

## Project Highlights

Cleaned deliberate data-quality issues in the provided dataset and established a chronological train/validation protocol to evaluate delivery predictions against the carrier's promised transit-time baseline (MAE of approximately 0.84 days).

Engineered features using information available at shipping time to improve transit-time prediction. Compared Ridge, Random Forest, Extra Trees, HistGradientBoosting, LightGBM, and XGBoost. XGBoost achieved a best MAE of 0.5366 days compared to the naive promised-days baseline of 0.841 days. Falcon Post was among the most difficult carriers to predict.

Developed an on-time delivery risk classifier (Track B) using 39,949 cleaned shipment records. Compared a Dummy baseline, Logistic Regression, and Random Forest using ROC-AUC and PR-AUC. Random Forest achieved the strongest initial classification performance, with a ROC-AUC of 0.891 and PR-AUC of 0.949.

Developed a counterfactual carrier recommendation system using XGBoost-based cost and transit-time predictions, historical lane eligibility, and carrier-specific shipment conditions. Implemented cost-speed scoring to recommend carriers, estimate potential cost and delivery-time savings, and export carrier recommendations and candidate scores.

Developed a quantile delivery-window prediction model that achieved approximately 83% coverage. The predicted delivery windows were approximately one day narrower than the promised-date ±1 day baseline and maintained performance during peak-season periods. Ironclad Freight showed lower coverage of approximately 77–78%.

## Setup and Installation

```bash
git clone https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping.git
cd WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Windows (Command Prompt):

```bat
venv\Scripts\activate.bat
```

macOS/Linux:

```bash
source venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
jupyter notebook
```

Open the following notebooks and run the cells in order:

- `WWEX_1A_September_milestones.ipynb`
- `WWEX_1A_October_November_milestones.ipynb`
- `track_b_on_time_classifier.ipynb`
- `WWEX_Stretch_Delivery_Window_FINAL (1).ipynb`

The dataset is included in the repository under `data/` (`train.csv` and `test.csv`), so no separate download is required.

ZIP columns must be read as strings to preserve leading zeros.

**Libraries used:** `pandas`, `numpy`, `scikit-learn`, `seaborn`, `matplotlib`, `xgboost`, and `lightgbm`.

**Development tools:** Python, Jupyter Notebook, Google Colab, and GitHub.

## Project Overview

WWEX is a third-party logistics provider coordinating parcel and LTL (less-than-truckload) freight across multiple carriers. In multi-carrier shipping, there is a persistent gap between a carrier's published delivery promise and its actual transit performance. Merchants quote the promise, while customers experience the actual delivery time.

Our objective is to predict shipment transit times and on-time delivery risks to improve merchant-facing delivery estimates and support carrier selection based on cost and speed.

The project consists of four main components:

- **Track A: Transit-Time Regression:** Predict actual shipment transit times more accurately than carrier estimates.
- **Track B: On-Time Risk Classification:** Predict whether shipments will arrive on time or be delayed.
- **Carrier Recommendation:** Evaluate alternative carriers based on predicted shipping costs and transit times.
- **Delivery-Window Prediction:** Provide realistic delivery windows rather than relying on a single estimated arrival date.

The primary regression objective is to outperform the naive strategy of using the carrier's promised transit time, which has an MAE of approximately 0.84 days.

## Data Exploration

**Dataset:** ShipStation Global Multi-Carrier Shipment Dataset, a reproducible synthetic dataset representing multi-carrier shipping scenarios, shipment characteristics, carrier performance, and delivery outcomes.

**Size:** 40,030 training rows and 10,120 test rows, 31 features, spanning 6 carriers, 6 service levels, and 306 origin-to-destination lanes. Shipments run from 2024-01-01 to 2025-12-30.

### Data Preprocessing

The dataset contains deliberate data-quality issues that were addressed during preprocessing:

- Inconsistent casing and whitespace in `carrier` and `service_level`, normalized against canonical spelling lists.
- Missing and unit-error values in `weight_lbs` and shipment dimension columns.
- Malformed ZIP codes, preserved as strings to maintain leading zeros.
- Duplicate shipment records.
- Missing numerical values addressed using median values by shipment type.

### Exploratory Data Analysis

Transit days are right-skewed and concentrated on a small number of integer values. Service level separates transit time more clearly than raw distance. Overnight and TwoDay services maintain relatively consistent transit times across lane lengths, while Ground and LTL services show greater variation.

Carriers differ in both average transit time and on-time delivery rates, supporting the need for cost-versus-speed carrier recommendations.

Shipping month and day of the week also influence average transit time, indicating potential seasonal and weekly patterns.

Approximately 73% of shipments arrive on time, while 27% arrive late, making appropriate classification evaluation metrics important.

```mermaid
pie showData
    title Approximate shipment class distribution (%)
    "On-time" : 73
    "Late" : 27
```

The class distribution motivates the use of ROC-AUC and precision-recall evaluation.

### Track B Dataset Split

```mermaid
xychart-beta
    title "Chronological training and validation split"
    x-axis ["Training", "Validation"]
    y-axis "Records" 0 --> 40000
    bar [31953, 7996]
```

Older shipments were used for training and newer shipments for validation.

## Model Development

### Training and Validation Protocol

Shipments were sorted chronologically, using older shipments for training and newer shipments for validation.

The initial split was corrected to prevent shipments from the same date from appearing in both training and validation datasets. Validation checks were added to ensure that shipment dates did not overlap between the two datasets.

Features that would only be available after delivery were excluded from model inputs to prevent data leakage.

### Track A: Transit-Time Regression

The carrier's promised transit time was used as the naive baseline. Machine learning models were then trained on historical shipment records to predict actual transit times.

Temporal, shipment, dimensional weight, and interaction features were engineered to improve transit-time prediction.

Six regression models were compared using MAE, RMSE, and within-one-day accuracy. Hyperparameter tuning and time-series cross-validation were also performed.

| Original/Engineered | Model | MAE (days) |
|---|---|---:|
| Original | Ridge | 0.5955 |
| Original | Random Forest | 0.5729 |
| Original | Extra Trees | 0.5759 |
| Original | HistGradientBoosting | 0.5442 |
| Engineered | Ridge | 0.5894 |
| Engineered | Random Forest | 0.5702 |
| Engineered | Extra Trees | 0.5752 |
| Engineered | HistGradientBoosting | 0.5458 |

```mermaid
xychart-beta
    title "Original vs engineered features (MAE)"
    x-axis ["Ridge", "Random Forest", "Extra Trees", "HistGB"]
    y-axis "Days" 0 --> 1
    bar [0.5955, 0.5729, 0.5759, 0.5442]
    bar [0.5894, 0.5702, 0.5752, 0.5458]
```

First bar: original features. Second bar: engineered features.

The initial comparison evaluates original and engineered feature sets against the promised-days baseline. Ridge provides a linear benchmark, while tree-based models can capture nonlinear relationships and interactions.

XGBoost achieved a validation MAE of 0.5366 days before additional randomized hyperparameter tuning. The tuned XGBoost model achieved 0.5374 days, so the earlier configuration remained the stronger result in this comparison.

```mermaid
xychart-beta
    title "XGBoost before and after tuning"
    x-axis ["Before", "After"]
    y-axis "MAE (days)" 0 --> 1
    bar [0.5366, 0.5374]
```

The tuning results show that additional search did not improve the previously reported validation MAE.

### Permutation Feature Importance

```mermaid
xychart-beta
    title "Top features by increase in MAE when shuffled"
    x-axis ["Promised days", "Carrier", "Distance", "Weather", "Ship weekday", "Congestion"]
    y-axis "MAE increase (days)" 0 --> 2
    bar [1.6612, 0.3187, 0.1167, 0.0968, 0.0845, 0.0546]
```

The October/November notebook reports permutation importance for the original-feature HistGradientBoosting candidate. Larger increases in MAE indicate greater reliance on a feature.

### Track B: On-Time Risk Classification

The Track B classifier predicts whether a shipment will arrive by its promised delivery date using the `delivered_on_time` target variable.

The classification pipeline included:

- Cleaning the original 40,030 shipment records, resulting in 39,949 usable records.
- Normalizing inconsistent carrier and service-level labels, addressing missing and incorrect values, and removing duplicates.
- Applying the chronological train/validation protocol established in Issue #4.
- Using 31,953 shipment records for training and 7,996 for validation.
- Excluding post-delivery features, including `transit_days`, to prevent data leakage.
- Adding validation checks for overlapping shipment dates and excluded features.
- Training and comparing a Dummy baseline, Logistic Regression, and Random Forest. The Dummy model provides a reference, Logistic Regression provides a linear classifier, and Random Forest captures nonlinear relationships.
- Evaluating classification performance using ROC-AUC and PR-AUC due to the imbalanced target distribution.

Additional late-delivery evaluation was developed to assess classification performance on the minority class.

**Implementation:** `track_b_on_time_classifier.ipynb`

**Related pull requests:**

- [PR #10: Fix date leakage in the train/validation split and update README](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/10)
- [PR #11: Implement Track B on-time risk classifier](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/11)
- [PR #12: Late delivery evaluation](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/12)

### Stretch Goal: Counterfactual Carrier Recommendation

The carrier recommendation system uses predicted shipping costs and transit times to evaluate alternative eligible carriers for a shipment.

XGBoost-based predictions, historical lane eligibility, and carrier-specific shipment conditions are used to score potential carrier options based on cost and speed.

The system generates carrier recommendations and estimates potential shipping cost and transit-time savings.

### Stretch Goal: Delivery-Window Prediction

Quantile regression was used to estimate delivery windows rather than relying on a single predicted arrival date.

This approach accounts for uncertainty in shipment transit times and helps merchants communicate more reliable delivery expectations to customers.

## Results & Key Findings

### Track A: Transit-Time Regression

| Metric | Naive Baseline | Initial Model |
|---|---:|---:|
| MAE (days) | 0.841 | **0.546** |
| RMSE | N/A | 0.775 |
| Within ±1 day | N/A | **86.6%** |

The initial model reduced average prediction error by approximately 35% compared to the promised-date baseline. Approximately 86.6% of predictions were within one day of the actual transit time.

Further model comparison produced a validation MAE of 0.5366 days using XGBoost, reducing mean absolute error by approximately 36.2% compared to the naive baseline.

```mermaid
xychart-beta
    title "Transit-time validation MAE"
    x-axis ["Promise baseline", "HistGB original", "LightGBM engineered", "XGBoost original"]
    y-axis "Days" 0 --> 1
    bar [0.8408, 0.5446, 0.5417, 0.5366]
```

The comparison shows validation MAE for selected configurations from the later model comparison and the promised-days baseline. The original-feature XGBoost run also recorded RMSE of 0.7580 days and 87.71% of predictions within one day.

### Track B: On-Time Risk Classification

Initial classification results from PR #11:

```mermaid
xychart-beta
    title "Initial classification performance"
    x-axis ["Logistic Regression", "Random Forest"]
    y-axis "ROC-AUC / PR-AUC" 0 --> 1
    bar [0.884, 0.891]
    bar [0.946, 0.949]
```

First bar: ROC-AUC. Second bar: PR-AUC (on-time positive class).

| Model | ROC-AUC | PR-AUC |
|---|---:|---:|
| Logistic Regression | 0.884 | 0.946 |
| Random Forest | **0.891** | **0.949** |

Random Forest achieved the strongest initial classification performance among the evaluated models.

The ROC-AUC results demonstrate the model's ability to distinguish between on-time and late shipments. The reported PR-AUC uses on-time delivery as the positive class.

Additional late-delivery evaluation supports a better understanding of how effectively the classifier identifies shipments at risk of delay.

### Delivery-Window Prediction

The quantile delivery-window model achieved approximately 83.4% coverage, exceeding the 80% coverage target while providing narrower delivery windows than the promised-date baseline.

```mermaid
xychart-beta
    title "Delivery-window coverage"
    x-axis ["Target", "Achieved"]
    y-axis "Coverage (%)" 0 --> 100
    bar [80, 83.4]
```

Performance remained generally consistent during peak-season periods, with opportunities to improve coverage for Ironclad Freight.

## Business Impact

- **Improved Customer Experience:** More accurate delivery predictions can help merchants communicate realistic delivery expectations.
- **Enhanced Operational Efficiency:** Identifying shipments at risk of delays can help businesses proactively address potential disruptions.
- **Data-Driven Carrier Selection:** Comparing predicted costs and transit times supports more informed shipping decisions.
- **Reduced Delivery Uncertainty:** Delivery-window predictions provide customers with a more realistic range of expected arrival dates.

## Future Improvements

- Enhance model calibration and evaluate performance across carriers, shipment modes, and shipping lanes.
- Refine late-delivery risk predictions to support proactive shipment management.
- Further optimize carrier recommendations based on shipping costs and transit times.
- Improve delivery-window predictions across varying shipping conditions.
- Extend model validation to operational shipment data.
- Explore integration opportunities within existing logistics and carrier selection workflows.

## Acknowledgements

Thank you to Arjun Srinivasan at Worldwide Express for advising this project, Ayush Amberkar for coaching, and the Break Through Tech AI Studio program for providing the opportunity to apply machine learning to an industry logistics challenge.
collaboration with Worldwide Express (WWEX) through the Break Through Tech AI Studio program. The project focuses on predicting shipment transit times, identifying delivery risks, and improving carrier selection through data-driven modeling.

## Team Members

| Name | GitHub Handle | Contribution |
|---|---|---|
| Tejas Lalwani | [@Tejaslalwani24](https://github.com/Tejaslalwani24) | Train/validation protocol and baseline (#4); feature engineering and model comparison (#7); carrier recommendation; calibration and fairness checks |
| Hannah Mathew | [@hmathew](https://github.com/hmathew) | Address missing values and outliers; error analysis by mode, lane, and carrier (#6); README completion; calibration and fairness checks |
| Evelyn Fang | [@fang-evelyn](https://github.com/fang-evelyn) | Address missing values and outliers; error analysis by mode, lane, and carrier (#6); quantile delivery-window prediction; calibration and fairness checks |
| Sargun Bhatia | [@SargunB](https://github.com/SargunB) | Onboard to the shipping domain; feature engineering and model comparison (#7); calibration and fairness checks |
| Andrew Skoblov | [@andrewskoblov](https://github.com/andrewskoblov) | Corrected chronological train/validation split to prevent date leakage ([PR #10](../../pull/10)); implemented Track B on-time risk classifier, including data preprocessing, leakage prevention, model training, and evaluation ([PR #11](../../pull/11)); achieved 0.891 ROC-AUC and 0.949 PR-AUC using Random Forest; contributed to README documentation (#16) |
| Chiagoziem Onwubuya | [@altairify](https://github.com/altairify) | Onboard to the shipping domain; on-time risk classification and late-delivery evaluation ([PR #12](../../pull/12)); quantile delivery-window prediction; calibration and fairness checks |

**Challenge Advisor:** Arjun Srinivasan, SVP AI & Data Science, WWEX ([@arjunsr82](https://github.com/arjunsr82))

**AI Studio Coach:** Ayush Amberkar

## Project Highlights

Cleaned deliberate data-quality issues in the provided dataset and established a chronological train/validation protocol to evaluate delivery predictions against the carrier's promised transit-time baseline (MAE of approximately 0.84 days).

Engineered features using information available at shipping time to improve transit-time prediction. Compared Ridge, Random Forest, Extra Trees, HistGradientBoosting, LightGBM, and XGBoost. XGBoost achieved a best MAE of 0.5366 days compared to the naive promised-days baseline of 0.841 days. Falcon Post was among the most difficult carriers to predict.

Developed an on-time delivery risk classifier (Track B) using 39,949 cleaned shipment records. Compared a Dummy baseline, Logistic Regression, and Random Forest using ROC-AUC and PR-AUC. Random Forest achieved the strongest initial classification performance, with a ROC-AUC of 0.891 and PR-AUC of 0.949.

Developed a counterfactual carrier recommendation system using XGBoost-based cost and transit-time predictions, historical lane eligibility, and carrier-specific shipment conditions. Implemented cost-speed scoring to recommend carriers, estimate potential cost and delivery-time savings, and export carrier recommendations and candidate scores.

Developed a quantile delivery-window prediction model that achieved approximately 83% coverage. The predicted delivery windows were approximately one day narrower than the promised-date ±1 day baseline and maintained performance during peak-season periods. Ironclad Freight showed lower coverage of approximately 77–78%.

## Setup and Installation

```bash
git clone https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping.git
cd WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping
pip install -r requirements.txt
```

Open the following notebooks and run the cells in order:

- `WWEX_1A_September_milestones.ipynb`
- `WWEX_1A_October_milestones.ipynb`
- `track_b_on_time_classifier.ipynb`
- `WWEX_Stretch_Delivery_Window_FINAL (1).ipynb`

The dataset is included in the repository under `data/` (`train.csv` and `test.csv`), so no separate download is required.

ZIP columns must be read as strings to preserve leading zeros.

**Libraries used:** `pandas`, `numpy`, `scikit-learn`, `seaborn`, `matplotlib`, `xgboost`, and `lightgbm`.

**Development tools:** Python, Jupyter Notebook, Google Colab, and GitHub.

## Project Overview

WWEX is a third-party logistics provider coordinating parcel and LTL (less-than-truckload) freight across multiple carriers. In multi-carrier shipping, there is a persistent gap between a carrier's published delivery promise and its actual transit performance. Merchants quote the promise, while customers experience the actual delivery time.

Our objective is to predict shipment transit times and on-time delivery risks to improve merchant-facing delivery estimates and support carrier selection based on cost and speed.

The project consists of four main components:

- **Track A: Transit-Time Regression:** Predict actual shipment transit times more accurately than carrier estimates.
- **Track B: On-Time Risk Classification:** Predict whether shipments will arrive on time or be delayed.
- **Carrier Recommendation:** Evaluate alternative carriers based on predicted shipping costs and transit times.
- **Delivery-Window Prediction:** Provide realistic delivery windows rather than relying on a single estimated arrival date.

The primary regression objective is to outperform the naive strategy of using the carrier's promised transit time, which has an MAE of approximately 0.84 days.

## Data Exploration

**Dataset:** ShipStation Global Multi-Carrier Shipment Dataset, a reproducible synthetic dataset representing multi-carrier shipping scenarios, shipment characteristics, carrier performance, and delivery outcomes.

**Size:** 40,030 training rows and 10,120 test rows, 31 features, spanning 6 carriers, 6 service levels, and 306 origin-to-destination lanes. Shipments run from 2024-01-01 to 2025-12-30.

### Data Preprocessing

The dataset contains deliberate data-quality issues that were addressed during preprocessing:

- Inconsistent casing and whitespace in `carrier` and `service_level`, normalized against canonical spelling lists.
- Missing and unit-error values in `weight_lbs` and shipment dimension columns.
- Malformed ZIP codes, preserved as strings to maintain leading zeros.
- Duplicate shipment records.
- Missing numerical values addressed using median values by shipment type.

### Exploratory Data Analysis

Transit days are right-skewed and concentrated on a small number of integer values. Service level separates transit time more clearly than raw distance. Overnight and TwoDay services maintain relatively consistent transit times across lane lengths, while Ground and LTL services show greater variation.

Carriers differ in both average transit time and on-time delivery rates, supporting the need for cost-versus-speed carrier recommendations.

Shipping month and day of the week also influence average transit time, indicating potential seasonal and weekly patterns.

Approximately 73% of shipments arrive on time, while 27% arrive late, making appropriate classification evaluation metrics important.

## Model Development

### Training and Validation Protocol

Shipments were sorted chronologically, using older shipments for training and newer shipments for validation.

The initial split was corrected to prevent shipments from the same date from appearing in both training and validation datasets. Validation checks were added to ensure that shipment dates did not overlap between the two datasets.

Features that would only be available after delivery were excluded from model inputs to prevent data leakage.

### Track A: Transit-Time Regression

The carrier's promised transit time was used as the naive baseline. Machine learning models were then trained on historical shipment records to predict actual transit times.

Temporal, shipment, dimensional weight, and interaction features were engineered to improve transit-time prediction.

Six regression models were compared using MAE, RMSE, and within-one-day accuracy. Hyperparameter tuning and time-series cross-validation were also performed.

| Original/Engineered | Model | MAE (days) |
|---|---|---:|
| Original | Ridge | 0.5955 |
| Original | Random Forest | 0.5729 |
| Original | Extra Trees | 0.5759 |
| Original | HistGradientBoosting | 0.5442 |
| Engineered | Ridge | 0.5894 |
| Engineered | Random Forest | 0.5702 |
| Engineered | Extra Trees | 0.5752 |
| Engineered | HistGradientBoosting | 0.5458 |

Further model comparison and hyperparameter tuning achieved a best MAE of 0.5366 days using XGBoost.

### Track B: On-Time Risk Classification

The Track B classifier predicts whether a shipment will arrive by its promised delivery date using the `delivered_on_time` target variable.

The classification pipeline included:

- Cleaning the original 40,030 shipment records, resulting in 39,949 usable records.
- Normalizing inconsistent carrier and service-level labels, addressing missing and incorrect values, and removing duplicates.
- Applying the chronological train/validation protocol established in Issue #4.
- Using 31,953 shipment records for training and 7,996 for validation.
- Excluding post-delivery features, including `transit_days`, to prevent data leakage.
- Adding validation checks for overlapping shipment dates and excluded features.
- Training and comparing a Dummy baseline, Logistic Regression, and Random Forest.
- Evaluating classification performance using ROC-AUC and PR-AUC due to the imbalanced target distribution.

Additional late-delivery evaluation was developed to assess classification performance on the minority class.

**Implementation:** `track_b_on_time_classifier.ipynb`

**Related pull requests:**

- [PR #10: Fix date leakage in the train/validation split and update README](../../pull/10)
- [PR #11: Implement Track B on-time risk classifier](../../pull/11)
- [PR #12: Late delivery evaluation](../../pull/12)

### Stretch Goal: Counterfactual Carrier Recommendation

The carrier recommendation system uses predicted shipping costs and transit times to evaluate alternative eligible carriers for a shipment.

XGBoost-based predictions, historical lane eligibility, and carrier-specific shipment conditions are used to score potential carrier options based on cost and speed.

The system generates carrier recommendations and estimates potential shipping cost and transit-time savings.

### Stretch Goal: Delivery-Window Prediction

Quantile regression was used to estimate delivery windows rather than relying on a single predicted arrival date.

This approach accounts for uncertainty in shipment transit times and helps merchants communicate more reliable delivery expectations to customers.

## Results & Key Findings

### Track A: Transit-Time Regression

| Metric | Naive Baseline | Initial Model |
|---|---:|---:|
| MAE (days) | 0.841 | **0.546** |
| RMSE | N/A | 0.775 |
| Within ±1 day | N/A | **86.6%** |

The initial model reduced average prediction error by approximately 35% compared to the promised-date baseline. Approximately 86.6% of predictions were within one day of the actual transit time.

Further model comparison and hyperparameter tuning produced a best MAE of 0.5366 days using XGBoost, reducing mean absolute error by approximately 36.2% compared to the naive baseline.

### Track B: On-Time Risk Classification

Initial classification results from PR #11:

| Model | ROC-AUC | PR-AUC |
|---|---:|---:|
| Logistic Regression | 0.884 | 0.946 |
| Random Forest | **0.891** | **0.949** |

Random Forest achieved the strongest initial classification performance among the evaluated models.

The ROC-AUC results demonstrate the model's ability to distinguish between on-time and late shipments. The reported PR-AUC uses on-time delivery as the positive class.

Additional late-delivery evaluation supports a better understanding of how effectively the classifier identifies shipments at risk of delay.

### Delivery-Window Prediction

The quantile delivery-window model achieved approximately 83.4% coverage, exceeding the 80% coverage target while providing narrower delivery windows than the promised-date baseline.

Performance remained generally consistent during peak-season periods, with opportunities to improve coverage for Ironclad Freight.

## Business Impact

- **Improved Customer Experience:** More accurate delivery predictions can help merchants communicate realistic delivery expectations.
- **Enhanced Operational Efficiency:** Identifying shipments at risk of delays can help businesses proactively address potential disruptions.
- **Data-Driven Carrier Selection:** Comparing predicted costs and transit times supports more informed shipping decisions.
- **Reduced Delivery Uncertainty:** Delivery-window predictions provide customers with a more realistic range of expected arrival dates.

## Future Improvements

- Enhance model calibration and evaluate performance across carriers, shipment modes, and shipping lanes.
- Refine late-delivery risk predictions to support proactive shipment management.
- Further optimize carrier recommendations based on shipping costs and transit times.
- Improve delivery-window predictions across varying shipping conditions.
- Extend model validation to operational shipment data.
- Explore integration opportunities within existing logistics and carrier selection workflows.

## Acknowledgements

Thank you to Arjun Srinivasan at Worldwide Express for advising this project, Ayush Amberkar for coaching, and the Break Through Tech AI Studio program for providing the opportunity to apply machine learning to an industry logistics challenge.
