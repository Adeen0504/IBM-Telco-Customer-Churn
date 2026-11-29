# Project Statement

Summarize the entire dataset into a quick report, A manager and business stakeholder can act upon and make better decision


---

The Dataset has 7043 Rows and 33 Columns.

---

# Business Question 

Note- This are the possible questions that i want to solve.

Here in this project i have decided to divide the Business Questions into three parts/categories.

1. Decision-Driven Business Questions.
2. Company/Customer Understanding Business Questions.
3. Supporting Insights Business Questions.

# Decision-Driven Business Questions (Q1-Q6):

This type of Business Questions summarize the dataset in such a way that their answer can support management decisions and here it there might be a immediate decision making for this questions.

# Business Unerstanding Questions (Q7-Q9):

This type of Business Questions summarize the dataset in such a way that it tells about the business/customers where their is no need of immediate decision for this questions.

# Supporting Insights Business Questions (Q10-Q12):

This type of business questions provides a depth analysis for Decision-Driven Business Qiestions.

---

# Questions

Q1- What is the Churn rate for city wise.
note- Since the value in the country and state are only one, use city column and find both the maximum churn rate and minimum churn rate.

Q2- What is the Churn rate by senior citizen column.
note- senior citizen gives two values yes/no which is the customer senior citizen or not.

Q3- What is the Average tenure Year, and find the average tenure year by contract column.

Q4- Find the Values for contract by internet service column.

Q5- what are the most common churn reason for when churn score is taken as it is and when the churn score is above 70.

Q6- Find the churn value percentage by contract column. also find how many % of customer has churned and how many have not churned for both entire dataset and for this question.
note- here 1 in churn value indicate that the customer has churned and 0 indicate the customer has not yet churned.

Q7- What is the Churn rate gender wise.

Q8- What is the Common payment Method.

Q9- Find who uses the paperless billing the most through senior citizen and gender column.

Q10- Find contract type for the top 3 Churn reason and check the percentage they cover in the total churn rate

Q11- Find different internet services given to the customer by city column and check their contract types.

Q12- Find average tenure months for contract types city wise. and find the average monthly charges by contract type.

# Insights:

Find the Insights for the above 12 Business Questions by doing EDA. this insights will tell us a lot about the dataset.

# Visuals/Charts:

Charts help the manager and business stakeholder in understanding the data in much more efficient way. The following are the Charts i have used for this dataset.

1. subplot churn reason with top 5 and bottom 5.

2. A pie/donut chart for churned and not churned customer.

3. Churn rate by Contract types.

4. Churn rate by internet services.

5. Churn rate by city.

6. Paperless Billing across all customer.

7. payment method distribution across all customer.

---

# Recommendation:

Recommendation is based upon the business questions,insights, and charts. this are the like results of the dataset.

---

# Data Cleaning

first, check the shape of the dataset.

then check the null/missing values in the dataset.

but, since the problem statement of this project is to summarize the dataset for a quick report here we cannot do imputation like replacing the null or missing values with mean, median, mode. which would make the entire data false.

so, instead keep the null values as it is so it we can use this number as a insights.

but, instead check for inconsistency in the dataset like there is one value with small letter and one with capital letter when both values are same values.

check the data types of all the columns.

note- while data cleaning is done on all the columns, but here i am not going to touch all columns. i am going to check only the columns that are used in the business questions, insights, charts.

---

### IBM Telco Customer Churn — Business Questions

Project objective: Summarize the IBM Telco Customer Churn dataset into a concise report that helps managers and business stakeholders understand customer behavior, identify potential business concerns, and make better-informed decisions.

### Part 1: Decision-Driven Business Questions (Q1–Q6)

These questions focus on summarizing important customer and churn patterns that can support management decisions and help identify areas requiring attention.

Q1. What are the churn rates across different cities, and which cities have the highest and lowest churn rates?

* Calculate the churn rate for each city.

* Identify the city with the highest churn rate and the city with the lowest churn rate.

* Consider the total customer count in each city when interpreting the results.

Q2. How does the customer churn rate differ between senior citizens and non-senior citizens?

* Calculate the churn rate separately for senior and non-senior customers.

* Compare the two customer segments.

Q3. What is the average customer tenure in years, and how does the average tenure differ across contract types?

* Calculate the overall average customer tenure.

* Calculate the average tenure for each contract type.

* Convert tenure from months into years for presentation, where appropriate.

Q4. What is the percentage distribution of internet service types within each contract type?

* Identify the different internet service types used by customers under each contract category.

* Calculate the percentage distribution of internet services within each contract type.

Q5. What are the most common reasons for customer churn among customers who have actually churned?

* Consider only customers whose `Churn Value` is equal to 1.

* Identify the most common recorded churn reasons.

* Calculate the customer count and percentage represented by each churn reason.

Q6. What is the overall customer churn and retention percentage, and how do these percentages differ across contract types?

* Calculate the overall percentage of customers who have churned and those who have not churned.

* Calculate the churn and retention percentages separately for each contract type.

* Compare the results across contract categories.

### Part 2: Company/Customer Understanding Business Questions (Q7–Q9)

These questions provide additional information about the company's customer base, preferences, and characteristics. They are intended to improve business understanding and do not necessarily require immediate management action.

Q7. How does the customer churn rate differ across gender categories?

* Calculate the churn rate separately for each gender.

* Compare the results between the gender groups.

Q8. What are the most commonly used payment methods among customers?

* Calculate the customer count for each payment method.

* Identify the most commonly used payment method.

* Calculate the percentage distribution of customers across payment methods.

Q9. How does paperless billing adoption differ across gender and senior-citizen categories?

* Examine paperless billing usage among senior and non-senior customers, separated by gender.

* Calculate the percentage of customers using paperless billing within each gender and senior-citizen combination.

* Identify which customer group has the highest paperless billing adoption rate.

### Part 3: Supporting Insights Business Questions (Q10–Q12)

These questions provide additional analytical depth by examining specific patterns and relationships that can support or expand upon the findings from the decision-driven questions.

Q10. What are the three most common reasons for customer churn, and how are these reasons distributed across different contract types?

* Identify the top three churn reasons among customers who have actually churned.

* Calculate the percentage of all churned customers represented by these three reasons collectively.

* Examine the distribution of contract types within each of the top three churn reasons.

Q11. How are internet service types and contract types distributed across different cities?

* Identify the different internet service types used by customers in each city.

* Examine the contract types associated with those internet service categories across cities.

* Identify any notable differences in customer composition across locations.

Q12. How does average customer tenure differ across cities and contract types?

* Calculate the average customer tenure for each contract type within each city.

* Compare the average tenure across different cities and contract categories.

### A few important calculation definitions

I'd place this small section below your questions in the notebook. It will help prevent misunderstandings when you or an AI assistant revisit the project later.

| Metric                        | Calculation                                                                                          |
| ----------------------------- | ---------------------------------------------------------------------------------------------------- |
| Churn rate                    | Churned customers ÷ Total customers in the relevant group × 100                                      |
| Retention rate                | Non-churned customers ÷ Total customers in the relevant group × 100                                  |
| Paperless billing adoption    | Paperless billing customers ÷ Total customers in the relevant group × 100                            |
| Internet service distribution | Customers using a particular internet service ÷ Total customers in the relevant contract group × 100 |
| Churn reason distribution     | Customers citing a particular reason ÷ Customers with recorded churn reasons × 100                   |

Two final notes:

* Q5 and Q10 intentionally overlap in their subject matter, but their objectives differ. Q5 gives the overall churn-reason distribution, whereas Q10 investigates the top three reasons further by contract type.

* Q11 is an exploratory three-dimensional breakdown. Don't assume that every city/service/contract combination will produce a meaningful finding. Let the actual data determine what deserves presentation.

My recommendation: Use these as your working business questions in Jupyter. Don't change them just because the initial results are unexpected. First perform the analysis, understand the results, and then decide which findings deserve inclusion in your final management report.

