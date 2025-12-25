📊 MBA Tech Data Analysis & Dashboard Project
📌 Project Overview

This project focuses on end-to-end data analysis and visualization of MBA Tech marketing, application, and enrollment data. The goal is to transform raw, scattered datasets into meaningful insights that support data-driven decision-making, improve ROI, reduce CPI, and optimize the conversion funnel.

The project involves data cleaning, exploratory data analysis (EDA), dashboard creation, funnel analysis, and predictive modeling, using real-world-style datasets related to marketing campaigns, leads, applications, tests, and enrollments.

👥 Team Members

Manohar

Rashmi

Arpita

Roshan Paul

🎯 Objectives

The core objectives across all datasets are:

📈 ROI (Return on Investment) Analysis

💰 CPI (Cost per Interaction) Evaluation

🔄 Conversion Funnel Analysis

📊 Campaign and platform performance comparison

🔍 Identification of growth opportunities

🤖 Predictive lead generation modeling

🧠 Project Workflow
1. Data Understanding

Studied structure, schema, and purpose of each dataset

Identified key identifiers such as:

ad_id

campaign_id

candidate_id

email

2. Data Cleaning & Processing

Removed duplicate and irrelevant rows

Dropped columns with excessive missing values

Standardized:

Dates

States

Lead stages

Email & phone formats

Handled missing values

Renamed columns for consistency

3. Data Integration

Merged multiple datasets:

Leads

Campaigns

Applications

Tests

Tokens

into a unified analytical structure for dashboarding and funnel analysis.

📂 Datasets Used
1️⃣ Performance Marketing Leads Dataset

Raw: 20,065 rows × 44 columns

After cleaning: 2,123 rows × 13 columns

Focus: campaign performance, demographics, lead generation

2️⃣ Campaign Dataset

6,178 records (Facebook, LinkedIn, Google Ads)

Time range: Sep 2024 – Jan 2025

Focus:

Spend efficiency

Platform performance

Weekly & monthly trends

3️⃣ Application Dataset

Raw: 216 rows × 56 columns

Final: 87 rows × 12 columns

Tracks:

Applications

Payments

Token status

State-wise and monthly trends

4️⃣ Test Dataset

Raw: 177 rows × 47 columns

Final: 85 rows × 9 columns

Standardized:

Email

Phone

Lead stage

Token status

5️⃣ Token Dataset

Tracks:

Enrollment status

Agent performance

Conversion funnel

Monthly trends

📊 Dashboards Built (Power BI)
🔹 Performance Marketing Dashboard

Total leads

Unique campaigns

Cities reached

Platform-wise lead distribution

CPI trends

Monthly lead generation

🔹 Campaign Overview Dashboard

Total spend

Total leads

Average CPC

Weekly performance trends

Platform effectiveness

Creative-level performance

🔹 Application Dashboard

Total applications

Paid vs unpaid leads

Token status

State-wise distribution

Monthly trends

🔹 Test Performance Dashboard

Average score

Top scorers

Duplicate attempts

Candidate-wise performance

🔹 Token & Enrollment Dashboard

Enrolled vs non-enrolled

Enrollment rate

Agent-wise performance

Conversion funnel

Monthly enrollment trends

🔹 Main MBA Dashboard

Provides a consolidated view of:

Total spend

Total leads

Average CPI

ROI

Platform contribution

Conversion funnel

🔄 Conversion Funnel Analysis

Typical funnel stages analyzed:

Leads Generated

Tokens Issued

Tests Completed

Applications Submitted

Enrollments

📉 Key Observation:

Strong performance from Tokens → Applications

Weakest stage: Tests → Applications

Overall funnel efficiency ≈ 41.5%


📌 Key Insights

💰 Total Spend: ₹7.22M

📉 Average CPI: 263.18

📊 ROI: 0.40

📉 CPI shows month-on-month improvement

📣 Facebook contributes:

~₹5M spend

~89% of total leads

LinkedIn contributes ~9%

Google Ads contribution is minimal

Funnel drop-off is highest at Tests → Applications

✅ Recommendations

Invest more in high-ROI & referral channels

Improve audience segmentation to reduce CPI

Strengthen engagement between registration → session stage
(reminders, onboarding content)

Improve ad creativity and targeting strategy

Expand predictive modeling for smarter campaign planning

🛠 Tools & Technologies

Python (Pandas, NumPy, Scikit-learn)

Power BI

Data Cleaning & EDA

Random Forest Regression

Data Visualization

Dashboard Design

📌 Key Takeaways

Clear KPI-driven evaluation improves decision-making

Funnel analysis highlights optimization opportunities

Predictive modeling enables smarter budget planning

Integrated dashboards offer a single source of truth

📎 Future Enhancements

Deploy prediction model as a web app

Add real-time campaign monitoring

Automate ETL pipelines

Introduce A/B testing insights

Add churn & lifetime value modeling
