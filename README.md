# 🧾 UAE Real Estate Market Analysis

---

## 📌 Table of Contents
- <a href="#project-overview">Project Overview</a>
- <a href="#business-objectives">Business Objectives</a>
- <a href="#dataset-overview">Dataset Overview</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#data-preparation--exploratory-analysis">Data Preparation & Exploratory Analysis</a>
- <a href="#dashboard-structure--key-pages">Dashboard Structure & Key Pages</a>
- <a href="#key-business-questions-answered">Key Business Questions Answered</a>
- <a href="#key-insights">Key Insights</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#data-quality--assumptions">Data Quality & Assumptions</a>
- <a href="#author--contact">Author & Contact</a>

---
Project Overview
<a id="project-overview"></a>
+ This project analyzes UAE real estate transactions to understand market trends, pricing drivers, location performance, and rental dynamics.
+ The objective is to demonstrate end-to-end data analysis capability — from data preparation and validation to business-focused insights and interactive dashboards using Power BI.
+ This project is designed for business stakeholders, analysts, and decision-makers seeking high-level market intelligence rather than transactional-level reporting.
  
---
Business Objectives
<a id="business-objectives"></a>
+ Understand overall UAE real estate market activity and growth
+ Identify key factors influencing property pricing
+ Analyze location-level demand and pricing patterns
+ Provide rental market context without conflating rental and sale pricing dynamics
+ Maintain transparency around data quality limitations
---
Dataset Overview
<a id="dataset-overview"></a>
+ Source: Dubai Land Department – Open Data
+ Original Records: ~1.55 million transactions
+ Time Period: Historical transaction data spanning multiple years

Key Fields
+ Transaction ID
+ Transaction Type (Sale / Rent)
+ Price per Sqm
+ Property Type & Usage
+ Area Name
+ Building Name (partial)
+ Project Name (partial)

⚠️ Sampling Note
+ Due to GitHub file size limitations, this repository uses a representative sampled dataset (~5% of the original data).
  - The sample preserves original distributions across year, property type, and geography
  - All analysis logic, KPIs, and dashboards are fully scalable
  - Results were validated on the complete dataset locally
    
---
Project Structure
<a id="project-structure"></a>

```
UAE-Real-Estate-Market-Analysis/
│
├── database/
│   └── uae_real_estate.db
│
├── notebooks/
│   ├── 1_Data_Cleaning.ipynb
│   └── 2_EDA.ipynb
│
├── powerbi/
│   └── uae_real_estate_analysis.pbix
│
├── images/
│   ├── market_overview.png
│   ├── pricing_intelligence.png
│   ├── location_analytics.png
│   ├── rent_market_overview.png
│   └── data_quality_overview.png
│
├── README.md
└── requirements.txt
```
---
Tools & Technologies
<a id="tools--technologies"></a>
- Power BI – Data modeling and dashboard development
- SQL (SQLite via ODBC) – Data storage and querying
- Python – Data cleaning, validation, and feature engineering

---
Data Preparation & Exploratory Analysis
<a id="data-preparation--exploratory-analysis"></a>
+ Data Cleaning & Validation
  + Removed Arabic-language and non-business-aligned columns to reduce analytical noise
  + Standardized column names and string values (trimmed spaces, normalized casing)
  + Converted instance_date to datetime for accurate time-series analysis
  + Applied business-driven null treatment by categorizing mandatory vs optional fields
  + Performed sanity checks on property area (10–5000 sqm)
  + Capped extreme price_per_sqm values using the IQR method
  + Created data quality flags to track:
    - Missing building information
    - Missing project information
    - Invalid rent records
      
+ Feature Engineering
  + Derived time-based features:
    - transaction_year
    - transaction_month
    - transaction_quarter
  + Created price_per_sqm for standardized price comparison
  + Introduced transaction_category to correctly separate sale and rent pricing logic

+ Sample Creation
  + Created a representative sample using stratified grouping on:
    - transaction_year
    - property_type_en
  + Stored the cleaned sample as cleaned_uae_real_estate in uae_real_estate.db

+ Exploratory Data Analysis (Python & SQL)
  + Analyzed transaction trends over time to understand market growth patterns
  + Evaluated sales vs rent transaction distribution
  + Assessed price and price-per-sqm distributions for skewness and outliers
  + Identified premium property types, unit configurations, and high-demand locations
  + Measured data completeness at building and project levels
  + Re-validated all key insights using SQL to ensure cross-tool consistency
---
Dashboard Structure & Key Pages
  - The Power BI dashboard is organized into five focused pages, each answering a specific business question.
<a id="dashboard-structure--key-pages"></a>

1️⃣ Market Overview
- Purpose: Provide a high-level snapshot of the UAE real estate market.
- Key Elements:
   - Total transactions, total sales value, average price per sqm
   - Market activity trend over time
   - Transaction split by sale and rent
   - Property type distribution

![Market Overview](images/market_overview.png)

2️⃣ Pricing Intelligence
- Purpose: Identify key drivers of sale prices.
- Key Elements:
  - Price per sqm distribution (sales only)
  - Pricing comparison by property type
  - Impact of unit configuration and property usage on pricing

![Pricing Intelligence](images/pricing_intelligence.png)

3️⃣ Location Analytics (High Impact)
- Purpose: Evaluate demand and pricing at the location level.
- Key Elements:
  - Top areas by transaction volume
  - Top areas by average price per sqm
  - Demand vs pricing scatter analysis to identify prime investment zones

![Location Analytics](images/location_analytics.png)

4️⃣ Rent Market Overview (Supporting Analysis)
- Purpose: Provide rental market context without over-emphasis.
- Key Elements:
  - Average rent per sqm
  - Top rental areas
  - Rental transaction trends over time

![Rent Market Overview](images/rent_market_overview.png)

5️⃣ Data Quality Overview (Differentiator)
- Purpose: Ensure transparency and analytical credibility.
- Key Elements:
  - Percentage of missing building information
  - Percentage of missing project information
  - Narrative explanation of data quality impact

![Data Quality Overview](images/data_quality_overview.png)

---
Key Business Questions Answered
<a id="key-business-questions-answered"></a>
- What is the overall size and trend of the UAE real estate market?
- How has transaction activity evolved over time?
- What factors drive property pricing in the UAE?
- Which locations show the highest demand and premium pricing?
- How do rental trends compare with sale transactions?
- What data quality limitations should decision-makers be aware of?

---
Key Insights
<a id="key-insights"></a>
- The UAE real estate market shows strong growth in transaction activity, especially in recent years
- Sale transactions dominate market activity, while rentals form a smaller share
- Property pricing is strongly influenced by property type, unit configuration, and usage
- Location plays a critical role — certain areas combine high demand with premium pricing
- Rental trends provide useful context but should not be mixed with sale-price analysis
- Approximately 28–29% of records lack building or project-level detail, requiring caution for highly granular insights

---
Final Recommendations
<a id="final-recommendations"></a>
- Focus investment analysis on locations with both high demand and high average prices
- Rely on aggregated insights (area, property type, usage) where granular data is incomplete
- Treat rental metrics as complementary indicators, not substitutes for sale-price analysis
- Improve future analytical depth by prioritizing better capture of building and project metadata

---
Data Quality & Assumptions
<a id="data-quality--assumptions"></a>
- Transactions with missing building or project names were retained to preserve market coverage
- Analysis emphasizes aggregated insights to mitigate data completeness limitations
- All KPIs reflect valid, analyzable transactions within the Power BI model

---
Author & Contact
<a id="author--contact"></a>
- Rahul Patel
- Data Analyst
- 📧 Email: rahul.patel0890@gmail.com
- 🔗 LinkedIn: https://www.linkedin.com/in/rahul-patel-analyst/

---
This project demonstrates a scalable, transparent, and business-focused approach to real estate market analysis using modern analytics tools.
