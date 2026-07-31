# Task 2 — Exploratory Data Analysis: Bank Marketing Campaign

## 1. Objective

Perform a complete Exploratory Data Analysis (EDA) on a bank marketing dataset to understand customer behavior, identify the factors associated with term deposit subscription, detect data quality issues, test initial hypotheses and provide useful recommendations for future campaigns.

The main business question was:

> **How can the bank use customer and campaign data to better understand term deposit subscriptions and improve the effectiveness of future marketing campaigns?**

## 2. Mapping to the Task 2 requirements

| Requirement from the brief | What was done |
|---|---|
| *Ask meaningful questions about the dataset before analysis* | Business questions and eight initial hypotheses were defined before interpreting the results. They covered customer profiles, financial commitments, communication methods, campaign frequency, previous contacts and seasonal differences. |
| *Explore the data structure, including variables and data types* | The dataset dimensions, column names, Pandas data types and analytical variable types were examined. Numerical, categorical, binary and ordered variables were identified. |
| *Identify trends, patterns and anomalies within the data* | Univariate, bivariate and multivariate analyses were performed using descriptive statistics and varied visualizations. Customer segments, campaign trends, class imbalance and extreme values were identified. |
| *Test hypotheses and validate assumptions using statistics and visualization* | Chi-square and Mann–Whitney U tests were used with effect-size measures such as Cramér's V and rank-biserial correlation. |
| *Detect potential data issues or problems to address in further analysis* | Missing values, duplicates, `unknown` categories, the special value `pdays = -1`, negative balances, zero-duration calls, extreme values and data leakage were investigated. |

## 3. Dataset and business context

The dataset describes a direct telephone marketing campaign conducted by a banking institution. The objective of the campaign was to encourage customers to subscribe to a term deposit.

The original dataset contains **45,211 observations** and **17 variables**:

- customer profile: `age`, `job`, `marital`, `education`;
- financial situation: `default`, `balance`, `housing`, `loan`;
- current campaign: `contact`, `day`, `month`, `duration`, `campaign`;
- previous campaigns: `pdays`, `previous`, `poutcome`;
- target variable: `y` (`yes` or `no`).

The dataset does not contain a unique customer identifier. It is therefore not possible to confirm whether every row represents a different customer.

## 4. Methodology followed

The work was completed step by step in a Jupyter notebook:

1. Importing the required Python libraries and loading `train.csv` with the correct separator (`;`).
2. Verifying the dataset dimensions, columns and target variable.
3. Exploring data types and classifying the variables according to their analytical roles.
4. Checking missing values, duplicates, unknown categories, numerical ranges and logical consistency.
5. Analyzing the target variable and the overall subscription rate.
6. Performing univariate analysis of numerical and categorical variables.
7. Comparing subscription rates across customer profiles and campaign characteristics.
8. Studying multivariate relationships and numerical correlations.
9. Testing the initial hypotheses statistically.
10. Documenting treatment decisions for special values and potential anomalies.
11. Translating the results into business recommendations.

The visualizations were diversified according to the question being studied. They included histograms, boxplots, violin plots, horizontal bars, lollipop charts, heatmaps, ECDF curves, step charts, bubble charts, dumbbell charts and Pareto charts.

## 5. Key results obtained

### Overall campaign performance

- **5,289 subscriptions** out of 45,211 contacts.
- Overall subscription rate: **11.70%**.
- The target variable is imbalanced: **88.30% `no`** and **11.70% `yes`**.

### Customer profile patterns

- Customers aged **65 or older** achieved a subscription rate of **42.10%**.
- Customers aged **18–24** achieved **25.59%**.
- The highest occupational rates were recorded for:
  - students: **28.68%**;
  - retired customers: **22.79%**;
  - unemployed customers: **15.50%**;
  - management customers: **13.76%**.
- Blue-collar customers represented the largest occupational group but achieved only **7.27%**.
- Single customers subscribed more frequently (**14.95%**) than married customers (**10.12%**).
- Customers with tertiary education achieved **15.01%**, compared with **8.63%** for primary education.

### Financial situation

- Subscribers had a median balance of **733**, compared with **417** for non-subscribers.
- Customers without a housing loan achieved **16.70%**, compared with **7.70%** for customers with one.
- Customers without a personal loan achieved **12.66%**, compared with **6.68%** for customers with one.
- Customers without either loan achieved the best combined rate: **18.22%**.
- Customers with both loans achieved only **6.07%**.

### Campaign characteristics

- Cellular contacts achieved **14.92%** and telephone contacts **13.42%**.
- The unknown contact category achieved only **4.07%**.
- May contained the largest contact volume but had the lowest monthly subscription rate: **6.72%**.
- Higher rates were observed in March (**51.99%**), December (**46.73%**), September (**46.46%**) and October (**43.77%**), although these months contained fewer observations.
- Subscribers had a median call duration of **426 seconds**, compared with **164 seconds** for non-subscribers.
- Subscription decreased as the number of campaign contacts increased:
  - one contact: **14.60%**;
  - 6–10 contacts: **6.52%**;
  - 11 or more contacts: **3.93%**.

### Previous campaign history

- Previously contacted customers achieved **23.07%**, compared with **9.16%** for customers never contacted before.
- Customers with a successful previous campaign outcome achieved **64.73%**.
- Previous campaign success was the strongest categorical signal identified in the analysis.

## 6. Data quality issues and treatment decisions

| Issue identified | Observation | Decision |
|---|---|---|
| Conventional missing values | No `NaN` values detected | No action required |
| Fully duplicated rows | No complete duplicates detected | No action required |
| `poutcome = unknown` | 36,959 rows (81.75%) | Retained; mostly represents customers with no previous campaign |
| `contact = unknown` | 13,020 rows (28.80%) | Retained as a separate category to avoid major information loss |
| `education = unknown` | 1,857 rows (4.11%) | Retained as a separate category |
| `job = unknown` | 288 rows (0.64%) | Retained as a separate category |
| `pdays = -1` | 36,954 rows (81.74%) | Interpreted as “not previously contacted”, not as a negative number of days |
| Negative balances | 3,766 rows (8.33%) | Retained because they may represent real overdrafts |
| Zero-duration calls | 3 rows | Retained and flagged |
| Numerical outliers | High balances, long calls and high contact counts | Retained because they may represent legitimate behavior |
| `duration` data leakage | Only known after the call | Used for EDA, but excluded from any pre-contact predictive model |

No observation was removed. An analytical copy of the dataset was created for derived variables such as `subscribed`, `previously_contacted`, `pdays_clean` and `poutcome_clean`.

## 7. Statistical validation

A significance level of **5%** was used.

- Chi-square tests were applied to categorical variables.
- Mann–Whitney U tests were applied to skewed numerical variables.
- Effect sizes were analyzed alongside p-values because the dataset is large.

All selected hypotheses produced p-values below **0.001**.

| Hypothesis | Result |
|---|---|
| Previous campaign success increases current subscription | Supported |
| Subscribers generally have higher account balances | Supported |
| Housing and personal loans are associated with lower subscription | Supported |
| Subscription rates differ by contact method | Supported |
| High campaign frequency is associated with lower subscription | Supported |
| Successful subscriptions are associated with longer calls | Supported |
| Previous contact history influences subscription | Supported |
| Subscription rates differ across months | Supported |

The strongest categorical effect was observed for `poutcome` (**Cramér's V = 0.312**). The strongest numerical effect was observed for `duration` (**rank-biserial correlation = 0.615**).

These tests demonstrate associations, not causal relationships.

## 8. Business recommendations

1. **Prioritize previously successful customers.** Their current subscription rate was substantially higher than the overall campaign rate.
2. **Introduce contact-frequency limits.** Repeated contacts were associated with diminishing conversion and may increase operational costs or customer irritation.
3. **Distinguish high-rate and high-volume segments.** Students and retired customers had high rates, while management customers combined a large population with above-average performance.
4. **Use financial commitments in customer segmentation.** Customers without housing or personal loans converted more frequently.
5. **Evaluate campaign effectiveness using conversion rates, not contact volume alone.** May generated the most calls but one of the weakest results.
6. **Use call duration only for post-call evaluation.** It is useful for measuring customer engagement but would create data leakage in a pre-contact model.
7. **Validate the recommendations through A/B testing.** The analysis is observational and cannot prove causality.

## 9. Deliverables

- `train.csv` — original bank marketing dataset.
- Jupyter notebook (`.ipynb`) — complete step-by-step exploratory analysis, statistics and visualizations.
- `TASK2_SUMMARY.md` — concise summary of the methodology, results, data issues and recommendations.

## 10. Limitations and next steps

The analysis is limited by the absence of a customer identifier, campaign year, complete contact date, operational costs and subscription profitability. It is therefore not possible to reconstruct a complete time series, calculate return on investment or confirm that each row represents a unique customer.

The next possible step would be to build a classification model for customer targeting. Such a model should exclude `duration`, account for the imbalanced target and be evaluated using precision, recall, F1-score, ROC-AUC and precision-recall AUC rather than accuracy alone.
