# A/B Testing Marketing Campaign Analysis

## Project Overview

This project analyzes the results of an A/B test for a marketing campaign. The goal is to determine whether the new campaign version performed better than the original version based on user behavior and conversion results.

A/B testing is commonly used in marketing and product analytics to compare two versions of a campaign, webpage, email, or advertisement. By using statistical testing, businesses can make decisions based on evidence instead of assumptions.

## Business Problem

Marketing teams often need to know whether a new campaign actually improves performance before fully launching it. A new design, message, promotion, or targeting strategy may appear better, but it must be tested using real user data.

The main business question for this project is:

**Did the new marketing campaign produce a statistically significant improvement compared to the original campaign?**

## Dataset

The dataset contains user-level A/B testing results. Each record represents a user who was assigned to either the control group or the treatment group.

The dataset may include columns such as:

* User ID
* Group assignment
* Landing page or campaign version
* Conversion result
* Timestamp
* User behavior or engagement information

The control group represents users who saw the original campaign, while the treatment group represents users who saw the new campaign.

## Tools and Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Statsmodels
* Jupyter Notebook
* GitHub

## Project Workflow

### 1. Data Loading

The dataset was loaded into a Jupyter Notebook and reviewed to understand its structure, column types, and available variables.

### 2. Data Cleaning

The data cleaning process included:

* Checking missing values
* Checking duplicate records
* Reviewing data types
* Removing or handling inconsistent records
* Verifying that users were correctly assigned to the control or treatment group
* Ensuring that campaign versions matched the correct test groups

This step was important because incorrect group assignment or duplicate users could affect the accuracy of the A/B test results.

### 3. Exploratory Data Analysis

Exploratory analysis was performed to understand the overall campaign performance.

The analysis included:

* Total users in each group
* Conversion counts
* Conversion rates
* Distribution of users across test groups
* Comparison between the control and treatment groups

This helped identify whether the new campaign appeared to perform better before running formal statistical testing.

### 4. A/B Test Hypothesis

The project used hypothesis testing to compare the conversion rate of the control group and the treatment group.

The hypotheses were:

**Null Hypothesis:**
The new marketing campaign does not improve the conversion rate compared to the original campaign.

**Alternative Hypothesis:**
The new marketing campaign improves the conversion rate compared to the original campaign.

### 5. Statistical Testing

A statistical test was performed to determine whether the observed difference in conversion rates was statistically significant.

The analysis focused on:

* Conversion rate difference
* P-value
* Significance level
* Confidence in the test result

A common significance level of 0.05 was used to decide whether the result was statistically significant.

### 6. Result Interpretation

The result of the A/B test was interpreted from a business perspective.

The analysis answered whether the company should:

* Keep the original campaign
* Launch the new campaign
* Continue testing with more data
* Review other business factors before making a final decision

## Key Insights

* A/B testing provides a structured way to evaluate campaign performance.
* Conversion rate is the main metric used to compare the control and treatment groups.
* A higher conversion rate alone is not enough; the result must also be statistically significant.
* Statistical testing helps reduce the risk of making decisions based on random variation.
* The final business recommendation depends on both the statistical result and practical business impact.

## Project Files

```text
ab-testing-marketing-campaign/
│
├── data/
│   └── ab_test_results.csv
│
├── notebooks/
│   └── ab_testing_marketing_campaign.ipynb
│
├── images/
│   ├── conversion_rate_comparison.png
│   └── ab_test_summary.png
│
├── requirements.txt
└── README.md
```

## How to Run This Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ab-testing-marketing-campaign.git
```

### 2. Install required packages

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

Open the Jupyter Notebook file:

```text
notebooks/ab_testing_marketing_campaign.ipynb
```

Run the notebook step by step to reproduce the data cleaning, exploratory analysis, statistical testing, and final business recommendation.

## Example Requirements File

```text
pandas
numpy
matplotlib
seaborn
statsmodels
jupyter
```

## Skills Demonstrated

This project demonstrates the following skills:

* Data cleaning
* Exploratory data analysis
* A/B testing
* Hypothesis testing
* Conversion rate analysis
* Statistical interpretation
* Business decision-making
* Python programming
* Data visualization
* Jupyter Notebook documentation

## Business Recommendation

Based on the A/B testing results, the final recommendation should be made by comparing the conversion rates and statistical significance of the test.

If the treatment group shows a statistically significant improvement, the new marketing campaign may be recommended for launch. If the result is not statistically significant, the company should continue using the original campaign or collect more data before making a final decision.

## Conclusion

This project shows how A/B testing can help marketing teams make data-driven decisions. Instead of relying only on opinions or surface-level performance differences, statistical testing provides stronger evidence about whether a new campaign actually improves results.

The project demonstrates how Python can be used to clean data, calculate conversion rates, run hypothesis tests, and translate statistical results into business recommendations.

## Future Improvements

Future improvements could include:

* Testing additional campaign metrics such as click-through rate, revenue, or retention
* Segmenting users by customer type, location, or device
* Running the test for a longer period
* Creating a dashboard to monitor campaign performance
* Comparing multiple campaign variations using multivariate testing
* Adding confidence intervals for clearer result interpretation

## Author

Cai
