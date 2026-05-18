# 🎵 Music Streaming Analytics Dashboard
### Power BI | DAX | Data Analytics | Onyx Data #dataDNA Challenge

---

## 📌 Project Overview

This project is a submission for the **Onyx Data #dataDNA Challenge** — a competitive data analytics challenge where participants analyse real-world datasets and deliver professional analytical reports.

**Role:** Lead Data Analyst — Music Streaming Platform  
**Tool:** Microsoft Power BI  
**Dataset Scope:** 2021–2024 (48 months)  
**Domain:** Music Streaming Analytics  

---

## 🎯 Objective

Analyse 4 years of operational data from a mid-size music streaming platform to:
- Uncover patterns in listening behaviour, subscription lifecycle, and content performance
- Identify revenue growth and churn mitigation opportunities
- Detect suspicious or anomalous activity
- Deliver actionable recommendations to stakeholders

---

## 📊 Dataset Overview

| Table | Type | Rows |
|---|---|---|
| fact_listening_session | Fact | ~224,000 |
| fact_subscription_event | Fact | ~3,640 |
| dim_user | Dimension | 961 |
| dim_track | Dimension | 774 |
| dim_artist | Dimension | 448 |
| dim_genre | Dimension | 10 |
| dim_device | Dimension | 366 |
| dim_playlist | Dimension | 767 |
| dim_country | Dimension | 10 |
| dim_date | Dimension | 1,461 |
| dim_subscription_plan | Dimension | 3 |
| bridge_playlist_track | Bridge | 21,192 |

---

## 📁 Dashboard Structure — 7 Pages

### Page 1 — Executive Summary
- Headline KPIs: Total Revenue, Sessions, Churn Rate, ARPU
- Session Growth Trend 2021–2024
- Sessions by Subscription Tier
- User Distribution by Tier
- Dynamic Key Findings + Top 3 Recommendations

### Page 2 — Revenue & MRR Health
- MRR Waterfall: Expansion vs Contraction
- ARPU by Country
- Monthly Revenue Trend by Tier
- Revenue by Tier
- Dynamic Revenue Insights

### Page 3 — Subscription Lifecycle & Churn Analysis
- Upgrade Conversion Funnel (961 → 783, 81.5%)
- Subscription Lifecycle Trends 2021–2024
- Churn by Country
- Skip Rate by Subscription Tier (pre-churn signal)
- Dynamic Churn Insights

### Page 4 — Listening Behaviour & Engagement
- Sessions by Device Type
- Avg Listen Duration by Tier
- Skip Rate by Age Group
- Sessions by Day of Week
- Fraud vs Normal — Avg Listen Comparison
- Dynamic Engagement Insights with Fraud Signal

### Page 5 — Content & Catalogue Performance
- Top 10 Tracks by Sessions
- Genre by Country (stacked bar — cross-dimensional)
- Sessions by Genre (Treemap)
- Algo vs Organic Performance Comparison
- Top 10 Artists by Sessions
- Dynamic Content Insights with Genre Overindex

### Page 6 — Geography & User Segments
- Sessions by Country (France leading)
- ARPU by Country Map
- Sessions by Age Group
- ARPU by Country Detailed Bar
- Dynamic Geo Insights with Market Highlights

### Page 7 — Fraud Detection & Risk Analysis
- Fraud vs Normal — Avg Listen (73.5s vs 136.6s)
- Fraud vs Normal — Skip Rate (9.1% vs 22%)
- Fraud Sessions by Country
- Fraud Sessions Trend 2021–2024
- Fraud User % by Subscription Tier
- Dynamic Fraud Alert Insights

---

## 🔑 Key Findings

| # | Finding | Impact |
|---|---|---|
| 1 | **19x session growth** — 6K (2021) to 119K (2024) | Platform scaling rapidly |
| 2 | **50% of users flagged as fraud** generating 70% of sessions | Critical bot-like behaviour detected |
| 3 | **Pre-churn signal** — Skip rate rises 2.4pp in 30 days before churn | Leading indicator identified |
| 4 | **France leads** — Highest ARPU ($1.24) AND most sessions (32K) | Priority expansion market |
| 5 | **60+ age group** dominates with 96K sessions | Unexpected demographic insight |
| 6 | **81.5% conversion rate** — Free to paid | Strong funnel performance |
| 7 | **Fraud users listen 46% less** (73.5s vs 136.6s) | Bot-like streaming confirmed |

---

## ✅ Top 3 Recommendations

1. **Investigate 482 fraud users** showing bot-like behaviour (73.5s avg listen) — est. $34,666 revenue at risk
2. **Target free users with 92+ sessions** for upgrade prompts — 91.5% conversion rate = est. +$780 additional MRR
3. **Prioritise France expansion** — highest ARPU at $1.24 (+39% above platform avg) — prime market for Family plan push

---

## 🛠 Technical Details

### Tools Used
- **Microsoft Power BI Desktop**
- **DAX** (Data Analysis Expressions)
- **Power Query** (M Language)

### DAX Measures Built (35+)
- Base measures: Total Sessions, Total Revenue, Skip Rate, Avg Listen Duration
- Business metrics: ARPU, Churn Rate, Conversion Rate, Net MRR Change
- Subscription: Upgrade MRR, Churn MRR, Downgrade Events, Signup Events
- Engagement: Discovery Rate, Algo Track Share, Engagement Score
- Fraud: Fraud User %, Fraud Session %, Fraud Avg Listen, Normal Avg Listen
- Dynamic text: Key Findings Text, Recommendations Text, Geo Insight Text, Content Insight Text, Fraud Insight Text
- Advanced: Genre Overindex, Heavy Free User Conversion Rate, Best/Lowest ARPU Country

### Data Model
- Star schema with 2 fact tables and 9 dimension tables
- 16 relationships configured in Power BI Model view
- dim_date marked as Date Table for time intelligence

---

## 📈 Dashboard Highlights

- **Dynamic Key Findings** on every page — all text updates automatically with slicer selections
- **Conditional recommendations** — change based on current filter context
- **Fraud detection page** with bot-like behaviour analysis
- **Cross-dimensional analysis** — Genre × Country overindex
- **Pre-churn signal** identification using skip rate as leading indicator
- **Interactive slicers** — Year, Country, Tier across all pages

---

## 🏆 Competition Details

**Challenge:** Onyx Data #dataDNA Challenge  
**Platform:** Onyx Data (onyxdata.co.uk)  
**Hashtags:** #dataDNA #PowerBI #DataAnalytics #OnyxData  

---

## 👩‍💻 About the Author

**Manjiri Gajmal**  
Freelance Data Scientist & Analytics Consultant — Mumbai, India  

Specialising in Power BI, Python, SQL, Machine Learning, and NLP.  
Experienced in delivering end-to-end analytics solutions across healthcare, HR, retail, and operations.

📧 careermanjiri@gmail.com  
🔗 [LinkedIn](https://linkedin.com)  
🐙 [GitHub](https://github.com)  
🌐 [Portfolio](https://portfolio.com)  

---

## 📄 License

This project is submitted as part of the Onyx Data #dataDNA Challenge.  
Dataset provided by Onyx Data for competition purposes only.

---

*Built with ❤️ and lots of DAX by Manjiri Gajmal*
