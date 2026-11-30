# 🎓 Student Dropout Risk Analytics — Power BI Dashboard for Quality Education

> An end-to-end analytics project that turns raw student records into an early-warning system: **what happened, why it happened, who is at risk, and what to do next.**

**AICW Fellowship Program** (Edunet Foundation in collaboration with Microsoft, LinkedIn and SAP) · **Phase 1 – 2026**

| | |
|---|---|
| **Fellow** | Nimmagadda Saharshini |
| **Mentor** | Mahesh Kurhe |
| **Institution** | P.B. Siddhartha College of Arts and Science, Vijayawada |
| **Fellowship** | AICW Fellowship Program |
| **Program** | BBA – Business Analytics |
| **SDG alignment** | SDG 4 – Quality Education (targets 4.1 and 4.5); secondary links to SDG 10 and SDG 9 |

---

## 📌 Problem Statement

Schools and colleges collect data on attendance, marks, fees and family background, but it sits in separate sheets and is only reviewed after results are published. By then, a student who was drifting away has often already left.

In the dataset used here, **1,421 of 4,424 students (32.12%) dropped out, almost one in three.**

## 🎯 Objectives

- Collect and understand the Student Dropout Risk Dataset (4,424 records)
- Clean and preprocess the data in Excel / Power Query
- Apply **descriptive, diagnostic, predictive and prescriptive** analytics in Power BI
- Build an interactive, cross-filtered four-page dashboard
- Use AI features (Key Influencers visual and an AI assistant) to uncover the drivers of dropout
- Design a transparent rule-based risk score and a student-wise intervention plan

## 🛠️ Tools & Technologies

| Purpose | Tool |
|---|---|
| Data storage & checks | Microsoft Excel (pivot tables, formulas) |
| Data preparation | Power BI Desktop – Power Query |
| Measures & scoring | DAX (Total, Dropout, Graduated, Dropout Rate, Risk Score, Risk Category) |
| AI insights | Power BI **Key Influencers** and **Decision Tree** visuals |
| Learning & drafting aid | AI chatbot assistant (DAX logic, report drafting) |

## 🗂️ Dataset

**Student Dropout Risk Dataset (.xlsx)** — 4,424 students.

| Field | Description |
|---|---|
| `Student_ID` | Unique student identifier |
| `Course` | Course code (1–17) |
| `Gender` | Gender code (0/1) |
| `Age_at_Enrollment` | Age when the student enrolled |
| `Scholarship_Holder` | 1 = holds a scholarship |
| `Debtor` | 1 = has outstanding debt |
| `Tuition_Fees_Up_To_Date` | 1 = fees paid, 0 = pending |
| `Sem1_Avg_Grade`, `Sem2_Avg_Grade` | Average grade per semester |
| `Sem2_Approval_Rate` | Share of Semester 2 subjects approved |
| `Target` | Outcome: Graduate, Dropout or Enrolled |
| `Risk Score`, `Risk Category`, `Recommended Action` | Derived columns created in this project |

**Cleaning:** data types corrected, 0/1 fields validated, and students with missing academic progress flagged as **Limited Data** instead of being deleted. All 4,424 records were retained.

## 📊 Dashboard Pages

1. **Descriptive – What happened?** Outcome distribution, KPI cards, scholarship status, course, gender and grades by outcome.
2. **Diagnostic – Why did it happen?** Grade decline, tuition payment status, debt, Semester 2 approval rate and a decomposition tree by course.
3. **Predictive – Who is at risk?** Rule-based risk categories (Low / Medium / High / Limited Data), high-risk students by course, and the Key Influencers AI visual.
4. **Prescriptive – What should we do?** Recommended interventions for every student, with a student-wise intervention plan table.

### 🖼️ Dashboard Screenshots

The dashboard could not be published online (Power BI Service), so screenshots of all four pages are provided here as proof of the visuals. They are in the [`dashboard_screenshots/`](dashboard_screenshots) folder.

| Page | Screenshot |
|---|---|
| 1. Descriptive Analytics | ![Descriptive](dashboard_screenshots/1_descriptive_dashboard.png) |
| 2. Diagnostic Analytics | ![Diagnostic](dashboard_screenshots/2_diagnostic_dashboard.png) |
| 3. Predictive Analytics | ![Predictive](dashboard_screenshots/3_predictive_dashboard.png) |
| 4. Prescriptive Analytics | ![Prescriptive](dashboard_screenshots/4_prescriptive_dashboard.png) |

## 🔍 Key Findings

- **Outcomes:** 32.12% dropped out, 49.93% graduated, 17.95% are still enrolled.
- **Semester 2 approval rate is the strongest signal:** about 93% for graduates, 67% for enrolled students and only 31% for dropouts.
- **Finances matter:** about 86% of students with unpaid tuition dropped out, compared with about 25% of those up to date. Scholarship holders drop out far less often.
- **Top drivers (Key Influencers):** a fall in Semester 2 approval rate (4.86×), unpaid tuition (3.50×), no scholarship (3.17×), age above 24 at enrolment (2.31×) and debt (2.19×) raise the likelihood of dropout.
- **Courses with the most dropouts:** 17, 9, 12, 15 and 11.
- **Risk score:** 84.49% Low, 7.98% Medium, 153 students High, and 4.07% Limited Data. Medium- and High-risk students are almost all dropouts.
- **Prescriptive output:** every student is assigned an action, such as academic mentoring, financial counselling and fee support, a combined plan, or regular monitoring.

## 📁 Repository Contents

| File | Description |
|---|---|
| `Nimmagadda_Saharshini_aicw_synopysys.docx` | **Project synopsis** — problem statement, market research and gap analysis, SDG alignment, target users and objectives |
| `Nimmagadda_Saharshini_aicw_project_report.docx` | **Full project report** — literature survey, methodology, DFDs, implementation, results, limitations and conclusion |
| `Nimmagadda_Saharshini_aicw_ppt.pptx` | **Presentation (13 slides)** — problem, solution, tools, workflow, demo video, impact and future scope |
| `dashboard_screenshots/` | **Visuals folder** — screenshots of all four Power BI dashboard pages (proof of the dashboard) |

## 🎥 Project Demo

▶️ [Watch the demo video](https://drive.google.com/file/d/1elQ67P4kfJBlGiu7Gxzkfw4s8z-8nNMK/view?usp=sharing)

## ⚠️ Limitations

- Uses a single dataset and a **rule-based** score, not a trained machine learning model, so results may not generalise to other colleges.
- Some students who eventually dropped out were still classified as Low Risk, so the rules need recalibration.
- Key Influencers shows association, not proof of cause.
- The dashboard runs on a static Excel file with no live refresh.

## 🚀 Future Scope

- Connect live college data using Power Automate or API connections
- Train a machine learning model (logistic regression or random forest) to improve the risk score
- Recalibrate the rules to reduce missed dropouts
- Add attendance, family background and engagement data
- Build a Power Apps front end so mentors can record the interventions they carry out
- Track intervention outcomes to measure whether the recommended actions reduce dropout

## 🙏 Acknowledgements

Thanks to the **Edunet Foundation, Microsoft, LinkedIn and SAP** for the AICW Fellowship, to my mentor **Mahesh Kurhe**, and to **P.B. Siddhartha College of Arts and Science, Vijayawada**.

## 📬 Contact

**Nimmagadda Saharshini** · [saharshininimmagadda@gmail.com](mailto:saharshininimmagadda@gmail.com)

---
*This project is a fellowship showcase, not a production system.*

