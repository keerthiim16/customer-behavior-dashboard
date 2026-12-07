### Customer Shopping Behavior Analysis & Dashboard

## 📌 Business Overview
A leading retail company aims to gain deeper insights into its customers' shopping behavior to boost revenue, improve customer satisfaction, and drive long-term retention. Management has observed shifting purchasing patterns across demographics, product categories, and sales channels, and wants to uncover how factors like discounts, product reviews, seasonality, and payment preferences influence purchasing decisions and repeat business.

**Core Business Question:**
> *"How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?"*

---

## 📂 Repository Structure
* **`Business Problem Statement.pdf`** — Detailed project scope, business objectives, and analytical deliverables.
* **`customer_behavior_etl.ipynb`** *(Update with your `.ipynb` filename)* — Python script for exploratory data analysis (EDA), data cleaning, feature engineering, and loading data into PostgreSQL.
* **`customer_behavior analysis.sql`** — Structured SQL queries analyzing customer segmentation, loyalty metrics, discount impact, and revenue drivers.
* **`cust_behavior_dashboard.pbix`** — Interactive Power BI dashboard visualizing key consumer trends, demographic breakdowns, and KPIs.

---

## 🛠️ Tech Stack & Tools
* **Data Cleaning & ETL:** Python (`pandas`, `SQLAlchemy`, `psycopg2`)
* **Database & Querying:** PostgreSQL
* **Data Visualization:** Microsoft Power BI

---

## 🔄 End-to-End Workflow

### 1. Data Preparation & Feature Engineering (Python)
Using a dataset of **3,900 customer transactions** across 18 attributes (`customer_shopping_behavior.csv`), the following preprocessing steps were executed:
* **Missing Value Imputation:** Imputed 37 missing values in `review_rating` using category-level median ratings to preserve distribution integrity.
* **Schema Standardization:** Converted all column headers to `snake_case` and standardized `purchase_amount_(usd)` to `purchase_amount`.
* **Feature Engineering:**
  * Created **`age_group`** segments (`Young Adult`, `Adult`, `Middle Aged`, `Senior`) using quantile-based discretization (`pd.qcut`).
  * Mapped categorical purchase intervals (`Weekly`, `Fortnightly`, `Quarterly`, `Annually`, etc.) into a numerical **`purchase_frequency_days`** column for quantitative analysis.
* **Redundancy Removal:** Verified 100% alignment between `discount_applied` and `promo_code_used`, dropping the redundant `promo_code_used` column.
* **Database Integration:** Automated table creation and data loading into a PostgreSQL database (`customer_behavior`) via `SQLAlchemy`.

### 2. Exploratory & Business Analysis (SQL)
Queried the structured `customer` table in PostgreSQL to evaluate:
* Revenue contribution and average spend across customer demographics (`age_group`, `gender`, `location`).
* Purchase behavior differences between subscribed vs. non-subscribed customers.
* Impact of discounts and shipping preferences (`Free Shipping`, `Express`, `Next Day Air`) on order value and repeat purchases.
* Top-performing product categories (`Clothing`, `Footwear`, etc.) and seasonal demand shifts.

### 3. Interactive Visualization (Power BI)
Developed an interactive Power BI report (`cust_behavior_dashboard.pbix`) enabling stakeholders to dynamically filter by season, category, age group, and subscription status to identify actionable marketing and product opportunities.

---

## 🚀 How to Run This Project
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/keerthiim16/customer-behavior-dashboard.git](https://github.com/keerthiim16/customer-behavior-dashboard.git)
