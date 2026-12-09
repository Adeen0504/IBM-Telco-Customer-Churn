# IBM Telco Customer Churn: Business-Oriented Customer Analysis

A descriptive analysis of the IBM Telco Customer Churn dataset, written as a quick report that a manager or business stakeholder can use to understand customer behaviour and decide where to look more closely.

**This is not a churn-prediction or machine-learning project.** It uses Python (Pandas) and Matplotlib to summarise the data and answer 12 business questions.

## Contents

| File / folder | Description |
|---|---|
| `Telco_Customer_Churn.ipynb` | The analysis: data checks, 12 business questions, 6 insights, 8 charts, 6 recommendations |
| `Telco_Customer_Churn_Report.html` | One-page summary report for managers (numbers, charts, insights and recommendations, no code). Download and open in a browser |
| `original_draft/` | My original, unedited notebook and project plan, kept for reference. The business questions in them were later reworded to match the code |
| `charts/` | The 8 charts as PNG images, taken from the notebook's saved outputs |

## Dataset

- 7,043 customers (rows) and 33 columns.
- Key columns used: `City`, `Gender`, `Senior Citizen`, `Tenure Months`, `Internet Service`, `Contract`, `Paperless Billing`, `Payment Method`, `Churn Value` (1 = churned, 0 = not churned) and `Churn Reason`.
- Source: [Telco customer churn: IBM dataset on Kaggle](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset), described there as the IBM Cognos Analytics 11.1.3+ base samples dataset.
- The dataset file is not included in this repository. Download it from the Kaggle link above and save it as `Telco_customer_churn.csv` in the project folder.

## Business questions

The 12 questions are grouped into three parts. They were first drafted in conversations with AI assistants while I was learning the columns, and the wording has since been updated to describe what the code in the notebook actually calculates.

**Part 1: Decision-driven**

| Q | Question |
|---|---|
| 1 | What is the churn rate and customer count for each city, ranked from highest to lowest churn rate? |
| 2 | What are the customer count and churn rate for each gender and senior-citizen combination? |
| 3 | What are the average and median customer tenure, in months and years, for each contract type? |
| 4 | What is the percentage distribution of internet service types within each contract type? |
| 5 | Among customers who churned, what are the customer count and percentage for each recorded churn reason? |
| 6 | How many customers churned and stayed within each contract type, and what percentage is that of each contract group? |

**Part 2: Customer understanding**

| Q | Question |
|---|---|
| 7 | How are customers distributed across gender categories? |
| 8 | What are the customer count and percentage for each payment method, and which is the most common? |
| 9 | How are customers distributed across paperless billing, gender and senior-citizen status? |

**Part 3: Supporting detail**

| Q | Question |
|---|---|
| 10 | How do the churn reasons rank by customer count, and which are the top 5 and bottom 5? |
| 11 | What are the customer counts for each city by internet service type, and for each city by contract type? |
| 12 | What is the average tenure for each city and contract-type combination? |

## Key findings

All figures come from the saved outputs in the notebook.

- **Overall churn:** 1,869 of 7,043 customers churned (about 26.5%); 5,174 were retained (about 73.5%).
- **Contract type is strongly associated with churn.** Month-to-month: 42.7% churned (1,655 of 3,875 customers). One year: 11.3% (166 of 1,473). Two year: 2.8% (48 of 1,695).
- **Tenure differs by contract.** Average tenure is 18.0 months for month-to-month (median 12), 42.0 for one year (median 44) and 56.7 for two year (median 64).
- **Internet service mix differs by contract.** Fiber optic makes up 54.9% of month-to-month customers but 25.3% of two-year customers. No-internet customers make up 13.5% of month-to-month and 37.6% of two-year customers.
- **Most common recorded churn reasons** (among 1,869 churned customers): attitude of support person (192, 10.3%), competitor offered higher download speeds (189, 10.1%), competitor offered more data (162, 8.7%), "Don't know" (154, 8.2%), competitor made a better offer (140, 7.5%).
- **Senior citizens (Q2 output):** churn rates are about 41 to 42% for senior customers and about 23 to 24% for non-senior customers, for both genders. The notebook shows these values but has no written insight for them.
- **City churn rates need sample-size context.** Of 1,129 cities, the cities at 100% and 0% churn in the output have only 4 customers each, so these rates are very sensitive to single customers.
- **Payment methods:** electronic check is the most common (2,365 customers, 33.6%).

These are observed patterns in the data. They do not prove what causes customers to leave, and churn reasons are as reported in the dataset, not independently verified.

## Charts

Saved in `charts/`. The charts were produced as simple exploratory plots, and several plot customer counts, not churn rates. Their titles inside the images are the generic Matplotlib titles; the notebook headings describe what each one shows.

| File | What it plots |
|---|---|
| `chart_1_churn_reasons_top5_bottom5.png` | Number of churned customers for the 5 most and 5 least common churn reasons |
| `chart_2_churned_vs_retained_pie.png` | Churned vs retained customers (pie chart) |
| `chart_3_customers_by_contract.png` | Customers by contract type (counts) |
| `chart_4_customers_by_internet_service.png` | Customers by internet service type (counts) |
| `chart_5_cities_top5_bottom5_by_customer_count.png` | Top 5 and bottom 5 cities by number of customers (counts; many cities are tied at 4) |
| `chart_6_paperless_billing_customers.png` | Customers by paperless billing (Yes / No) |
| `chart_7_payment_method_customers.png` | Customers by payment method |
| `chart_8_gender_senior_citizen_customers.png` | Customers by gender and senior-citizen status (stacked bars) |

## Recommendations

Proposed actions and areas to investigate, based on the patterns above. They are not proven solutions.

1. **Review customer-support quality.** "Attitude of support person" is the most common recorded churn reason. Consider an internal review with support staff and training.
2. **Collect more detailed exit feedback.** The churn-reason field gives one category per customer, and "Don't know" is among the most common. A structured survey or interview could capture more detail.
3. **Compare services with competitors.** Several leading reasons involve competitors offering higher speeds, more data or better offers. A competitive analysis would need competitor data.
4. **Explore incentives for longer contracts.** Month-to-month customers churn far more than one-year and two-year customers. This is an association, so any incentive should be tested before being relied on.
5. **Research customer needs and service expectations.** The data shows which optional services customers have, not why they do or do not use them.
6. **Assess infrastructure, technology and service capabilities.** Check whether speeds, data allowances and reliability meet current expectations. The dataset does not show that any equipment is outdated.

## Limitations and scope

- The analysis is descriptive and observational. It does not test cause and effect.
- Churn reasons are customer-reported categories. They do not fully explain why each customer left.
- Missing values were not filled in. `Churn Reason` is empty for customers who did not churn, which is expected.
- The data cleaning check compares original and lower-case unique values for the text columns. It does not change any values, and it does not check for extra spaces.
- Some analyses are partial: Q10 does not split reasons by contract type, Q11 gives two separate count tables without a combined view or a conclusion, Q12 displays only the first five rows, and Q3 and Q6 do not show a separate overall tenure average or overall churn percentage.
- Some intended analyses are not in the notebook: churn rate by gender alone, churn rate for senior versus non-senior customers alone, paperless-billing adoption rate within each gender and senior group, and the top three churn reasons by contract type. Q2 shows churn by gender and senior status together.
- Notes under some outputs in the notebook explain where a column name or output could be misread (for example `overall_churn_share` in Q2 and `churn_percentage` in Q7).
- The saved outputs were not all produced in a single top-to-bottom run (cells were re-run in a different order), so re-run the notebook from the top before relying on any single output.
- `Seaborn` and `NumPy` are imported but not used.

## How to run

1. Install the requirements: `pip install pandas matplotlib jupyter`
2. Place `Telco_customer_churn.csv` in the same folder as the notebook.
3. Open `Telco_Customer_Churn.ipynb` and choose **Restart & Run All**.

The notebook was run with a recent version of Pandas in which text columns show as the `str` data type. `df.select_dtypes("str")` may not work in older Pandas versions; use `"object"` there.

## AI usage

I used AI assistants (ChatGPT and Claude) as a learning and communication tool, in three ways:

- **Understanding the data:** to learn what the dataset's columns and business concepts mean, and to talk through what questions I could ask of the data. The business questions were drafted and refined in those conversations.
- **Syntax help:** to learn general Pandas and Matplotlib syntax I did not know yet, such as `groupby` with `.agg()` and plotting subplots. I chose which columns and values to analyse and how to apply them.
- **Wording and format:** to check the wording and format of the insights and recommendations so that they read clearly for a manager or business stakeholder. The ideas come from the results in the notebook.

Because the questions were drafted in conversation, some did not match what my code calculates, so I reworded them to match the code. Claude also helped review the notebook against my notes and prepare this README and the HTML export.


