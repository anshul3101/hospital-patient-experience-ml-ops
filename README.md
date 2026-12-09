# hospital-patient-experience-ml-ops
Synthetic 100-patient hospital operations &amp; patient experience ML dataset (29 features, 20 scenarios × 5 variants) paired with a dynamic Excel executive BI dashboard and prompt-engineering case studies for healthcare management analytics.
# 🏥 Hospital Patient Experience & Operations ML Analytics

A healthcare operations analytics and machine learning portfolio project combining a **synthetic 100-patient interaction dataset**, a **dynamic Excel Executive BI Dashboard**, and **structured prompt-engineering case studies** (Chain-of-Thought & Few-Shot classification) designed for MBA Healthcare Management and clinical operations workflows.

---

## 📊 Project Overview

Healthcare operations teams rely on structured incident tracking, Service Level Agreement (SLA) monitoring, and patient feedback sentiment analysis to improve care delivery. This repository contains:

1. **ML-Ready Synthetic Dataset (`Hospital_100_Patients_ML_Dataset.xlsx`)** — 100 unique patient interaction records across 29 structured columns, engineered for binary classification (`Target_Is_Negative`) and operational bottleneck modeling.
2. **Executive BI Dashboard (`Hospital_100_Patients_Executive_Dashboard.xlsx`)** — A formula-driven Excel dashboard featuring KPI summary cards, signal splits, monthly trendlines, shift-risk distributions, and a departmental SLA accountability scorecard.
3. **Healthcare Prompt Engineering Case Studies** — Applied Chain-of-Thought (CoT) and Few-Shot learning templates covering OPD bottleneck root-cause analysis, hospital CFO financial optimization, and automated patient feedback triage.

---

## 🗂️ Dataset Architecture

The dataset simulates realistic inpatient and outpatient operational events across a 12-month cycle (`PAT-001` to `PAT-100`)[cite: 1]:

* **Scale & Balance:** 100 records across **20 hospital operational scenarios**, each with **5 distinct variants** (ideal for stratified cross-validation)[cite: 1].
* **Feature Set (29 Columns):**
  * **Identifiers & Temporal Features:** `Patient_ID`, `Record_ID`, `Interaction_Date`, `Month_Num`, `Quarter`, `Day_of_Week`, `Is_Weekend`, `Interaction_Hour`, `Shift` (`Morning`, `Afternoon`, `Evening`)[cite: 1].
  * **Operational Taxonomy:** `Scenario`, `Variant`, `Main_Domain`, `Sub_Category_1`, `Sub_Category_2`, `Responsible_Department` (9 hospital departments)[cite: 1].
  * **SLA & Escalation Metrics:** `Priority_Level` (`High` / `Medium`), `Priority_Score`, `Target_SLA_Minutes` (5 to 60 mins)[cite: 1].
  * **Clinical Communication & NLP Features:** `Nurse_Opening_Style`, `Doctor_Opening_Style`, `Dialogue_Word_Count`, `Issue_Word_Count`, `Patient_Informed_Flag`, `Structured_Handover_Flag`, `Issue_Summary_Text`, `Suggested_Follow_Up_Text`[cite: 1].
  * **ML Target Labels:** `Patient_Experience_Signal` (`Negative` vs. `Neutral / operational`) and binary target `Target_Is_Negative` (`1` / `0`)[cite: 1].

---

## 📈 Key Dashboard Insights

From the 100-patient synthetic benchmark:
* **Negative Signal Rate:** **55%** (55/100) of interactions carry a negative patient experience signal, with 100% negative rates in *Environmental Services*, *Diagnostics & Lab*, *Pharmacy & Nursing*, and *Food & Nutrition Services*.
* **Morning Shift Bottleneck:** **50%** of all recorded incidents occur during the **Morning shift** (`08:00–11:59`), double the volume of Afternoon (25) and Evening (25) shifts.
* **Departmental Volume vs. SLA:** *Nursing Operations* handles the highest volume (20 cases) with a tight **10.0 min** average SLA, whereas *Patient Relations & Admin*, *Diagnostics & Lab*, and *Care Coordination* carry **30.0 min** average SLAs.
* **High-Priority Escalations:** **55%** of cases are flagged as High Priority, with a hospital-wide average target SLA of **20.25 minutes** (median: 15 min).

---

## 🧠 Included Prompt Engineering Frameworks

* **Master Dataset Generation Prompt:** Role-conditioned schema specification enforcing relational consistency, zero data leakage, and built-in Data Dictionary & Data Quality reporting[cite: 1].
* **OPD Operations Consulting (Chain-of-Thought):** 7-stage operational audit using the *5 Whys* root-cause framework, intervention trade-off matrices, 30-day execution plans, and KPI design.
* **Hospital Financial Analysis (CFO CoT):** Step-by-step P&L expense normalization, operating margin calculation, Pareto cost-driver identification, and patient-safe cost optimization.
* **Patient Feedback Sentiment Classifier (Few-Shot):** Example-driven classification framework mapping patient feedback into actionable operational categories for dashboard ingestion[cite: 1].

---

## 🛠️ Tools & Technologies
* **Microsoft Excel / WPS Office:** Dynamic formulas, pivot summaries, conditional formatting, and executive KPI visualization.
* **Prompt Engineering & Synthetic Data Design:** Structured schema generation, CoT reasoning, and Few-Shot NLP labeling[cite: 1].

---

## ⚠️ Disclaimer
All patient records (`PAT-001` to `PAT-100`) and operational logs in this repository are **100% synthetic** and created strictly for educational, healthcare analytics, and machine learning prototyping purposes[cite: 1].
