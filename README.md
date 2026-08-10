
# Churn Analysis and Customer Intelligence
 
A data analytics project focused on identifying, understanding, and reducing customer churn for a subscription-based (OTT/streaming-style) business, using a multi-table relational dataset covering customer demographics, subscriptions, and support interactions.
 
---
 
## 📌 Business Challenge
 
In a hyper-competitive subscription landscape (e.g. Netflix, Hotstar, Prime), retention is critical to survival. This project takes on the role of a Data Analyst tasked with identifying high-risk subscribers using a multi-dimensional dataset spanning:
 
- Customer demographics
- Subscription tiers
- Support escalations
The goal isn't just a coding exercise — it's a business solution. The methodology here generalizes to E-commerce, SaaS, Fintech, and Adtech industries as well.
 
---
 
## 🛠️ Core Tech Stack
 
| Category | Tools |
|---|---|
| SQL & Python Integration | `sqlite3`, `pandas` |
| Data Processing | `numpy`, `pandas` |
| Visualization | `matplotlib`, `seaborn` |
| Database | SQLite |
 
---
 
## 🗺️ Project Roadmap
 
1. **Connect** SQL database to Python — `pandas` & `sqlite3`
2. **Import** data using SQL queries in Python — `pandas` & `sqlite3`
3. **Clean** the data — `numpy` & `pandas`
   - Fix data types, rename columns, select specific columns, run QC checks, handle missing/null values
4. **Engineer Features** — `numpy` & `pandas`
   - Create new calculated columns, transform data, apply filters
5. **Analyze** the data — `numpy` & `pandas`
   - EDA: aggregation, group by, pivot tables
6. **Visualize** — `matplotlib` & `seaborn`
7. **Report Insights** — key insights, next steps, and business impact
---
 
## 📖 What Is Churn Analysis?
 
Churn analysis is the process of figuring out **why customers stop doing business with you**. It boils down to three core questions:
 
- **Who**: Which customers left, or are likely to leave?
- **Why**: What behavior patterns preceded their departure?
- **When**: Where's the "danger zone" — the point at which a user is most likely to leave?
### Churn Definitions by Industry
 
| Business Type | Churn Definition |
|---|---|
| SaaS | Subscription canceled |
| E-commerce | No purchase in 90 days |
| Adtech | Not using service/app for 90–120 days |
| Streaming | Membership inactive |
| Telecom | Account terminated |
| Banking | No transactions for X months |
 
---
 
## 🗄️ Database Schema
 
**Database:** `customer_churn`
 
### `db_customer`
| Column |
|---|
| customerid |
| name |
| country |
| state |
| gender |
| dob |
| interests |
| pincode |
 
### `db_subscription`
| Column |
|---|
| customerid |
| subscription_start_date |
| subscription_type |
| renewal_date |
| plan_type |
| contract_type |
| cancellation_date |
| cancellation_reason |
| monthly_charges |
| cltv |
| churn_score |
 
### `db_support`
| Column |
|---|
| customerid |
| complaint_date |
| escalations |
| csat_score |
| col_1 |
| comment |
 
All three tables are joined on `customerid`.
 
---
 
## 📊 Calculated Metrics (KPIs)
 
| KPI | Formula |
|---|---|
| Churn Rate | churned customers / total customers |
| Churn by Plan Type | churn rate `GROUP BY` plan_type (Basic/Standard/Premium) |
| Churn by State | churn rate `GROUP BY` country, state |
| Retention Rate | 1 − churn rate |
| ARPU | SUM(monthly_charges) / COUNT(active customerid) |
| Average Customer Tenure | AVG(DATEDIFF(cancellation_date OR NOW(), subscription_start_date)) |
| Revenue at Risk | SUM(monthly_charges) WHERE churn_score > 70 |
| Escalation Rate | SUM(escalations) / COUNT(complaints) × 100 |
| Avg Complaints per Customer | COUNT(complaints) / COUNT(DISTINCT customerid) |
| Escalations → Churn Correlation | churn rate WHERE escalations ≥ 1 vs. 0 |
 
---
 
## 💡 Example Insights (from analysis)
 
- **Churn Rate:** 28.6% | **Retention Rate:** 71.4%
- Most churn comes from the **Basic** subscription plan — limited major revenue impact
- Churn peaked in a specific month, concentrated in one region
- **Average Tenure:** ~1,451 days | **ARPU:** ~₹18.8
- **Revenue Loss from Churn:** ~18% of total revenue, with significant CLTV erosion
- **Monthly vs. Annual Contract Churn:** monthly-contract churn was roughly 6–7x higher than annual-contract churn
### ✅ Example Action Items
 
- Investigate regional churn spikes — pricing changes, complaints, or technical issues?
- Check whether plan pricing changed recently around the churn spike period
- Monitor competitor activity for signs of customer switching
- Prioritize customers in **High** and **Medium** churn-risk tiers by lifetime value; proactively reach out via email, SMS, and calls to resolve their issues
---
 
## 🎯 Project Outcomes / Skills Demonstrated
 
**Churn & Revenue Impact Analysis**
> Built an end-to-end churn analytics pipeline for a subscription dataset (20+ KPIs), quantifying overall churn rate, MRR leakage, and CLTV erosion attributable to high-risk cohorts, and translating findings into a contract-migration retention strategy.
 
**Risk Scoring & Segmentation**
> Developed a multi-dimensional churn risk scoring model synthesizing subscription tenure, plan type, and support escalation signals across relational tables, segmenting the customer base into risk tiers and exposing lifetime-value gaps between churned and retained cohorts.
 
**Support Intelligence & Cancellation Analysis**
> Performed cross-functional support-churn correlation analysis by joining complaint, escalation, and CSAT data with subscription records, decomposing cancellation drivers into competitor switching, pricing sensitivity, and content dissatisfaction, and turning findings into a prioritized product and pricing roadmap.
 
---
 
## 🌐 Applicability
 
This framework generalizes beyond OTT/streaming to any subscription or repeat-purchase business model, including:
 
- E-commerce
- SaaS
- Fintech
- Adtech
- Telecom
- Banking
 
