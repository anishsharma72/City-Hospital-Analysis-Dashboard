# City-Hospital-Analysis-Dashboard
I developed a hospital analytics dashboard in Power Bi that tracks patient flow, bed occupancy, doctor feedback, diagnosis trends, and billing insights to support data-driven healthcare decisions.



# 🏥 City Hospital — Leads Flow Dashboard (Power Bi)

## 📌 Project Overview

The **City Hospital Leads Flow Dashboard** is an interactive business intelligence report built to monitor and analyze patient flow, billing performance, bed occupancy, doctor feedback, and diagnosis trends across City Hospital's network.

This dashboard empowers hospital administrators and medical staff to make **data-driven decisions** — from tracking admit/discharge cycles to understanding which diagnoses are most prevalent and how billing compares against health insurance coverage.

---

## 🎯 Objectives

- Monitor **patient admission and discharge trends** over time
- Analyze **bed occupancy** across Private, General, and ICU wards
- Track **billing vs. health insurance amounts** per diagnostic procedure
- Evaluate **doctor-wise feedback volume** for performance assessment
- Understand **diagnosis-wise patient distribution** to allocate resources

---

## 📊 Dashboard Features

| Section | Description |
|---|---|
| 🗓️ **KPI Cards** | Admit Date, Discharge Date, Follow-Up Date, Total Bill Amount (₹190.43M) |
| 🛏️ **Bed Occupancy (Bar Chart)** | Patient count by ward type: Private (~3.3K), General (~2.5K), ICU (~1.1K) |
| 🍩 **Feedback Volume per Doctor** | Donut chart showing equal feedback distribution (~4.83K) across 7 doctors |
| 📋 **Diagnosis-wise Patient Count** | Horizontal bar chart — Viral Infection (2K), Flu (1.72K), Malaria (1.43K), Typhoid (1.15K), Pneumonia (0.57K), Fracture (0.28K) |
| 📈 **Billing vs Insurance Area Chart** | Comparison of Health Insurance Amount vs Billing Amount across CT Scan, Ultrasound, MRI, Blood Test, X-Ray |
| 🔽 **Patient_ID Filter** | Slicer for filtering data by individual Patient IDs |
| 📅 **Date Range Slicer** | Filter records from 1/12/2023 to 3/7/2024 |

---

## 🧠 Key Insights

1. **Private ward** has the highest bed occupancy, followed by General and ICU — indicating higher demand for premium care.
2. **Viral Infection** is the most common diagnosis, accounting for roughly 28% of all patients.
3. **CT Scan** is the most billed procedure (₹60M billing vs ₹57M insurance), suggesting minor out-of-pocket costs for patients.
4. **X-Ray** has the lowest billing (₹5M), indicating it is the most affordable/common low-cost procedure.
5. All 7 doctors have nearly **equal feedback volume (~4.83K each)**, suggesting a balanced patient distribution or a uniform feedback collection system.
6. Total hospital billing reached **₹190.43M** in the selected period, reflecting high operational throughput.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — Dashboard design and visualization
- **Microsoft Excel / CSV** — Source data preparation
- **DAX (Data Analysis Expressions)** — Calculated measures and KPIs
- **Power Query** — Data transformation and cleaning


---

## ❓ Dashboard Q&A

Below are common questions this dashboard is designed to answer:

<details>
<summary><b>Q1. What is the total bill amount for the selected period?</b></summary>

**Answer:** ₹190.43 Million — shown in the KPI card on the top right of the dashboard.
</details>

<details>
<summary><b>Q2. Which ward type has the highest bed occupancy?</b></summary>

**Answer:** **Private ward** has the highest bed occupancy (~3.3K patients), followed by General (~2.5K) and ICU (~1.1K).
</details>

<details>
<summary><b>Q3. What is the most common diagnosis among patients?</b></summary>

**Answer:** **Viral Infection** leads with approximately 2,000 patients, followed by Flu (1,729) and Malaria (1,430).
</details>

<details>
<summary><b>Q4. Which diagnostic procedure has the highest billing amount?</b></summary>

**Answer:** **CT Scan** has the highest billing at ₹60M, with health insurance covering ₹57M of it.
</details>

<details>
<summary><b>Q5. How is feedback distributed among doctors?</b></summary>

**Answer:** All 7 doctors — Ravi D, Mark Joy, Jay Sinha, Jaya Yaadav, Tejas Saxena, Niki Sharma, and Narezh Goyenka — have nearly equal feedback volume of **4.83K each**.
</details>

<details>
<summary><b>Q6. What is the date range covered by this dashboard?</b></summary>

**Answer:** The dashboard covers patient records from **1st December 2023 to 7th March 2024**.
</details>

---



## 📸 Preview

![City Hospital Dashboard](screenshot.jpeg)
