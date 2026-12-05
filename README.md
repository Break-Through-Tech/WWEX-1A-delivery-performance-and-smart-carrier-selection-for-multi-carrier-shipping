# Delivery Performance & Smart Carrier Selection for Multi-Carrier Shipping

Break Through Tech AI Studio - Fall 2026 · Host company: **WWEX (Worldwide Express)**

Predicting realized shipment transit time, and the gap between what carriers
promise and what they actually deliver, while improving carrier selection.

## Team Members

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

## Project Highlights

Cleaned deliberate data-quality issues in the provided dataset. Created a clean train/validation protocol to establish a better system of predicting the carrier's promised date bar (MAE ≈ 0.84 days).

Engineered features using information available at shipping time to help with transit prediction. MAE of 0.537 days compared to the naive promised-days baseline of 0.84. Compared Ridge, Random Forest, Extra Trees, HistGradientBoosting, LightGMB, and XGBoost to find the best features to use, but they all performed similarly, so the original features were still used. Falcon Post was hardest to predict. 

For the carrier recommendation via counterfactual cost/speed scoring, we developed a counterfactual carrier recommendation system using XGBoost-based cost and transit-time predictions, historical lane eligibility, and carrier-specific shipment conditions. Implemented cost-speed scoring to recommend optimal carriers, estimate potential cost and delivery-time savings, and export carrier recommendations and candidate scores.

The quantile "delivery-window" prediction stretch goal turns our transit prediction into a delivery window that's right about 83% of the time. It’s about a day tighter than the promised date +/-1 day, and it holds up on peak season data. The only weak spot is ironclad freight (about 77 to 78%). 

## Setup and Installation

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

## Project Overview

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

## Data Exploration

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

![Distribution of Transit Days](transit_days_distribution.png)

*Figure 1: Shipment transit times are right-skewed, with most shipments concentrated around shorter transit durations.*

![Transit Days by Service Level](transit_by_service.png)

*Figure 2: Transit-time distributions vary across service levels, with expedited services generally demonstrating more consistent delivery times.*

The imbalance between on-time and late shipments informed the decision to evaluate classification models using ROC-AUC and PR-AUC rather than relying solely on accuracy.

## Model Development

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

## Results & Key Findings

### Track A: Transit-Time Regression

The carrier's promised transit time was used as the naive baseline. Regression models were evaluated using mean absolute error (MAE), root mean squared error (RMSE), and the percentage of predictions within one day of the actual transit time.

| Metric | Naive Baseline | Initial Model | XGBoost |
|---|---:|---:|---:|
| MAE (days) | 0.8408 | 0.546 | **0.5366** |
| RMSE (days) | N/A | 0.775 | **0.7580** |
| Within ±1 day | N/A | 86.6% | **87.71%** |
| MAE reduction | N/A | Approximately 35% | **36.2%** |

XGBoost achieved the lowest reported validation MAE of 0.5366 days, representing a 36.2% reduction in prediction error compared to the promised-days baseline.

Approximately 87.71% of its predictions were within one day of the actual shipment transit time.

![Regression Model Comparison](regression_model_comparison.png)

*Figure 3: Comparison of regression models based on validation MAE, with lower values indicating better predictive performance.*

### Feature Importance

Permutation feature importance was evaluated using the original-feature HistGradientBoosting model.

| Feature | Increase in MAE (days) |
|---|---:|
| Promised transit days | 1.6612 |
| Carrier | 0.3187 |
| Shipping distance | 0.1167 |
| Weather | 0.0968 |
| Shipping weekday | 0.0845 |
| Carrier congestion | 0.0546 |

Promised transit time was the strongest predictor, followed by carrier and shipping distance. Although the carrier's promised transit time was not sufficiently accurate on its own, it remained valuable when combined with other shipment characteristics.

![Permutation Feature Importance](feature_importance.png)

*Figure 4: Permutation feature importance for the original-feature HistGradientBoosting model. Promised transit days, carrier, and distance were the three most influential predictors.*

### Track B: On-Time Risk Classification

The classification models were developed to predict whether a shipment would arrive by its promised delivery date.

| Model | ROC-AUC | PR-AUC |
|---|---:|---:|
| Logistic Regression | 0.884 | 0.946 |
| Random Forest | **0.891** | **0.949** |

Random Forest achieved the strongest initial classification performance. The ROC-AUC score of 0.891 indicates that the model can distinguish between on-time and late shipments across classification thresholds.

The reported PR-AUC uses on-time delivery as the positive class. Additional evaluation of late shipments is important for understanding the model's ability to identify delivery risks.

### Carrier Recommendation

The counterfactual carrier recommendation system uses predicted shipping costs, transit times, historical lane eligibility, and shipment conditions to compare eligible carriers.

The system provides a foundation for selecting carriers based on cost and delivery speed rather than relying exclusively on published delivery promises.

### Delivery-Window Prediction

| Metric | Coverage |
|---|---:|
| Target coverage | 80% |
| Overall coverage | **83.4%** |
| Ironclad Freight | Approximately 77–78% |

The delivery-window model exceeded its overall coverage target while producing narrower delivery windows than the promised-date ±1 day baseline.

Coverage for Ironclad Freight remained below the target, highlighting an opportunity for carrier-specific improvements.

### Reflection

One of the most important lessons from this project was the importance of data quality and proper model validation. Correcting inconsistent values and preventing data leakage were necessary to ensure that the models were evaluated under realistic shipping conditions.

We also learned that increasing model complexity and engineering additional features does not always guarantee better performance. Several models performed similarly, and the original feature set remained competitive with the engineered features.

The classification results demonstrated the importance of selecting appropriate evaluation metrics when working with imbalanced data. Overall performance alone does not fully explain how effectively a model identifies late shipments or performs across individual carriers.

From a business perspective, more accurate transit-time predictions, delivery-risk estimates, and carrier recommendations could help logistics providers improve delivery estimates and make more informed shipping decisions.

The project also demonstrated the importance of collaboration, documentation, and connecting technical model performance to real business objectives.

## Next Steps

- **Model calibration:** Evaluate and improve the reliability of predicted delivery probabilities and delivery windows.
- **Late-delivery classification:** Further evaluate precision, recall, and classification thresholds for shipments at risk of arriving late.
- **Carrier-specific improvements:** Investigate weaker performance for carriers such as Falcon Post and Ironclad Freight.
- **Error analysis:** Continue evaluating performance across shipment modes, shipping lanes, carriers, and seasonal conditions.
- **Carrier recommendation:** Refine cost-speed scoring to account for different business priorities and operational constraints.
- **Additional validation:** Evaluate model performance across multiple chronological validation periods.
- **Real-world testing:** Validate the models using operational shipment data before considering production deployment.

**Known limitations:** The dataset is synthetic, so performance on real-world shipments has not been established. Aggregate evaluation metrics may also conceal weaker performance across individual carriers, shipping lanes, or shipment modes. Additional validation and calibration would be necessary before operational implementation.

## Acknowledgements

Thanks to Arjun Srinivasan at WWEX for advising this project, and to Ayush Amberkar for coaching, along with the Break Through Tech AI Studio program.
