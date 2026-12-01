# Customer Behavior, Retention and Churn Analysis

## Project Overview

This project uses Python and statistical analysis to explore customer purchasing behavior, retention, churn patterns and marketing campaign performance. It combines exploratory data analysis (EDA), hypothesis testing, data visualization and statistical inference to support data-driven business decisions.

## Objectives

- Understand customer spending patterns and identify unusual purchases.
- Compare purchasing behavior across genders and regions.
- Investigate the association between product categories and customer churn.
- Compare average purchase amounts across marketing campaigns.
- Assess distribution normality, demonstrate the Central Limit Theorem and estimate the population mean.

## Dataset

The original `customer_behavior.csv` dataset contains 5,000 records and seven columns.

| Column | Description |
| --- | --- |
| CustomerID | Customer identifier |
| Gender | Customer gender |
| Region | Geographical region |
| PurchaseAmount | Customer purchase amount |
| ProductCategory | Product category |
| Churn | Customer churn status (Yes/No) |
| CampaignGroup | Marketing campaign group (A/B) |

## Tools and Technologies

- Python 3
- Jupyter Notebook
- Pandas — data manipulation and cleaning
- NumPy — numerical calculations and sampling
- Matplotlib and Seaborn — data visualization
- SciPy — statistical tests and confidence intervals

## Statistical Analysis

| No. | Research question | Method |
| --- | --- | --- |
| 1 | What are the mean, median and mode of purchase amounts? | Descriptive statistics |
| 2 | Are there unusual purchase amounts? | IQR method and boxplot |
| 3 | What is the shape of the spending distribution? | Skewness and excess kurtosis |
| 4 | Does average spending differ by gender? | Welch's independent t-test |
| 5 | Is product category associated with churn? | Chi-square test and Cramer's V |
| 6 | Does average spending differ across regions? | One-way ANOVA, Levene's test and Welch ANOVA if needed |
| 7 | Which campaign has higher average spending? | Welch's independent t-test |
| 8 | Are purchase amounts normally distributed? | D'Agostino-Pearson test and Q-Q plot |
| 9 | How does sample size affect the sampling distribution? | Central Limit Theorem simulation |
| 10 | What is the 95% confidence interval for mean spending? | Student's t confidence interval |

## Methodology

1. Load and inspect the dataset.
2. Check missing values, standardize categorical fields and convert purchase amounts to numeric values.
3. Remove exact duplicate records and check repeated customer IDs.
4. Exclude missing observations separately for each analysis; retain potential outliers for investigation.
5. Perform exploratory analysis and statistical tests at an individual significance level of 0.05.
6. Visualize results and interpret their statistical and business implications.
7. Optionally export analysis results as CSV files.

## Preliminary Findings

The following figures are based on the initial inspection of the original dataset, before any duplicate removal. Run the notebook for the final cleaned-data results.

| Metric | Value |
| --- | ---: |
| Total records | 5,000 |
| Valid purchase amounts | 4,850 |
| Mean purchase amount | 1,003.95 |
| Median purchase amount | 998.08 |
| Standard deviation | 482.11 |
| Valid churn observations | 4,735 |
| Observed churn rate | 41.03% |
| Observed retention rate | 58.97% |
| Approximate 95% confidence interval for mean spending | 990.38–1,017.52 |
| Campaign comparison p-value | 0.2139 |

Campaign A has a higher observed mean purchase amount, but the preliminary Welch's t-test does not establish a statistically significant difference at the 5% level. This does not establish that the campaigns are equivalent or that either has better overall return on investment.

## Visualizations

The notebook includes missing-value charts, categorical frequency charts, histograms, density curves, boxplots, churn heatmaps, stacked bar charts, campaign mean comparisons with confidence intervals, Q-Q plots, sampling distributions and a hypothesis-testing summary chart.

## Project Structure

```text
Customer_Behavior_Analysis/
├── README.md
├── customer_behavior.csv
├── Customer_Behavior_Analysis.ipynb
```

## Installation and Usage

Open a terminal in the project folder and install the dependencies:

```bash
python -m pip install pandas numpy matplotlib seaborn scipy notebook
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Customer_Behavior_Analysis.ipynb`, ensure `customer_behavior.csv` is in the same directory, and select **Run All** from the notebook menu.

If a library is missing in the active notebook environment, run this in a code cell:

```python
%pip install pandas numpy matplotlib seaborn scipy
```

Restart the kernel after installation and run all cells again. The optional final export cell creates the `analysis_results` directory.

## Business Recommendations

- Investigate drivers of churn and evaluate loyalty programs and personalized retention offers.
- Examine high-value purchases as potential opportunities for customer segmentation.
- Investigate product categories with higher observed churn rates before implementing interventions.
- Use statistically supported regional spending differences to inform marketing decisions.
- Evaluate campaigns using conversion rates, costs, retention and ROI in addition to purchase amounts.
- Improve data collection to reduce missing values and potential bias.

## Limitations

- Missing values can introduce bias and cause sample sizes to differ across analyses.
- Statistical inference assumes independent observations and sufficiently representative samples.
- Associations do not establish causation, and statistical significance does not guarantee business significance.
- Multiple hypothesis tests can increase false-positive risk.
- The dataset lacks sufficient time-based information for longitudinal retention analysis.
- Purchase amounts alone do not measure overall campaign effectiveness.

## Conclusion

This project demonstrates how descriptive statistics, hypothesis testing and statistical visualization can help businesses understand customer behavior and identify opportunities for retention, segmentation and marketing optimization. The notebook provides a reproducible workflow for calculating results and interpreting them in a business context.
