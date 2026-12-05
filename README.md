# Delivery Performance & Smart Carrier Selection for Multi-Carrier Shipping

**Break Through Tech AI Studio | Fall 2026 | Host Company: WWEX (Worldwide Express)**

An industry-sponsored machine learning project developed in collaboration with Worldwide Express (WWEX) through the Break Through Tech AI Studio program. Our project focuses on improving shipment transit-time predictions, identifying delivery risks, and optimizing carrier selection through data-driven modeling.

## Team Members

| Name | GitHub Handle | Contributions |
|---|---|---|
| Tejas Lalwani | [@Tejaslalwani24](https://github.com/Tejaslalwani24) | Train/validation protocol and baseline (#4), feature engineering and model comparison (#7), carrier recommendation |
| Hannah Mathew | [@hmathew](https://github.com/hmathew) | Data cleaning, missing values and outliers, error analysis by mode, lane, and carrier (#6), README documentation (#16) |
| Evelyn Fang | [@fang-evelyn](https://github.com/fang-evelyn) | Data cleaning, error analysis (#6), quantile delivery-window prediction |
| Sargun Bhatia | [@SargunB](https://github.com/SargunB) | Shipping domain exploration, feature engineering, model comparison (#7), model evaluation |
| Andrew Skoblov | [@andrewskoblov](https://github.com/andrewskoblov) | Corrected chronological train/validation split to prevent date leakage ([PR #10](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/10)); implemented Track B on-time risk classifier, including data preprocessing, leakage prevention, model training, and evaluation ([PR #11](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/11)); achieved 0.891 ROC-AUC and 0.949 PR-AUC using Random Forest; contributed to README documentation (#16) |
| Chiagoziem Onwubuya | [@altairify](https://github.com/altairify) | Shipping domain exploration, late-delivery classification evaluation ([PR #12](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/12)), quantile delivery-window prediction |

**Challenge Advisor:** Arjun Srinivasan, SVP AI & Data Science, WWEX

**AI Studio Coach:** Ayush Amberkar

## Project Highlights

| Project Component | Key Achievement |
|---|---|
| Transit-Time Regression | 36.2% reduction in prediction error compared to the promised-days baseline |
| On-Time Risk Classification | 0.891 ROC-AUC and 0.949 PR-AUC using Random Forest in the initial evaluation |
| Delivery-Window Prediction | 83.4% coverage, exceeding the 80% target |
| Carrier Recommendation | Cost-speed scoring system for evaluating alternative carriers |
| Data Preparation | 39,949 cleaned shipment records and chronological validation |

Our team developed machine learning models to address the difference between promised and realized shipment transit times. By combining regression, classification, quantile regression, and counterfactual carrier scoring, the project provides a foundation for improving delivery estimates and supporting more informed logistics decisions.

## Setup and Installation

### Clone the Repository

```bash
git clone https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping.git
cd WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping
```

### Create a Virtual Environment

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

### Install Dependencies

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
```

### Run the Notebooks

```bash
jupyter notebook
```

Open the relevant project notebooks and execute the cells in order.

- September milestones: data exploration, preprocessing, and baseline development.
- October/November milestones: feature engineering, regression model comparison, and hyperparameter tuning.
- Track B classifier: on-time delivery risk classification and evaluation.
- Delivery-window notebook: quantile regression and coverage evaluation.
- Carrier recommendation analysis: counterfactual cost-speed scoring.

The notebooks can also be opened using Google Colab. Adjust the dataset paths if required by your development environment.

The dataset is included under the repository's `data/` directory, containing `train.csv` and `test.csv`.

ZIP codes should be loaded as strings to preserve leading zeros.

### Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- XGBoost and LightGBM
- Matplotlib and Seaborn
- Jupyter Notebook and Google Colab
- Git and GitHub

## Project Overview

Worldwide Express is a third-party logistics provider coordinating parcel and less-than-truckload (LTL) freight shipments across multiple carriers.

In multi-carrier shipping, differences between promised and actual delivery times create challenges for merchants, logistics providers, and customers.

Our objective was to develop machine learning models that improve shipment transit-time estimates, identify delivery risks, and support carrier selection based on cost and speed.

The project consists of four main components:

- **Track A: Transit-Time Regression:** Predict actual shipment transit times more accurately than carrier estimates.
- **Track B: On-Time Risk Classification:** Identify shipments at risk of arriving late.
- **Carrier Recommendation:** Evaluate alternative carriers based on predicted shipping costs and transit times.
- **Delivery-Window Prediction:** Provide realistic delivery windows that account for shipment uncertainty.

## Data Exploration

### Dataset Overview

The ShipStation Global Multi-Carrier Shipment Dataset is a reproducible synthetic dataset representing multi-carrier shipping scenarios, shipment characteristics, carrier performance, and delivery outcomes.

| Dataset Characteristic | Value |
|---|---:|
| Original training records | 40,030 |
| Test records | 10,120 |
| Cleaned Track B records | 39,949 |
| Features | 31 |
| Carriers | 6 |
| Service levels | 6 |
| Shipping lanes | 306 |

The dataset represents shipments between January 2024 and December 2025.

### Data Preprocessing

Several deliberate data-quality issues were addressed before model development:

- Normalized inconsistent carrier and service-level labels.
- Corrected missing and incorrect shipment weight and dimension values.
- Preserved leading zeros in ZIP codes.
- Removed duplicate records.
- Addressed missing numerical values using median values by shipment type.
- Excluded post-delivery information from predictive model inputs.

### Exploratory Data Analysis

Exploratory analysis revealed several important relationships:

- Transit times are right-skewed and concentrated around integer values.
- Service level is an important predictor of shipment transit time.
- Ground and LTL shipments show greater transit-time variation than expedited services.
- Carriers differ in average transit times and on-time delivery rates.
- Shipping month and weekday reveal potential seasonal and weekly patterns.

### Shipment Delivery Distribution

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pie1": "#2563EB", "pie2": "#F59E0B", "pieStrokeWidth": "2px"}}}%%
pie showData
    title Shipment Delivery Outcomes (%)
    "On-Time" : 73
    "Late" : 27
```

Approximately 73% of shipments arrive on time, while 27% arrive late. This class imbalance informed the use of ROC-AUC and PR-AUC rather than relying solely on classification accuracy.

## Model Development

### Training and Validation Protocol

Shipments were sorted chronologically so that older records were used for training and newer records were used for validation.

The original split was corrected to prevent shipments from the same date from appearing in both datasets. Validation checks were added to ensure that shipment dates did not overlap.

For Track B, the cleaned dataset was divided as follows:

| Dataset | Records |
|---|---:|
| Training | 31,953 |
| Validation | 7,996 |
| Total | 39,949 |

Post-delivery features were excluded to ensure that model predictions rely on information available before delivery.

### Track A: Transit-Time Regression

The carrier's promised transit time was used as the initial prediction baseline. Regression models were then developed to predict realized shipment transit times.

The following algorithms were evaluated:

| Model | Purpose |
|---|---|
| Ridge Regression | Regularized linear regression benchmark |
| Random Forest | Capture nonlinear relationships through decision-tree ensembles |
| Extra Trees | Evaluate randomized tree ensembles |
| HistGradientBoosting | Efficient gradient boosting for structured data |
| LightGBM | Evaluate efficient boosted decision trees |
| XGBoost | Capture complex feature interactions through gradient boosting |

### Feature Engineering

Temporal, shipment, dimensional weight, and interaction features were engineered to evaluate their impact on transit-time prediction.

| Model | Original Features MAE | Engineered Features MAE |
|---|---:|---:|
| Ridge | 0.5955 | 0.5894 |
| Random Forest | 0.5729 | 0.5702 |
| Extra Trees | 0.5759 | 0.5752 |
| HistGradientBoosting | 0.5442 | 0.5458 |

Feature engineering provided modest improvements for several models. However, engineered features did not consistently outperform the original feature set.

### Permutation Feature Importance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"xyChart": {"plotColorPalette": "#2563EB"}}}}%%
xychart-beta horizontal
    title "Permutation Feature Importance"
    x-axis ["Promised days", "Carrier", "Distance", "Weather", "Ship weekday", "Congestion"]
    y-axis "Increase in MAE (days)" 0 --> 1.8
    bar [1.6612, 0.3187, 0.1167, 0.0968, 0.0845, 0.0546]
```

Permutation importance was evaluated using the original-feature HistGradientBoosting candidate. Larger increases in prediction error when a feature is shuffled indicate greater model reliance on that feature.

Promised transit time was the strongest predictor, followed by carrier and shipping distance. Weather, shipping weekday, and carrier congestion also contributed to model performance.

### Hyperparameter Tuning

Randomized hyperparameter search and time-series cross-validation were used to evaluate opportunities for improving regression performance.

| XGBoost Configuration | Validation MAE |
|---|---:|
| Before additional tuning | **0.5366** |
| After additional tuning | 0.5374 |

The original XGBoost configuration remained the stronger result in this comparison.

### Track B: On-Time Risk Classification

The Track B classifier predicts whether a shipment will arrive by its promised delivery date using the `delivered_on_time` target variable.

The classification pipeline included:

- Cleaning 40,030 shipment records, resulting in 39,949 usable records.
- Normalizing inconsistent carrier and service-level labels.
- Addressing missing and incorrect numerical values.
- Removing duplicate records.
- Applying a chronological training and validation split.
- Excluding post-delivery features, including `transit_days`.
- Adding date-overlap and excluded-feature validation checks.
- Training and evaluating multiple classification models.

| Model | Purpose |
|---|---|
| Dummy Classifier | Establish a reference classification baseline |
| Logistic Regression | Provide an interpretable linear classification model |
| Random Forest | Capture nonlinear relationships and interactions between shipment characteristics |

ROC-AUC and PR-AUC were selected to evaluate classification performance given the imbalanced target distribution.

Additional late-delivery evaluation was developed to assess the classifier's performance on the minority class.

**Related Contributions:**

- [PR #10: Chronological split correction and README updates](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/10)
- [PR #11: Track B on-time risk classifier implementation](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/11)
- [PR #12: Late-delivery evaluation](https://github.com/Break-Through-Tech/WWEX-1A-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/12)

### Stretch Goal: Counterfactual Carrier Recommendation

The carrier recommendation system evaluates alternative eligible carriers for individual shipments using predicted shipping costs and transit times.

The system incorporates:

- XGBoost-based cost and transit-time predictions.
- Historical shipping-lane eligibility.
- Carrier-specific shipment conditions.
- Cost-speed scoring to compare alternative carriers.
- Estimated shipping cost and delivery-time savings.

The resulting recommendations support more informed carrier selection decisions based on business priorities.

### Stretch Goal: Delivery-Window Prediction

Quantile regression was used to estimate realistic delivery windows rather than relying on a single predicted arrival date.

This approach accounts for uncertainty in shipment transit times and supports more reliable customer-facing delivery estimates.

## Results & Key Findings

### Evaluation Metrics

| Metric | Description |
|---|---|
| MAE | Average absolute difference between predicted and realized transit times |
| RMSE | Prediction error metric that places greater emphasis on larger errors |
| Within One Day | Percentage of predictions within one day of realized transit time |
| ROC-AUC | Ability to distinguish between on-time and late shipments across classification thresholds |
| PR-AUC | Precision-recall performance for the selected positive class |
| Coverage | Percentage of shipments whose realized transit time falls within the predicted delivery window |

### Track A: Transit-Time Regression

```mermaid
%%{init: {"theme": "base", "themeVariables": {"xyChart": {"plotColorPalette": "#2563EB"}}}}%%
xychart-beta horizontal
    title "Transit-Time Prediction Error"
    x-axis ["Promise baseline", "Initial model", "XGBoost"]
    y-axis "MAE (days)" 0 --> 1
    bar [0.8408, 0.546, 0.5366]
```

| Metric | Initial Model | XGBoost |
|---|---:|---:|
| MAE (days) | 0.546 | **0.5366** |
| RMSE (days) | 0.775 | **0.7580** |
| Within one day | 86.6% | **87.71%** |
| MAE reduction from baseline | Approximately 35% | **36.2%** |

XGBoost achieved the strongest reported transit-time prediction performance, reducing mean absolute error by approximately 36.2% compared to the promised-days baseline.

Approximately 87.71% of its validation predictions were within one day of the realized shipment transit time.

### Track B: On-Time Risk Classification

```mermaid
%%{init: {"theme": "base", "themeVariables": {"xyChart": {"plotColorPalette": "#94A3B8, #2563EB"}}}}%%
xychart-beta
    title "On-Time Classification Performance"
    x-axis ["ROC-AUC", "PR-AUC"]
    y-axis "Score" 0 --> 1
    bar [0.884, 0.946]
    bar [0.891, 0.949]
```

First series: Logistic Regression. Second series: Random Forest.

| Model | ROC-AUC | PR-AUC |
|---|---:|---:|
| Logistic Regression | 0.884 | 0.946 |
| Random Forest | **0.891** | **0.949** |

Random Forest achieved the strongest initial classification performance in PR #11.

A ROC-AUC of 0.891 demonstrates strong discrimination between on-time and late shipments. The reported PR-AUC of 0.949 uses on-time delivery as the positive class.

Separate late-delivery evaluation provides additional insight into identifying shipments at risk of delay.

### Delivery-Window Prediction

```mermaid
%%{init: {"theme": "base", "themeVariables": {"xyChart": {"plotColorPalette": "#2563EB, #F59E0B"}}}}%%
xychart-beta
    title "Delivery-Window Coverage"
    x-axis ["Overall", "Ironclad Freight"]
    y-axis "Coverage (%)" 0 --> 100
    bar [83.4, 77.5]
    line [80, 80]
```

The horizontal line represents the 80% coverage target. Ironclad Freight coverage is represented by the midpoint of its reported approximate 77–78% range.

| Metric | Result |
|---|---:|
| Target coverage | 80% |
| Overall coverage | **83.4%** |
| Coverage above target | 3.4 percentage points |
| Ironclad Freight coverage | Approximately 77–78% |

The delivery-window model exceeded the overall coverage target while providing narrower delivery windows than the promised-date ±1 day baseline.

Performance remained generally consistent during peak-season periods, with opportunities to improve coverage for Ironclad Freight.

## Business Impact

### Improved Customer Experience

More accurate shipment transit-time predictions can help merchants provide customers with realistic delivery expectations.

### Enhanced Operational Efficiency

Identifying shipments at risk of delays can support proactive shipment management and earlier communication of potential disruptions.

### Data-Driven Carrier Selection

Evaluating alternative carriers based on predicted costs and delivery times can support more informed shipping decisions.

### Reduced Delivery Uncertainty

Quantile-based delivery windows provide a more informative range of expected arrival dates rather than relying on a single estimate.

## Future Improvements

- Enhance model calibration and evaluate performance across different carriers, shipping lanes, and shipment modes.
- Refine late-delivery risk predictions to support proactive shipment management.
- Further optimize carrier recommendations based on cost and transit-time predictions.
- Improve delivery-window coverage across varying shipping conditions.
- Extend model validation to operational shipment data.
- Explore integration opportunities within existing logistics workflows.

## Acknowledgements

Thank you to Arjun Srinivasan at Worldwide Express for advising this project, Ayush Amberkar for coaching, and the Break Through Tech AI Studio program for providing the opportunity to apply machine learning to an industry logistics challenge.
