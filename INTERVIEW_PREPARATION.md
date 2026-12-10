# Interview Preparation: Retail Customer Analytics

Use these answers as a starting point and explain the decisions in your own words. Values below are the results recorded in the notebooks and README; they have not been re-computed in this checkout because the UCI workbook and notebook dependencies are not present.

## Project walkthrough

### Explain the project architecture.

The project uses six notebooks over Online Retail II. Notebook 01 audits and prepares transactions and writes a Parquet analytical base plus a confirmed non-product-code list. Notebook 02 builds a normalized SQLite model, checks its keys and revenue conservation, and exports reporting tables. Notebook 03 compares quantile RFM segments with K-Means macro-segments. Notebook 04 builds acquisition cohorts and models time to an inactivity-based churn event. Notebook 05 predicts a 90-day repurchase using historical features and a temporal holdout. Notebook 06 audits product catalogue quality and prices the affected revenue. Power BI files provide a dashboard template and a static PDF export.

### Why did you choose this dataset?

Online Retail II contains transaction-level history over two years, including customer identifiers, product codes, quantities, prices, dates, and cancellations. That supports both customer analytics and product-quality analysis. Its missing customer IDs, non-product codes, cancellation rows, and inconsistent descriptions also make data-quality decisions visible rather than hypothetical.

### What business problem are you solving?

The customer analysis asks where revenue comes from, how customer activity changes over time, and whether near-term repurchase can be ranked for campaign planning. The product analysis asks whether product labels are reliable enough for merchandising and how much revenue is tied to records with inconsistent labels. The analysis is descriptive and predictive; it does not establish that a campaign causes a purchase.

### What are the main limitations?

The source ends on 9 December 2011, the final month is incomplete, and 22.77% of rows have no customer ID. Churn is not directly observed, so its inactivity threshold is a modelling convention. The repurchase evaluation is a single seasonal window whose positive rate differs from training. The product cancellation rate is only a proxy because the data has no page views, baskets, or conversion funnel. The results should be revalidated on current data before operational use.

## Python and Pandas

### How did you handle missing values?

I measured missingness by both row count and revenue. Rows without a customer ID remain useful for product analysis, but customer-level modelling excludes them because they cannot be assigned to a person. Missing descriptions are separated into codes that are never described and codes with a description elsewhere. I avoid filling fields with arbitrary values when their meaning cannot be recovered from the data.

### When would you use `groupby` and `agg` here?

They turn transaction rows into customer, invoice, or product summaries. RFM features, customer country resolution, invoice checks, and product revenue rankings all aggregate at a defined business grain. I state that grain first so that line counts are not confused with invoice or customer counts.

### Why use `merge`?

Notebook 02 separates customers, products, invoices, and invoice lines. Joins reconstruct the dimensions needed for analysis. Before trusting a join, I check key uniqueness, orphan counts, and whether row count and revenue are conserved.

### How did you handle duplicates?

The notebook audits repeated transaction identifiers and entity mappings rather than dropping duplicate-looking rows blindly. Multiple lines on an invoice can be valid. For customer-country and product-description conflicts, notebook 02 uses a documented deterministic rule based on frequency and recency, and records the normalization limitation.

### How did you engineer features?

RFM summarizes recency, order frequency, and net monetary value. The repurchase model uses six values calculated only from transactions available by the prediction cutoff: recency, frequency, monetary value, average basket value, tenure, and distinct products. Cancellation rate is profiled separately and excluded from model features in the recorded implementation.

## SQL and data modelling

### Why normalize the transaction table?

The normalized SQLite design keeps customer, product, invoice, and line facts at their natural grains and reduces repeated attributes. Primary keys, foreign keys, a domain check, and indexes make assumptions explicit. The flat Parquet file remains useful for notebook analysis.

### What is the difference between an inner join and a left join?

An inner join keeps only matching rows from both sides. A left join keeps every row from the left table and adds matching right-side values when available. I choose based on the question and verify whether unmatched rows are expected; otherwise, a join can silently remove records.

### Why use a CTE?

A common table expression names an intermediate result inside a query. It makes multi-step questions easier to read, such as aggregating revenue first and then ranking customers, without hiding the business grain in a deeply nested query.

### What is a window function? How is it used?

A window function calculates across related rows while retaining each row. `RANK`, `NTILE`, `LAG`, and running totals in notebook 02 support customer ranking, bucketing, period-over-period comparison, and cumulative revenue without collapsing the result to one row per group.

### How do constraints help data quality?

Primary and foreign keys prevent invalid entity references; a `CHECK` constraint restricts a flag to valid values. Notebook 02 also runs `foreign_key_check` and attempts an invalid insert to demonstrate that the database rejects it. Constraints complement upstream validation; they do not prove that every business definition is correct.

## Statistics

### When is the median more informative than the mean?

When a distribution is skewed or has extreme values. Customer monetary value and order frequency are strongly right-skewed, so the median describes a typical customer better, while the mean remains useful for totals and financial planning.

### What does standard deviation measure?

It measures spread around the mean in the variable's units and is sensitive to outliers. It is useful for roughly symmetric distributions; for skewed retail measures, I would pair it with quantiles or an interquartile range.

### Does correlation show that one variable causes another?

No. It measures association, and Pearson correlation captures linear association. For example, transaction revenue is mathematically related to quantity and price, but this does not show that changing either causes customer demand to change.

### What does a p-value mean?

Under a specified null hypothesis and model assumptions, it is the probability of observing a result at least this extreme. A small p-value is not the probability that the null is true, nor does it establish practical importance. The cohort notebook pairs significance tests with effect interpretation and the Cox model.

### How do precision, recall, and F1 differ?

Precision is the share of contacted or predicted-positive customers who are actual positives. Recall is the share of all actual positives found. F1 is their harmonic mean. A campaign with limited capacity may prefer precision; a campaign focused on missing as few opportunities as possible may value recall more.

## Machine learning

### Supervised versus unsupervised learning?

Supervised learning uses a known outcome, such as the 90-day repurchase label in notebook 05. Unsupervised learning looks for structure without an outcome label, as K-Means does when it groups customers by RFM behaviour.

### Why Logistic Regression?

It is a straightforward binary-classification baseline that produces a probability score and has coefficients that can be interpreted directionally. Its performance is recorded as ROC-AUC 0.7903 and average precision (PR-AUC) 0.7551 on the notebook's holdout. The notebook compares it with a Random Forest; scaling, calibration, and additional operating-point metrics should be verified on a fresh run before deployment.

### Why compare with Random Forest?

It can represent nonlinear patterns and interactions without manually specifying them, so it is a useful complexity check against the interpretable linear model. In the recorded holdout results, Random Forest scored 0.7751 ROC-AUC and 0.7522 PR-AUC, slightly below Logistic Regression. Added complexity did not improve those metrics in that evaluation.

### Why K-Means, and how was the cluster count chosen?

K-Means offers an understandable distance-based grouping. Since RFM variables have different scales and are skewed, the notebook log-transforms and standardizes them before fitting. Silhouette analysis selected two broad clusters (recorded silhouette 0.437), while six quantile-based RFM labels remain available for more actionable detail. The cluster labels describe observed groups; they are not validated causal customer types.

### What are overfitting and underfitting?

Overfitting means learning noise or period-specific patterns that do not generalize. Underfitting means the model is too simple to capture useful structure. Comparing a simple logistic model with a Random Forest helps assess whether added flexibility improves the holdout results, but a single time window is not enough to establish robust generalization.

### How did you prevent leakage?

The final test features use transactions through 10 September 2011, and the label uses the following 90 days. The training snapshot is rebuilt at an earlier cutoff, and its label uses only the next period up to the test cutoff. Transformations that learn parameters from data should be fit on training data only. The split simulates time; it does not establish performance across all seasons.

### Why a time-based split instead of a random split?

The intended use is to rank customers using past behaviour for a future campaign. A random split can mix time periods and hide seasonality. Here the training repurchase rate was 32.2% and the test rate 43.6%, showing that the selected holdout includes a stronger seasonal period. Rolling-origin evaluation across more cutoffs is a next step.

### ROC-AUC versus PR-AUC?

ROC-AUC measures ranking across true-positive and false-positive rates. PR-AUC summarizes precision and recall and is more focused on the positive class; its no-skill reference depends on positive prevalence. The recorded test prevalence is 43.6%, so the dummy PR-AUC of about 0.434 is an appropriate reference. Average precision is used in the notebook and should be named precisely when reporting it.

### What does feature importance tell you?

It describes how a fitted model used features under a particular importance definition. It does not prove causality, and correlated features can share or distort importance. The Random Forest importance chart is exploratory, not evidence that changing a feature would change repurchase.

## Project-specific follow-ups

### Why RFM?

It condenses purchase history into three familiar dimensions: how recently, how often, and how much a customer bought. It is easy to explain to a commercial audience and creates a useful baseline. The project also retains cancellation rate separately because net monetary value alone can hide cancellation behaviour.

### How did you define churn?

The dataset has no explicit churn event. Notebook 04 defines an event when a customer has been inactive for 180 days, chosen between the observed 90th and 95th percentiles of purchase intervals. Customers who have not yet crossed that threshold by the observation end are right-censored. The threshold is a stated operational convention, not a naturally observed boundary.

### Why Kaplan-Meier and Cox regression?

Kaplan-Meier estimates survival while handling right-censored customers. Cox regression estimates covariate associations with the event hazard. The project checks the proportional-hazards assumption and stratifies the model when purchase frequency violates it. Because purchase frequency is measured over the observation history, it is not a clean baseline treatment variable; its hazard ratio is associative and should be interpreted cautiously.

### Why did Logistic Regression beat Random Forest?

The recorded evaluation shows a small but consistent advantage for Logistic Regression on both ROC-AUC and PR-AUC. The six-feature relationship may be adequately represented by the linear model, while the forest's flexibility did not help on this holdout. I would avoid claiming that this proves a generally linear relationship; seasonality and a single holdout limit that conclusion.

### What action could a retailer take from the repurchase model?

Use the ranking to prioritize a limited campaign audience, then test campaign impact with a randomized holdout. The top predicted decile had a recorded 90.7% repurchase rate (2.08 times the holdout base rate), but many customers may have repurchased anyway. An experiment is needed to estimate incremental purchases and profit, rather than treating prediction as uplift.

### What is the product-quality finding?

The recorded notebook estimates 46.1% of positive product revenue is associated with codes carrying inconsistent descriptions. This is revenue exposed to unreliable product-level reporting, not revenue lost. A separate case-only code duplication check finds revenue split across codes. These findings support prioritizing catalogue cleanup, but a canonical product master is needed to quantify corrected totals confidently.

### What would you improve next?

First, rerun the notebooks from a clean environment and reconcile their documented row-count differences. Then evaluate repurchase across multiple rolling time cutoffs, add a train-fitted preprocessing pipeline and report precision, recall, F1, confusion matrix, and calibration at a campaign-relevant threshold. Finally, compare campaign outcomes with a randomized control group and validate product-code fixes with an authoritative catalogue.
