# Delivery Performance & Smart Carrier Selection for Multi-Carrier Shipping

Break Through Tech AI Studio - Fall 2026 · Host company: **WWEX (Worldwide Express)**

Predicting realized shipment transit time, and the gap between what carriers
promise and what they actually deliver, while improving carrier selection.

## 👥 Team Members

| Name | GitHub Handle | Contribution |
|---|---|---|
| Tejas Lalwani | [@Tejaslalwani24](https://github.com/Tejaslalwani24) | Train/validation protocol and baseline (#4); feature engineering and model comparison (#7); carrier recommendation; run calibration and fairness checks |
| Hannah Mathew | [@hmathew](https://github.com/hmathew) | Address missing values and outliers; error analysis by mode, lane, and carrier (#6); README completion; run calibration and fairness checks |
| Evelyn Fang | [@fang-evelyn](https://github.com/fang-evelyn) | Address missing values and outliers; error analysis by mode, lane, and carrier (#6); quantile "delivery-window" prediction; run calibration and fairness checks |
| Sargun Bhatia | [@SargunB](https://github.com/SargunB) | Onboard to the shipping domain; feature engineering and model comparison (#7); run calibration and fairness checks |
| Andrew Skoblov | [@andrewskoblov](https://github.com/andrewskoblov) | Corrected the chronological train/validation split to prevent date leakage (#4); developed and evaluated the on-time risk classifier using Logistic Regression and Random Forest; achieved 0.891 ROC-AUC and 0.949 PR-AUC; contributed to README documentation (#16); run calibration and fairness checks |
| Chiagoziem Onwubuya | [@altairify](https://github.com/altairify) | Onboard to the shipping domain; build the on-time risk classifier; quantile "delivery-window" prediction; run calibration and fairness checks |

**Challenge Advisor:** Arjun Srinivasan, SVP AI & Data Science, WWEX ([@arjunsr82](https://github.com/arjunsr82))
**AI Studio Coach:** Ayush Amberkar

## 🎯 Project Highlights

Cleaned deliberate data-quality issues in the provided dataset. Created a clean train/validation protocol to establish a better system of predicting the carrier's promised date bar (MAE ≈ 0.84 days).

Engineered features using information available at shipping time to help with transit prediction. MAE of 0.537 days compared to the naive promised-days baseline of 0.84. Compared Ridge, Random Forest, Extra Trees, HistGradientBoosting, LightGMB, and XGBoost to find the best features to use, but they all performed similarly, so the original features were still used. Falcon Post was hardest to predict. 

For the carrier recommendation via counterfactual cost/speed scoring, we developed a counterfactual carrier recommendation system using XGBoost-based cost and transit-time predictions, historical lane eligibility, and carrier-specific shipment conditions. Implemented cost-speed scoring to recommend optimal carriers, estimate potential cost and delivery-time savings, and export carrier recommendations and candidate scores.

The quantile "delivery-window" prediction stretch goal turns our transit prediction into a delivery window that's right about 83% of the time. It’s about a day tighter than the promised date +/-1 day, and it holds up on peak season data. The only weak spot is ironclad freight (about 77 to 78%). 

## 👩🏽‍💻 Setup and Installation

```bash
git clone https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping.git
cd WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping
pip install -r requirements.txt
```

Then open `WWEX_1A_September_milestones.ipynb`, `WWEX_1A_October_milestones.ipynb`, `WWEX_Stretch_Delivery_Window_FINAL (1).ipynb`, and `track_b_on_time_classifier.ipynb` and run the cells in order. The data ships with the
repository in `data/` (`train.csv`, `test.csv`), so no separate download is
needed. ZIP columns must be read as strings or leading zeros are lost; the
loading cell does this already.

Dependencies: `pandas`, `numpy`, `scikit-learn`, `seaborn`, `matplotlib`.

## 🏗️ Project Overview

WWEX is a third-party logistics provider coordinating parcel and LTL
(less-than-truckload) freight across multiple carriers. In multi-carrier
shipping there is a persistent gap between a carrier's published delivery
promise and its realized transit performance. Merchants quote the promise;
customers experience the reality.

Our objective is to predict each shipment's actual transit time, and its
on-time risk, well enough to sharpen merchant-facing delivery estimates and
to support routing shipments to the carrier offering the best real cost-versus-
speed trade-off.

The success bar is set by the carriers themselves: beat the naive strategy of
simply repeating the promised date, which carries an MAE of roughly 0.84 days,
by a meaningful margin that holds up across shipment modes and lanes.

## 📊 Data Exploration

**Dataset:** ShipStation Global Multi-Carrier Shipment Dataset, a synthetic and reproducible dataset representing shipments across multiple carriers, service levels, and shipping lanes. No real customer or carrier data is included.

| Dataset Characteristic | Value |
|---|---:|
| Original training records | 40,030 |
| Test records | 10,120 |
| Cleaned Track B records | 39,949 |
| Features | 31 |
| Carriers | 6 |
| Service levels | 6 |
| Shipping lanes | 306 |
| Date range | January 2024 – December 2025 |

### Data Preprocessing

The dataset contained deliberate data-quality issues that needed to be addressed before model training:

- Normalized inconsistent capitalization and whitespace in `carrier` and `service_level`.
- Addressed missing and incorrect values in shipment weight and dimension columns.
- Preserved ZIP codes as strings to retain leading zeros.
- Removed duplicate shipment records.
- Excluded post-delivery information from predictive features to prevent data leakage.

Shipments were sorted chronologically, with older shipments used for training and newer shipments used for validation. Additional checks ensured that shipment dates did not overlap between the two sets.

For the Track B classifier, 39,949 cleaned records were divided into 31,953 training records and 7,996 validation records.

### Exploratory Data Analysis

- **Transit time:** Transit days are right-skewed and concentrated around integer values.
- **Service level:** Overnight and TwoDay shipments demonstrate more consistent transit times across shipping distances, while Ground and LTL shipments show greater variation.
- **Carrier performance:** Carriers differ in average transit times and on-time delivery rates, supporting the need for cost-speed comparisons.
- **Seasonality:** Shipping month and day of the week influence average transit times.
- **Delivery outcomes:** Approximately 73% of shipments arrive on time and 27% arrive late.

The imbalance between on-time and late shipments informed the decision to evaluate classification models using ROC-AUC and PR-AUC rather than relying solely on accuracy.

## 🧠 Model Development

Fixed the deliberate data-quality issues, such as duplicate rows, missing and unit-error weights, etc. Filled missing values with median value for that shipment type. Sorted shipments by the date, using older shipments for training and newer shipments for validation. Used promised days as the prediction and then measured the average error. Created the model using features that weren't dropped ("transit_days", "delivered_on_time", etc). Trained the model using older shipments and then predicted transit days for newer shipments. Compared the predictions to the actual transit days.

Engineered temporal, shipment, dimensional weight, and interaction features to improve transit-time prediction. Compared six regression models using MAE, RMSE, and within-one-day accuracy, and performed hyperparameter tuning and time-series cross-validation, achieving a best MAE of 0.5366 days with XGBoost.

| Original/Engineered | Model | MAE (days) |
|---|---|---|
Original   | Ridge                  | MAE 0.5955
Original   | Random Forest          | MAE 0.5729
Original   | Extra Trees            | MAE 0.5759
Original   | HistGradientBoosting   | MAE 0.5442
Engineered | Ridge                  | MAE 0.5894
Engineered | Random Forest          | MAE 0.5702
Engineered | Extra Trees            | MAE 0.5752
Engineered | HistGradientBoosting   | MAE 0.5458

## 📈 Results & Key Findings

| Metric | Naive baseline | Model |
|---|---|---|
| MAE (days) | 0.841 | **0.546** |
| RMSE | - | 0.775 |
| Within ±1 day | - | **86.6%** |

The model reduces average error by about 35% against the promised-date
baseline, clearing the project's September bar. Nearly seven shipments in
eight land within a day of the prediction.

The naive baseline's 0.841 MAE is itself the headline business finding: the
carriers' own published promises are off by roughly a day on average, which is
the gap this project exists to close.

## 🚀 Next Steps

- **On-time risk classifier (Track B).** Predict `delivered_on_time` directly,
  evaluated with ROC-AUC and PR-AUC rather than accuracy, since the classes are
  roughly 73/27.
- **Feature engineering and model comparison (Track A).** Lane-level and
  carrier-level aggregates, and a comparison against alternative regressors.
- **Error analysis** by shipment mode, lane, and carrier, to find where the
  model is weakest rather than reporting a single pooled number.
- **Stretch:** counterfactual carrier recommendation scoring every eligible
  carrier on cost versus speed; quantile regression for calibrated P50–P90
  delivery windows instead of a point estimate.

**Known limitations.** The model is validated on one forward-in-time split, so
the estimate carries no variance bound. Performance is reported pooled, so a
lane or carrier where it fails badly would currently be invisible. The data is
synthetic, which means real-world distribution shift is untested.

## 🙏 Acknowledgements

Thanks to Arjun Srinivasan at WWEX for advising this project, and to Ayush
Amberkar for coaching, along with the Break Through Tech AI Studio program.
