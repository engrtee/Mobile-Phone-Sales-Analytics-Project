# 📱 Mobile Phone Sales Analytics
### A Data Analytics Project — Python · SQL · Power BI

---

> **This is a guided project brief.** Every phase includes a business context, questions to guide your thinking, and instructions on how to build it. Read each section fully before you start writing any code.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Phase 1 — Data Discovery & Business Understanding](#phase-1--data-discovery--business-understanding)
- [Phase 2 — Data Cleaning & Preparation](#phase-2--data-cleaning--preparation)
- [Phase 3 — Data Modelling & Metric Computation](#phase-3--data-modelling--metric-computation)
- [Phase 4 — Dashboard Design & Visualisation](#phase-4--dashboard-design--visualisation)
- [Phase 5 — Documentation & Presentation](#phase-5--documentation--presentation)
- [Timeline](#timeline)
- [A Final Note](#a-final-note)

---

## Project Overview

Every retail business — from a single phone shop on Lagos Island to a regional distributor supplying across West Africa — faces the same fundamental commercial question: **where is our revenue coming from, and are we growing?**

Sales data is one of the richest sources of business intelligence available to any organisation. It tells you which products are performing, which markets are growing, which customer segments are most valuable, and where the business is leaving money on the table. Yet in most small-to-mid-sized retail operations, this data sits in spreadsheets or point-of-sale systems and is never properly analysed. Decisions get made on instinct rather than evidence.

In larger organisations — mobile network operators, phone distributors, electronics retail chains — commercial analytics teams exist specifically to turn raw transaction data into decisions. They answer questions like:

- Which brands and models are driving the most revenue this quarter?
- Are sales trending up or down, and why?
- What is the average transaction value, and how has it changed over time?
- Which payment methods do customers prefer, and does that differ by product tier?
- Which customer segments buy the most, and what do they buy?

This project puts you in the role of a commercial data analyst at a mobile phone retail company. You have been handed a dataset of sales transactions and asked to build a pipeline that produces a management dashboard. That pipeline — from raw transaction data to a clean, decision-ready report — is exactly what you will build here.

By the end of this project, you will have built a solution that mirrors how sales analytics teams in retail organisations operate. Every phase maps to a real workflow that exists inside a commercial business.

**Dataset:** Mobile Sales Dataset
👉 https://www.kaggle.com/datasets/waqi786/mobile-sales-dataset

---

## Dataset

**Mobile Sales Dataset — waqi786 on Kaggle**
📥 [Download from Kaggle](https://www.kaggle.com/datasets/waqi786/mobile-sales-dataset)

> You will need a free Kaggle account to download it. Once downloaded, place the raw file in `data/raw/` and do not modify it. The raw file is your source of truth — treat it like a live export from a point-of-sale system.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| **Python** (`pandas`, `sqlite3`) | Data ingestion, cleaning, transformation, feature engineering |
| **SQL** (SQLite) | Data storage, schema design, aggregations and metric computation |
| **Power BI** | Sales dashboard design and visualisation |

---

## Project Structure

```
mobile-sales-analytics/
├── data/
│   ├── raw/                        ← Original download. Never modify this.
│   └── processed/                  ← Cleaned outputs from Python scripts
├── scripts/
│   ├── clean_data.py               ← Phase 2: cleaning and transformation
│   ├── load_to_sql.py              ← Phase 3: database setup and data loading
│   └── queries.sql                 ← Phase 3: metric queries
├── exports/                        ← CSVs exported from SQL, fed into Power BI
├── dashboard/
│   └── mobile_sales_dashboard.pbix ← Phase 4: Power BI dashboard file
├── findings_summary.md             ← Phase 5: key findings and recommendation
└── README.md
```

> Build this folder structure before you start. Organising your work upfront is a professional habit — it also makes your project reproducible and reviewable by others.

---

## Phase 1 — Data Discovery & Business Understanding
**Duration: Week 1 | Tool: Excel or any CSV viewer**

### Business Context

Before any analyst writes a single line of code, they must understand the data they are working with. In commercial environments, this phase is called *data discovery* or *data profiling*. It involves understanding what each field represents, how transactions are recorded, and whether the data is reliable enough to build decisions on.

Sales datasets carry their own set of quirks. Transactions may be duplicated. Dates may be inconsistent. Product names may be spelled differently across records. Refunds or returns may or may not be included. None of this is visible until you sit down and look at the data carefully.

In this project, the dataset is your source system — treat it like a transactional export from a point-of-sale system. Your job in this phase is not to build anything. It is to understand what you are working with before you build anything.

### Questions to Guide Your Thinking

Open the dataset in Excel and work through these questions before touching Python:

- What does each row represent? Is it one row per transaction, per unit sold, or per product line?
- What is the date range of the data? Is it continuous, or are there gaps in certain months?
- What fields does the dataset contain? Group them mentally: which fields are about the product, which are about the customer, and which are about the transaction itself?
- How is revenue captured — is there a single revenue column, or do you need to calculate it from price and quantity?
- Are there any categorical fields — like brand, model, or payment method — that have inconsistent values? For example, is "Samsung" sometimes written as "SAMSUNG" or "samsung"?
- Who is the likely audience for this dashboard — a Sales Manager, a CFO, a Marketing team? What questions would each of them want answered first?
- If you had to pick the five most important columns for a sales performance dashboard, which would they be and why?

### How to Build This Phase

Open the raw CSV in Excel. Do not sort, filter, or modify anything — you are observing, not editing.

Scroll through every column and write a plain-English description of what it contains. Do not rely on the column name alone — look at the actual values. A column called `price` could mean unit price, total price, or recommended retail price. Only the values will tell you which.

Look at the `brand` and `model` columns carefully. Are they clean and consistent, or are there spelling variations you will need to standardise? This matters — if "iPhone 14" and "iphone14" are treated as separate values, your analysis will undercount Apple.

Look at your date column. Is it stored as an actual date, or as a string like `"2023-04-15"`? How Python handles this depends entirely on how it is stored, and getting it wrong will break every trend analysis downstream.

Write a short **Data Overview note** — no more than one page — covering: what the dataset contains, the time period it spans, the key columns you will use, and any data quality issues you already spotted. This document is the foundation for every decision you make in the phases that follow.

### ✅ Milestone

You can explain, without referring to notes, what the dataset contains, what each key column represents, and what data quality issues you expect to encounter. You have a written Data Overview document.

---

## Phase 2 — Data Cleaning & Preparation
**Duration: Week 2 | Tool: Python**

### Business Context

Raw transactional data is almost never analysis-ready. Values are inconsistent. Dates are formatted incorrectly. Key fields have nulls. Calculated fields that should exist — like total revenue per transaction — are absent. Before any metric can be computed reliably, the data must be cleaned and shaped.

This phase is called *data wrangling* or *ETL preparation* (Extract, Transform, Load). In production environments, this runs automatically on a schedule — new transaction data flows in, gets cleaned, and lands in the database without any human involvement. You are building it manually so you understand every decision being made.

Every cleaning decision is a business decision. Dropping a row means that transaction will not appear in any metric. Filling a null with a default means you are making an assumption about what the missing value represents. Standardising a category name means you are deciding that two different spellings refer to the same thing. None of these decisions should be made carelessly — and all of them should be documented as comments in your code.

### Questions to Guide Your Thinking

- Which columns are needed for a sales analytics dashboard? Which can be dropped entirely without affecting the output?
- Where there are missing values in fields you need, what is the right approach for each — drop the row, fill with a default, or flag it as unknown? What does each choice cost you analytically?
- If the brand column has inconsistent capitalisation, how will you standardise it? What Python method handles this cleanly?
- If revenue is not a column in the raw dataset, how will you calculate it? Write the formula in plain English before you write it in code.
- Date columns need to be in a proper `datetime` format for trend analysis to work. How will you convert them, and what happens when Python encounters a date it cannot parse?
- After cleaning, how will you verify the output is correct? What spot checks will confirm the cleaning worked as intended?

### How to Build This Phase

Write a **Python script** — not a Jupyter notebook. Notebooks are good for exploration but scripts are what get deployed. Structure your script clearly: imports → load data → select columns → fix data types → standardise categories → handle nulls → create derived columns → export.

Use `pandas`. Load the CSV with `pd.read_csv()`. Before doing anything else, run `.info()`, `.describe()`, and `.value_counts()` on your key categorical columns. Read the output — this is your data quality baseline.

Define a `COLUMNS_TO_KEEP` list at the top of the script and filter down to only those columns early. This keeps your script fast and your intent explicit.

For any categorical column with inconsistent casing or spacing, apply `.str.strip().str.title()` to standardise. Do this before any grouping or filtering — a single inconsistent value will silently skew your aggregations.

Create the following derived columns that do not exist in the raw data but are needed for analysis:

- `revenue` — total transaction value (unit price × quantity, if not already present)
- `month` — extracted from the transaction date, for monthly trend analysis
- `year` — extracted from the transaction date
- `price_tier` — a category that groups products by price range (e.g. Budget / Mid-Range / Premium / Flagship). You define the thresholds based on what you see in the data. Write the business logic as a comment before writing the code.

Export your cleaned dataset as a new CSV into `data/processed/`. **Never overwrite the raw file.** In real systems, raw data is sacred — it is your audit trail.

Add a comment block at the top of your script describing what it does, what input it expects, and what it produces. This is standard professional practice.

### ✅ Milestone

A clean, exported CSV exists with correct data types, no nulls in critical columns, consistent category values, and all derived columns populated. You can explain every transformation in the script — including why you made each decision.

---

## Phase 3 — Data Modelling & Metric Computation
**Duration: Week 3 | Tool: SQL (SQLite)**

### Business Context

Clean data needs a home. In real organisations, transformed data lives in a database — not in flat files on a shared drive. A database makes data queryable, consistent, and shareable across systems and teams. It also forces you to define structure upfront: what columns exist, what types they are, how the data is organised.

In this phase you will design a simple schema and load your cleaned data into it. Then you will write SQL queries to compute the sales metrics that the Power BI dashboard will display.

Metrics are not just numbers — they are business definitions. "Total Revenue" sounds simple, but you need to decide: does it include all transaction types? Is it measured in units or in value? If two teams calculate it differently and arrive at different numbers, the business has a credibility problem. Your SQL queries fix that — they are the single source of truth for every number on the dashboard.

### Questions to Guide Your Thinking

- What does your database schema look like? Is one table sufficient, or would separating transactions, products, and customers into different tables make the structure cleaner?
- How do you define total revenue? Is it the sum of all values in a column, or do you need to apply conditions first?
- If a business user asks "which brand generated the most revenue this year?", what SQL would you write? What if they asked the same question by unit volume instead of revenue value?
- Month-over-month growth is a standard commercial metric. How would you calculate it in SQL? What does a negative value mean, and how would you surface that on a dashboard?
- Average transaction value tells you how much a typical customer spends per visit. How would you calculate this, and what would it mean for the business if it was declining?
- How should you structure your queries so that Power BI can consume each one as a focused, clean input?

### How to Build This Phase

Use Python's built-in `sqlite3` library to create a local database. Write a `load_to_sql.py` script that creates the database, defines the table schema explicitly with column names and data types, and loads the cleaned CSV using `.to_sql()`.

Run this script **once** to set up the database. In real systems, data loading and querying are separate processes — do not mix them.

Write a `queries.sql` file with individual, clearly labelled queries. Every query should have a comment above it stating what business question it answers and what the output represents.

Build queries to answer the following business questions — you decide exactly how to calculate each one:

- What is the total revenue and total number of units sold across the full dataset?
- Which brands generate the most revenue? How do they rank?
- Which models are the top sellers by units sold? By revenue?
- How does monthly revenue trend over the time period covered by the dataset?
- How does revenue break down by price tier (Budget / Mid-Range / Premium / Flagship)?
- Which payment methods are most commonly used, and do preferences differ by price tier?
- Which customer segment — by age group or gender — drives the most sales volume?

Export each query result as a CSV into the `exports/` folder. Name files clearly — for example `metric_revenue_by_brand.csv`, `metric_monthly_trend.csv`. These CSVs are the direct inputs to your Power BI dashboard.

### ✅ Milestone

All queries execute without error and return logical results. You have manually spot-checked at least two metrics against the raw data in Excel. Your `queries.sql` file is clean, commented, and organised by business question.

---

## Phase 4 — Dashboard Design & Visualisation
**Duration: Week 4–5 | Tool: Power BI**

### Business Context

The dashboard is where everything you have built becomes visible to the people who make decisions. In a commercial setting, a sales dashboard is one of the most-used tools in the organisation — sales managers check it daily, finance teams use it for forecasting, and executives use it for board-level reporting.

A good dashboard is not just accurate — it is designed. Every visual, every colour choice, every label is a communication decision. Information that is hard to find or hard to interpret does not get used, no matter how technically correct it is.

For this project, assume your dashboard serves two audiences. The **Sales Manager** wants to understand performance in detail — which brands, which models, which months. The **Commercial Director** wants the headline — total revenue, growth trend, and the one or two things that need immediate attention. Your design must serve both without overwhelming either.

### Questions to Guide Your Thinking

- Before opening Power BI, sketch your dashboard on paper. What are the three things a viewer must know within the first ten seconds? How will your layout make those things immediately visible?
- KPI cards sit at the top — but which KPIs? You cannot show everything. What are the two or three numbers that tell the story of the business at a glance?
- Trend lines are critical in sales dashboards. A number without context is almost meaningless — is 50,000 units good or bad? It depends on what last month looked like. How will you make trends visible and easy to interpret?
- Colour in sales dashboards signals performance — green for growth, red for decline, or distinct colours for different brands or tiers. How will you use colour intentionally rather than decoratively?
- Slicers allow users to filter the entire dashboard interactively. What filters would be most useful to a sales manager — by brand, by time period, by price tier? Choose no more than two.
- Every number on the dashboard must have a unit. "4.2M" means nothing without a currency symbol or a label. How will you ensure every visual is fully self-explanatory?

### How to Build This Phase

Load your exported CSVs into Power BI using **Get Data → Text/CSV**. Load each file separately. You do not need to create relationships between tables — each visual references its relevant table directly.

Build in this order: **KPI cards first, then charts, then slicers.** KPI cards anchor the dashboard. Build them first so every subsequent design decision has a fixed reference point.

Your dashboard must contain:

| Visual | Type | Purpose |
|--------|------|---------|
| Total Revenue, Total Units Sold, Avg Transaction Value | KPI Cards | Headline metrics — what the Commercial Director looks at first |
| Revenue by Brand | Bar Chart | Which brands are driving the business |
| Top 10 Models by Units Sold | Horizontal Bar Chart | Best-performing individual products |
| Monthly Revenue Trend | Line Chart | Growth story over time — is the business moving in the right direction? |
| Revenue by Price Tier | Donut or Column Chart | Where the money is concentrated — premium vs. budget |
| Payment Method Breakdown | Donut Chart | Customer payment preferences |
| Brand Slicer | Slicer | Filters all visuals simultaneously |

Format everything consistently. Use one font throughout. Use no more than three colours, applied with meaning — not at random. Remove all default Power BI chrome that adds no information: unnecessary grid lines, default titles like "Sum of revenue", blank legends. Every visual must have a clear, business-facing title. Every number must carry a unit.

Before calling it complete, show the dashboard to someone who has not seen it before and ask them: what is the total revenue, which brand is performing best, and is the business growing? If they cannot answer all three within 30 seconds, the design needs work.

### ✅ Milestone

A complete `.pbix` file with all six visuals, at least one slicer that filters all visuals, consistent formatting, and no unlabelled numbers. Every visual has a clear, business-facing title.

---

## Phase 5 — Documentation & Presentation
**Duration: Week 6**

### Business Context

No piece of work is complete until it is documented and communicated. An analysis that cannot be explained, reproduced, or handed off has limited organisational value. Documentation protects the business if the analyst moves on. Presentation is how the analyst earns trust with stakeholders and demonstrates that the work produces real value.

Commercial stakeholders — sales managers, directors, finance teams — are not interested in how the pipeline was built. They want to know what the data says, why it matters, and what should be done about it. The ability to translate technical work into a clear business narrative is one of the most valuable skills in analytics.

### Questions to Guide Your Thinking

- If you handed your project folder to a colleague who had never seen it, could they run the entire pipeline from scratch using only the README? What would be missing?
- What are the two or three most significant findings from your analysis? Not descriptions — findings. A finding includes what you observed, why it is significant, and what action it suggests.
- If the Commercial Director asked "what is the single most important thing this data is telling us?", what would your answer be?
- What are the limitations of this analysis? Is the dataset representative of real-world sales? Are there time periods or product categories that are missing or underrepresented?
- What would you add to this solution if you had more time or more data?

### How to Build This Phase

Write a `findings_summary.md` with three sections:
1. **What was built** — one paragraph describing the end-to-end solution
2. **Key findings** — two or three specific, evidence-backed observations (e.g. *"Premium-tier phones account for 43% of total revenue despite representing only 18% of units sold, suggesting that margin and pricing strategy should prioritise this segment"*)
3. **Recommendation** — one clear, actionable recommendation for the business based on the data

Write it as if you are presenting to a senior commercial stakeholder. Professional, concise, and evidence-based. No jargon. No filler.

Clean your Python scripts. Every logical block should have a comment. Remove all exploratory print statements and dead code. Your scripts should be readable by a colleague who did not write them.

Update this `README.md` to accurately reflect your actual implementation — how to run the scripts, in what order, and what each output file contains.

Prepare a **15-minute walkthrough** structured as:
1. Business problem — what question were you asked to answer?
2. Data and approach — what did you use and how did you build it?
3. Key findings — what does the data say?
4. Dashboard demo — live walkthrough of the Power BI report
5. Limitations and next steps — what would you improve or add?

Practice it once before presenting. The technical sections should require no notes.

### ✅ Milestone

Project folder is clean and complete. `findings_summary.md` reads like a business document, not a technical report. You can present the full project in 15 minutes confidently, and a colleague could reproduce your pipeline from the repository alone.

---

## Timeline

| Phase | Focus | Duration | Tool |
|-------|-------|----------|------|
| 1 | Data discovery & business understanding | Week 1 | Excel |
| 2 | Data cleaning & preparation | Week 2 | Python |
| 3 | Data modelling & metric computation | Week 3 | SQL |
| 4 | Dashboard design & visualisation | Week 4–5 | Power BI |
| 5 | Documentation & presentation | Week 6 | — |

---

## A Final Note

Real-world analytics systems are built by people who understand the business before they touch the data, who document every decision they make, and who present their findings in a way that drives action.

The technical tools — Python, SQL, Power BI — are not the hard part. The hard part is asking the right questions, making defensible decisions under ambiguity, and communicating clearly to people who did not build what you built.

At every phase, slow down before you speed up. Read the section. Sit with the questions. Think before you code. That discipline, more than any technical skill, is what makes an analyst worth listening to.

---

*Project guided by [Your Name] · April 2026*
