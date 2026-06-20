# MEDOCORE-HEALTH-NETWORK-ANALYSIS

An end-to-end Excel analytics project: cleaning 54,966 raw patient records, engineering analysis-ready features, and building an interactive PivotTable/PivotChart dashboard that answers 8 leadership-level operational questions in one screen.
# 🏥 Medocore Health Network Dashboard

> Transforming **54,966 patient records** into an executive dashboard that delivers actionable insights in under **90 seconds**.

---

## 📌 Executive Summary

Between 2019 and 2024, Medocore Health Network accumulated patient, billing, insurance, and operational data across multiple spreadsheets.

The challenge wasn't a lack of data—it was a lack of **decision speed**.

This project consolidates those records into a single interactive Excel dashboard designed to answer critical business questions quickly and clearly.

---

## 📊 Key Metrics

| Metric | Value |
|--------|-------:|
| Patient Records Analyzed | 54,966 |
| Analysis Period | 2019–2024 |
| Total Billing Revenue | $1.4B |
| Average Length of Stay | 15.5 Days |

### 🚑 Admission Type Distribution

| Admission Type | Percentage |
|----------------|-----------:|
| Elective | 33.6% |
| Urgent | 33.5% |
| Emergency | 32.9% |

> 🏥 No hospital, doctor, or medical condition accounts for more than **0.4%** of total volume, indicating a highly decentralized network.

---

## ❓ Business Problem

Leadership lacked a centralized view of operational performance and could not easily answer questions such as:

- Which hospitals generate the most revenue?
- Which conditions consume the most bed-days?
- Is patient volume growing, declining, or seasonal?
- Which insurers carry the highest billing load?

Answering these questions required manual spreadsheet filtering.

> This wasn't a data problem—it was a **decision-speed problem**.

---

## 🛠️ Solution

I cleaned, transformed, and modeled the data to create an interactive **Power BI–style Excel dashboard**.

### Data Engineering

- Created **Age Group** categories
- Engineered **Billing Bands**
- Developed **Length-of-Stay (LOS) Bands**
- Standardized data structures for analysis

### Interactive Filters

- Year
- Gender
- Admission Type
- Medical Condition

---

## 📈 Visualization Strategy

Each chart was selected intentionally based on the analytical question being asked.

| Visualization | Purpose | Why It Works |
|---------------|---------|---------------|
| 📊 Bar Chart | Top 10 Hospitals by Revenue | Ideal for ranking and comparison |
| 🌳 Treemap | Revenue by Insurance Provider | Highlights proportional distribution across providers |
| 📈 Line Chart | Year-over-Year Test Results | Best for identifying trends over time |
| 🔻 Funnel Chart | Top 10 Doctors by Patient Volume | Quickly reveals workload distribution |
| 📊 Bar Chart | Average LOS by Condition | Simplifies comparison across categories |

---

## 🔍 Key Insights

### 1. Balanced Revenue Distribution

The highest-performing hospital generated **$1.08M**, while the tenth generated **$807K**.

The difference is less than **7%**, indicating no single facility is a major concentration risk.

---

### 2. Length of Stay Is Surprisingly Consistent

Average length of stay ranges from **15.43 to 15.68 days** across all major conditions.

This suggests that factors beyond diagnosis may have a greater influence on patient stay duration.

---

### 3. The 2024 "Decline" Is Misleading

The apparent drop in 2024 activity is not a genuine decline.

Data collection ended in **May 2024**, resulting in only five months of records.

> Partial-year data should always be annotated or excluded from year-over-year analysis.

---

### 4. Entity Distribution Suggests Synthetic Data

The dataset contains approximately:

- 40,000 doctors
- 40,000 hospitals

for only 54,966 records.

This creates minimal repetition and limits meaningful benchmarking.

---

## ⚠️ Data Limitations

This project uses the well-known **synthetic Kaggle Healthcare Dataset**, not live EHR data.

Key limitations include:

- Category distributions are unrealistically balanced.
- Hospital and doctor records rarely repeat.
- Entity-level benchmarking is unreliable.
- 2024 represents a partial year.

> A dashboard that hides its limitations isn't insightful—it's just confident-looking.

---

## 💡 Recommendations

If this were a live healthcare network, I would recommend:

- Validate hospital and doctor entity resolution.
- Exclude or clearly label partial-year data.
- Incorporate clinical outcome metrics such as:
  - Readmission rates
  - Mortality rates
  - Complication rates
- Replace static reporting with a live Power BI or Tableau model connected directly to the EHR system.

---

## 📸 Dashboard Preview

![Dashboard Overview](https://github.com/splendorgrandeur-sketch/MEDOCORE-HEALTH-NETWORK-ANALYSIS/blob/main/MC%201.png)

---

## 🚀 Project Resources

| Resource | Link |
|----------|------|
| 📥 Excel Workbook | [Download Workbook](https://github.com/splendorgrandeur-sketch/MEDOCORE-HEALTH-NETWORK-ANALYSIS/blob/main/MC%20HEALTH%20NETWORK%20DATASET.xlsx) |

---

## 🧰 Tools Used

- Microsoft Excel
- Power Query
- Pivot Tables
- Slicers
- Data Modeling
- Data Visualization

---

## 📬 Connect With Me

If you have feedback, questions, or opportunities to collaborate on healthcare analytics and dashboard design, feel free to connect.
