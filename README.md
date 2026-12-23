
# Customer Retention Prediction and Financial Contribution Assessment in Telecommunications

### An Integrated Analytical Framework

An end-to-end research project examining telecommunications customer retention through revenue-contribution segmentation, predictive analytics, exploratory service-retention analysis, and customer-level financial contribution assessment.

---

## Overview

Why do some telecommunications customers remain with a provider while others leave? More importantly, do customers with different levels of historical financial contribution exhibit the same retention patterns?

Customer retention is a major concern for telecommunications providers, whose business models depend on maintaining subscriber relationships and generating recurring revenue. However, customers are not economically or behaviorally homogeneous. They differ in their historical revenue contributions, monthly spending, subscription characteristics, and likelihood of remaining with a provider.

A retention model that treats the entire customer base as one population may overlook these differences.

This research develops an integrated four-stage analytical framework to investigate customer retention across economically differentiated customer groups. It combines customer segmentation, regularized predictive modeling, observational service-retention analysis, and scenario-based financial contribution assessment.

Rather than stopping at predicting whether a customer will remain subscribed, the project explores how predictive information can be connected to service-related observations and customer-level financial assessments.

**The central research idea:**

> Customer retention analysis becomes more informative when customer heterogeneity, retention probabilities, service-related relationships, and financial contribution are examined together.

## Research Framework

The research is structured into four interconnected analytical stages.

| Stage | Research Focus | Analytical Objective |
|:---:|---|---|
| I | Dataset Description and Preparation | Identify customer heterogeneity through cumulative historical revenue contribution and monthly spending. |
| II | Customer Retention Prediction | Develop segment-specific regularized Logistic Regression models to estimate retention probabilities. |
| III | Exploratory Retention-Service Association and Uplift Modeling | Examine adjusted observational relationships between existing service subscriptions and retention outcomes. |
| IV | Retention-Service Allocation and Financial Contribution Assessment | Evaluate customer-level service allocation scenarios using model-implied retention probability differences and financial contribution estimates. |

Each stage builds upon the analytical outputs of the preceding stage, connecting customer characteristics with predictive results, service-related observations, and financial assessment.

---

## Methodology and Analytical Approach

### Stage I: Dataset Description and Preparation

The first stage establishes the foundation for the subsequent analysis by examining customer characteristics, historical revenue contribution, and monthly spending behavior.

Instead of conventional equal-sized customer quantiles, this research introduces a **cumulative historical revenue-contribution segmentation approach**.

Customers are ranked according to their accumulated historical charges and classified into five revenue-contribution quantiles (Q1–Q5). Each quantile represents approximately 20% of the dataset's total recorded historical revenue contribution. Consequently, the number of customers within each quantile differs.

Monthly spending is also examined within each revenue segment, allowing customers to be categorized into low, medium, and high spending groups based on their relative spending position within their respective quantile.

**Key analytical procedures:**
- Data cleaning and preprocessing.
- Dependent-variable construction, with retention coded as 1 and churn as 0.
- Cumulative historical revenue-contribution segmentation.
- Within-quantile monthly spending categorization.
- Descriptive analysis of customer characteristics and service breadth.
- Examination of monthly-charge outliers.
- Joint analysis of tenure, monthly spending, and retention.

**Research purpose:** Establish a differentiated understanding of customer value and retention behavior before developing predictive models.

### Stage II: Customer Retention Prediction Using Regularized Logistic Regression

The second stage develops separate Logistic Regression models for each of the five revenue-contribution quantiles.

The underlying premise is that customers with different historical financial contributions may exhibit different retention characteristics. Consequently, a single predictive model may not adequately represent the heterogeneity present across the customer base.

Regularized Logistic Regression is employed to estimate customer-level retention probabilities while controlling model complexity and comparing alternative regularization approaches.

**Modeling methodology:**
- Five independent quantile-specific Logistic Regression models.
- L1 (Lasso), L2 (Ridge), and Elastic Net regularization.
- Hyperparameter selection using stratified five-fold cross-validation.
- Model selection based on mean cross-validation log loss.
- Training out-of-fold predictions for classification threshold selection.
- Recall-constrained threshold selection targeting at least 75% training out-of-fold retention recall.
- Held-out evaluation of predictive discrimination and classification performance.
- Probability calibration assessment using Brier score and log loss.

The analysis evaluates predictive performance through ROC-AUC, average precision, accuracy, balanced accuracy, precision, recall, and F1-score.

A separate sensitivity analysis examines model robustness under alternative validation partitions, retention-recall requirements, predictor specifications, and class-weight configurations.

**Research purpose:** Estimate customer-level retention probabilities while examining how predictive performance and reliability differ across economically differentiated customer groups.

### Stage III: Exploratory Retention-Service Association and Uplift Modeling

The third stage examines the relationship between individual telecommunications services and customer retention.

Seven service categories are evaluated separately across the five revenue-contribution quantiles. Rather than relying exclusively on conventional predictive feature importance, the analysis applies propensity-score adjustment and Augmented Inverse Probability Weighting (AIPW) to estimate adjusted differences between existing subscribers and eligible nonsubscribers.

**Analytical methodology:**
- Service eligibility and treatment-comparison group construction.
- Service-specific propensity-score modeling.
- Cross-fitted outcome modeling.
- Augmented Inverse Probability Weighting (AIPW).
- Doubly robust estimation of adjusted retention-probability differences.
- Identification of exploratory service candidates.
- Propensity-score overlap and covariate-balance assessment.
- Effective sample size and weight concentration diagnostics.
- Alternative adjustment specifications.
- Influential observation analysis.
- Descriptive bootstrap uncertainty assessment.
- Exploratory score-ranking diagnostics.

The supplementary analysis further examines the robustness of the estimated service-retention associations through additional diagnostics and alternative specifications.

**Important methodological distinction:**

This stage uses observational customer records rather than randomized service assignments. The dataset does not provide verified service-adoption dates or establish that all explanatory variables were measured before service subscription.

Accordingly, the estimated differences are interpreted as **adjusted observational associations and exploratory uplift-style estimates**, not experimentally validated causal treatment effects.

The results provide a structured basis for identifying service and customer-segment combinations for subsequent scenario-based evaluation.

**Research purpose:** Investigate how service-retention associations vary across customer value segments and identify potentially relevant service candidates for the final analytical stage.

### Stage IV: Retention-Service Allocation and Financial Contribution Assessment

The final stage integrates the predictive outputs from Stage II with the service-related findings from Stage III.

Using the original quantile-specific Logistic Regression coefficients, customer-level explanatory variables are retained while selected service indicators are modified to represent alternative subscription configurations.

The resulting differences in predicted retention probabilities are translated into estimated financial contributions using each customer's original monthly charges.

The calculation is expressed as:

\[
\Delta FC_{iq} = \Delta P_{iq} \times MC_i
\]

Where:

- \(\Delta FC_{iq}\): Estimated incremental probability-weighted monthly billing contribution.
- \(\Delta P_{iq}\): Difference between the alternative and baseline predicted retention probabilities.
- \(MC_i\): Customer's original monthly charges.

The allocation procedure considers customer eligibility, existing subscriptions, and estimated incremental contributions.

For Q1 and Q2, two candidate services are compared, with the service associated with the greater positive estimated contribution selected for eligible customers. For Q3, Q4, and Q5, one selected service is evaluated within each respective quantile.

**Selected service configurations:**

| Revenue Quantile | Service Candidates |
|---|---|
| Q1 | OnlineBackup, TechSupport |
| Q2 | OnlineSecurity, TechSupport |
| Q3 | OnlineSecurity |
| Q4 | TechSupport |
| Q5 | OnlineSecurity |

**Key analytical procedures:**
- Integration of Stage II Logistic Regression coefficients.
- Customer-level baseline retention probability calculation.
- Alternative service configuration evaluation.
- Model-implied retention probability difference calculation.
- Customer-level allocation assessment.
- Probability-weighted monthly billing contribution estimation.
- Quantile-level and aggregate financial contribution assessment.

**Research purpose:** Connect predictive retention information with customer-level financial characteristics to examine the potential financial implications of differentiated service allocation scenarios.

Importantly, the resulting financial estimates represent model-based projections rather than realized revenue, profit, or verified financial returns.

---

## Key Research Findings

The following findings summarize the principal results reported in the thesis.

### 1. Customer Heterogeneity Across Revenue Segments

The dataset contains 7,043 customer observations distributed across five cumulative historical revenue-contribution quantiles.

The number of customers differs substantially across groups:

| Quantile | Customers | Observed Retention Rate |
|---|---:|---:|
| Q1 | 4,342 | 68.29% |
| Q2 | 1,051 | 76.40% |
| Q3 | 687 | 82.97% |
| Q4 | 534 | 85.58% |
| Q5 | 429 | 88.34% |

The observed retention rate increases progressively across the revenue-contribution quantiles. This demonstrates that retention outcomes are not uniformly distributed across the economically differentiated customer groups.

The descriptive analysis also identifies differences between historical accumulated charges and current monthly spending, highlighting the importance of distinguishing customer relationship duration from current billing characteristics.

### 2. Segment-Specific Retention Prediction

The five regularized Logistic Regression models demonstrate differences in predictive performance across revenue-contribution groups.

Key findings include:

- Held-out retention precision ranges from **89.00% to 95.83%**.
- Held-out retention recall reaches or exceeds the 75% target in four quantiles, with Q3 falling slightly below the target.
- Q1 achieves the strongest reported ROC-AUC, while Q5 exhibits substantially weaker discrimination between retained and churned customers.
- Q5 demonstrates particularly limited churn identification, despite its relatively high retention recall.
- Sigmoid probability calibration does not consistently improve Brier score or log loss across all five quantiles.

These findings illustrate why predictive evaluation should consider multiple dimensions, including discrimination, classification performance, and probability reliability.

### 3. Exploratory Service-Retention Associations

The Stage III analysis evaluates 35 quantile-service comparisons using cross-fitted doubly robust estimation.

Five primary exploratory service candidates are identified through screening based on adjusted association direction, alternative specification consistency, descriptive resampling intervals, and covariate balance:

| Revenue Quantile | Service | Adjusted Association |
|---|---|---:|
| Q1 | OnlineBackup | +5.12 percentage points |
| Q1 | TechSupport | +7.20 percentage points |
| Q2 | OnlineSecurity | +6.21 percentage points |
| Q2 | TechSupport | +7.88 percentage points |
| Q3 | OnlineSecurity | +6.73 percentage points |

Additional positive associations are observed in Q4 and Q5, although some comparisons exhibit weaker overlap or other diagnostic limitations.

The findings demonstrate that service-retention associations are not necessarily consistent across revenue segments. They also illustrate how adjustment for observed customer characteristics can materially change the interpretation of raw subscriber and nonsubscriber retention differences.

These estimates remain observational and should not be interpreted as guaranteed retention improvements from assigning a service.

### 4. Customer-Level Allocation and Financial Contribution Assessment

The Stage IV assessment evaluates alternative service configurations using the quantile-specific predictive models.

The allocation procedure identifies:

- **5,684 customer-level service allocations**
- **1,370 Service 1 allocations**
- **4,314 Service 2 allocations**
- **80.70% overall allocation rate**

The resulting financial contribution estimates are summarized below.

| Revenue Quantile | Baseline Contribution | Incremental Contribution | After Allocation | Increase |
|---|---:|---:|---:|---:|
| Q1 | 125,773.04 | 15,251.03 | 141,024.07 | 12.13% |
| Q2 | 59,236.13 | 5,655.04 | 64,891.17 | 9.55% |
| Q3 | 47,502.39 | 2,200.00 | 49,702.39 | 4.63% |
| Q4 | 42,628.60 | 1,581.83 | 44,210.43 | 3.71% |
| Q5 | 40,838.48 | 1,486.42 | 42,324.90 | 3.64% |
| **Total** | **315,978.63** | **26,174.32** | **342,152.95** | **8.28%** |

The proposed allocation scenarios produce an estimated aggregate incremental monthly billing contribution of **26,174.32**, equivalent to an 8.28% increase over the estimated baseline contribution.

Q1 accounts for the largest estimated incremental contribution, followed by Q2. The results illustrate how differences in customer composition and model-implied retention probabilities translate into different financial contribution assessments across revenue segments.

**Interpretation:** These figures are model-based projections calculated from predicted retention probability differences and original monthly charges. They do not represent observed additional revenue, profit, or a verified financial return. The analysis also does not incorporate a complete service delivery cost structure.

---

## Dataset

This research uses the **IBM Telco Customer Churn dataset**, obtained from Mendeley Data and published by Koomson (2026).

| Dataset Attribute | Description |
|---|---|
| Observations | 7,043 customers |
| Original variables | 21 |
| Industry | Telecommunications |
| Dependent variable | Customer retention |
| Retained customers | 5,174 (73.46%) |
| Churned customers | 1,869 (26.54%) |

The original churn outcome is recoded as a binary retention variable:

- `1`: Customer retained.
- `0`: Customer churned.

The dataset includes customer demographics, tenure, contractual characteristics, telecommunications service subscriptions, and billing information.

Missing `TotalCharges` values associated with zero-tenure customers are assigned a value of zero, consistent with the interpretation of total charges as accumulated historical billing.

**Dataset source:** Koomson (2026), IBM Telco Customer Churn dataset, Mendeley Data. Refer to the original publication for dataset access and usage terms.

---

## Technologies and Analytical Methods

### Programming and Data Analysis

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Openpyxl

### Statistical and Machine Learning Methods

| Analytical Area | Methods |
|---|---|
| Data Preparation | Data Cleaning, Exploratory Data Analysis |
| Customer Segmentation | Cumulative Revenue-Contribution Quantiles |
| Spending Analysis | Within-Quantile Spending Categorization |
| Predictive Modeling | Logistic Regression |
| Regularization | L1, L2, Elastic Net |
| Model Validation | Stratified Cross-Validation, Out-of-Fold Evaluation |
| Classification Evaluation | ROC-AUC, Average Precision, Precision, Recall, F1-Score |
| Probability Evaluation | Brier Score, Log Loss, Calibration |
| Observational Analysis | Propensity Score Modeling, Cross-Fitting, AIPW |
| Robustness Assessment | Covariate Balance, Effective Sample Size, Bootstrap Diagnostics |
| Financial Assessment | Retention Probability Integration, Service Allocation Scenarios, Probability-Weighted Monthly Contribution |

---

## Repository Structure

The repository is organized according to the four analytical stages.

```text
.
├── stage 1 analysis.ipynb
│
├── stage 2 main analysis.ipynb
├── stage 2 sensitivity analysis.ipynb
│
├── stage 3 main analysis.ipynb
├── stage 3 supplementary analysis.ipynb
│
├── stage 4 analysis.xlsx
│
└── README.md
```

### File Descriptions

| File | Description |
|---|---|
| `stage 1 analysis.ipynb` | Data preparation, exploratory analysis, revenue segmentation, and spending categorization. |
| `stage 2 main analysis.ipynb` | Quantile-specific regularized Logistic Regression modeling, threshold selection, and predictive evaluation. |
| `stage 2 sensitivity analysis.ipynb` | Additional sensitivity and robustness assessments of the selected predictive models. |
| `stage 3 main analysis.ipynb` | Service-specific propensity score modeling, cross-fitting, AIPW estimation, and exploratory service-retention analysis. |
| `stage 3 supplementary analysis.ipynb` | Additional diagnostic assessments, covariate balance, effective sample size, bootstrap analysis, and ranking robustness. |
| `stage 4 analysis.xlsx` | Quantile-specific customer-level model inputs, Logistic Regression parameters, and retention probability outputs used in the financial assessment. |

**Stage 4 note:** The Excel workbook contains model-ready inputs and predictive outputs for Q1–Q5. It should not be treated as a standalone executable implementation of the complete allocation procedure.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Create a Python Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install numpy pandas scikit-learn matplotlib seaborn openpyxl jupyter
```

### 4. Obtain the Dataset

Obtain the IBM Telco Customer Churn dataset from its original Mendeley Data publication and place the required input file in the appropriate working directory.

Some notebooks depend on intermediate datasets generated by earlier stages. Review the input and output paths in each notebook before execution.

### 5. Execute the Notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Recommended analytical sequence:

1. **Stage I:** Run the data preparation and customer segmentation notebook.
2. **Stage II:** Execute the primary retention prediction notebook.
3. **Stage II Supplementary:** Run the sensitivity analysis.
4. **Stage III:** Execute the exploratory service-retention analysis.
5. **Stage III Supplementary:** Run the additional diagnostic and robustness analysis.
6. **Stage IV:** Review the customer-level model-ready data and financial assessment outputs.

---

## Research Limitations

Several methodological considerations are important when interpreting this research.

### 1. Cross-Sectional Dataset

The dataset represents a customer-level snapshot rather than longitudinal records. It does not provide complete historical information about service adoption, customer interventions, or changes in subscription behavior over time.

### 2. Predictive Modeling and Causal Interpretation

The Logistic Regression models estimate retention probabilities from observed customer characteristics. Predictive relationships do not establish that modifying a particular characteristic or service will directly change retention outcomes.

### 3. Observational Service-Retention Analysis

Stage III applies propensity-score adjustment and AIPW to examine adjusted service-retention associations. However, unmeasured confounding, uncertain treatment timing, and limitations in treatment-comparison overlap restrict causal interpretation.

### 4. Financial Contribution Assumptions

Stage IV uses model-implied retention probability differences and original monthly charges to estimate probability-weighted billing contributions. These estimates do not account for a complete service delivery cost structure, realized customer behavior, or verified financial returns.

### 5. Predictive Validation

The held-out test results should be interpreted in light of earlier exploratory examination of the test set during model development. They are not equivalent to evaluation on a completely untouched external validation dataset.

### 6. Generalizability

The empirical findings are derived from one telecommunications dataset. Further evaluation using longitudinal customer records, additional providers, and independently collected datasets would be necessary to establish broader applicability.

---

## Research Contributions

This project contributes an integrated analytical perspective on telecommunications customer retention through four interconnected dimensions:

1. **Customer heterogeneity:** A cumulative historical revenue-contribution segmentation approach that differentiates customers according to their relative contribution to recorded historical charges.

2. **Segment-specific prediction:** Independent regularized Logistic Regression models that examine retention behavior across economically differentiated customer groups.

3. **Exploratory service analysis:** An observational uplift-style framework combining propensity-score adjustment, cross-fitting, and AIPW to investigate service-retention associations.

4. **Financial contribution assessment:** A customer-level framework connecting predictive retention probabilities, alternative service configurations, and probability-weighted monthly billing contributions.

Together, these components demonstrate how descriptive analysis, predictive modeling, observational adjustment, and financial assessment can be connected within a structured customer retention research framework.

---

## Acknowledgements

This research was conducted under substantial academic supervision and intellectual guidance from the research advisor. The advisor contributed to the establishment of the research framework, introduction of analytical models, development of the four-stage methodology, refinement of the research design, and formulation of its theoretical and methodological justifications.

The advisor's continued critical feedback and substantive revisions significantly shaped the study's academic direction and development.

## Author, Academic Supervision, and AI Disclosure

**Author:** Dylan Christopher Permadi

**Academic Supervisor:** Professor Nora Sharkasi

### Academic Supervision and Contributions

This research was developed under substantial academic supervision and intellectual guidance from the academic supervisor. The supervisor made significant contributions to the conceptual and methodological development of the study, including:

- Establishing and refining the overall research framework and its analytical direction.
- Introducing and guiding the selection of analytical models and statistical approaches employed in the research.
- Structuring the research into its four interconnected analytical stages.
- Providing theoretical and methodological justifications for the research design and analytical procedures.
- Critically reviewing the methodology, analytical results, and their interpretation.
- Providing substantive revisions and continuous academic feedback that shaped the development and direction of the research.

The supervisor's contributions were instrumental to the research's conceptual foundation, methodological structure, and overall academic development.

The empirical implementation, data processing, model execution, statistical analysis, interpretation of findings, and preparation of the thesis were undertaken by the author under the supervisor's academic guidance.

### AI Assistance and Disclosure

Generative AI tools, including ChatGPT (GPT), were used as supplementary tools throughout the research process. Their use included:

- Programming guidance and code development assistance.
- Troubleshooting and debugging analytical implementations.
- Clarification of statistical, computational, and methodological concepts.
- Assistance with reviewing analytical procedures and interpreting technical outputs.
- Language refinement, proofreading, and improvement of academic writing.

AI tools served as supplementary assistance and did not independently establish the research framework, determine the final methodological decisions, or assume responsibility for the research findings and conclusions. The author retained responsibility for the empirical implementation, verification of analytical outputs, interpretation of findings, and final research content.

---

*This repository is intended for academic and research purposes. The notebooks and analytical outputs are provided to support methodological transparency and further exploration of customer retention analysis in telecommunications.*
