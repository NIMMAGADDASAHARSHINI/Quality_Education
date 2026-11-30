# Student Dropout Risk Analytics – Power BI Dashboard for Quality Education

## Project Overview

Student dropout is an important issue faced by many educational institutions. Although colleges collect information about students' attendance, academic performance, fee payments and scholarships, this information is not always analysed together to identify students who may be at risk of leaving their studies.

This project focuses on analysing student data to understand the factors associated with dropouts and identify students who may need additional support. Using Power BI, I developed a four-page interactive dashboard covering descriptive, diagnostic, predictive and prescriptive analytics.

The main aim is to help educational institutions identify potential problems early and take appropriate steps to support students.

**AICW Fellowship Program** – Edunet Foundation in collaboration with Microsoft, LinkedIn and SAP  
**Phase 1 – 2026**

| Details | Information |
|---|---|
| Fellow | Nimmagadda Saharshini |
| Mentor | Mahesh Kurhe |
| Institution | P.B. Siddhartha College of Arts and Science, Vijayawada |
| Fellowship | AICW Fellowship Program |
| Program | BBA – Business Analytics |
| SDG Alignment | SDG 4 – Quality Education (Targets 4.1 and 4.5), with connections to SDG 10 and SDG 9 |

---

## Problem Statement

Educational institutions maintain different types of student information, including academic results, attendance, financial details and personal background. However, these records are often maintained separately, making it difficult to identify students who may be struggling.

In many cases, action is taken only after a student has already discontinued their education.

The dataset used for this project contains 4,424 student records, of which 1,421 students dropped out. This represents a dropout rate of 32.12%.

Through this project, I wanted to understand the major factors associated with student dropouts and explore how data analytics can help identify students who need support.

## Project Objectives

- Understand and analyse the Student Dropout Risk Dataset containing 4,424 records.
- Clean and prepare the dataset using Excel and Power Query.
- Perform descriptive, diagnostic, predictive and prescriptive analytics.
- Develop an interactive Power BI dashboard with four different pages.
- Identify factors associated with student dropouts using Power BI AI visuals.
- Create a rule-based student risk score and suggest suitable interventions.
- Present the findings in a way that can help educational institutions make better decisions.

## Tools and Technologies Used

| Purpose | Tool |
|---|---|
| Data storage and initial analysis | Microsoft Excel |
| Data cleaning and preparation | Power BI – Power Query |
| Calculations and risk scoring | DAX |
| Data visualization | Power BI |
| AI-based analysis | Key Influencers and Decision Tree visuals |
| Learning and assistance | AI chatbot assistant |

## Dataset Description

The project uses the **Student Dropout Risk Dataset (.xlsx)**, which contains 4,424 student records.

Some of the important fields used in the analysis are:

| Field | Description |
|---|---|
| Student_ID | Unique identification number for each student |
| Course | Course code (1–17) |
| Gender | Gender code (0/1) |
| Age_at_Enrollment | Student's age at the time of admission |
| Scholarship_Holder | Indicates whether the student has a scholarship |
| Debtor | Indicates whether the student has outstanding debt |
| Tuition_Fees_Up_To_Date | Indicates whether tuition fees have been paid |
| Sem1_Avg_Grade | Average grade in Semester 1 |
| Sem2_Avg_Grade | Average grade in Semester 2 |
| Sem2_Approval_Rate | Percentage of subjects approved in Semester 2 |
| Target | Final student status: Graduate, Dropout or Enrolled |
| Risk Score | Risk score calculated as part of this project |
| Risk Category | Low, Medium, High or Limited Data |
| Recommended Action | Suggested support based on the student's risk category |

**Data Cleaning and Preparation**

I used Excel and Power Query to prepare the dataset for analysis. This included checking data types, validating binary fields (0 and 1), and reviewing missing values.

Instead of deleting records with missing academic progress, I marked such students as **Limited Data**. This helped retain all 4,424 records in the analysis.

## Dashboard Pages

The Power BI report contains four pages, with each page focusing on a different stage of analytics.

### 1. Descriptive Analytics – What Happened?

This page provides an overall picture of student outcomes. It includes the distribution of graduates, dropouts and currently enrolled students, along with comparisons based on scholarship status, course, gender and academic grades.

### 2. Diagnostic Analytics – Why Did It Happen?

This page explores the factors associated with student dropouts. It includes semester grade comparisons, tuition fee payment status, outstanding debt, Semester 2 approval rates and a decomposition tree to examine dropout patterns across courses.

### 3. Predictive Analytics – Who Is at Risk?

This page focuses on identifying students who may require attention. Students are grouped into Low, Medium, High and Limited Data categories using a rule-based risk score. The page also includes course-wise high-risk student analysis and the Key Influencers visual to identify important factors associated with dropout.

### 4. Prescriptive Analytics – What Should We Do?

This page focuses on possible actions based on the identified risks. Each student is assigned a recommended action, such as academic mentoring, financial counselling, fee support, a combined support plan or regular monitoring.

A student-wise intervention table is included to make the recommendations easier to review.

## Dashboard Screenshots

Since I could not publish the report through Power BI Service, I have included screenshots of all four dashboard pages in the repository. These screenshots show the final dashboards created using Power BI Desktop.

| Dashboard Page | Screenshot |
|---|---|
| Descriptive Analytics | ![Descriptive Dashboard](dashboard_screenshots/1_descriptive_dashboard.png) |
| Diagnostic Analytics | ![Diagnostic Dashboard](dashboard_screenshots/2_diagnostic_dashboard.png) |
| Predictive Analytics | ![Predictive Dashboard](dashboard_screenshots/3_predictive_dashboard.png) |
| Prescriptive Analytics | ![Prescriptive Dashboard](dashboard_screenshots/4_prescriptive_dashboard.png) |

## Key Findings

Some of the important findings from the analysis are:

- **Student Outcomes:** Out of 4,424 students, 32.12% dropped out, 49.93% graduated and 17.95% are still enrolled.
- **Academic Performance:** The average Semester 2 approval rate was approximately 93% for graduates, 67% for enrolled students and 31% for dropouts.
- **Financial Factors:** Approximately 86% of students with unpaid tuition fees dropped out, compared with around 25% of students whose fees were up to date.
- **Scholarships:** Students with scholarships showed a considerably lower dropout rate.
- **Key Influencers:** The analysis identified a decline in Semester 2 approval rate (4.86×), unpaid tuition fees (3.50×), not having a scholarship (3.17×), age above 24 at enrolment (2.31×) and outstanding debt (2.19×) as important factors associated with dropout.
- **Course-wise Analysis:** Courses 17, 9, 12, 15 and 11 recorded the highest numbers of dropouts.
- **Risk Classification:** 84.49% of students were classified as Low Risk, 7.98% as Medium Risk, 153 students as High Risk and 4.07% as Limited Data.
- **Recommended Interventions:** Based on the risk classification, students were assigned suitable recommendations, including academic mentoring, financial counselling, fee support and regular monitoring.

## Repository Contents

The repository contains the following project documents and supporting materials:

| File / Folder | Description |
|---|---|
| `Nimmagadda_Saharshini_aicw_synopysys.docx` | Project synopsis covering the problem statement, market research, gap analysis, SDG alignment, target users and objectives. |
| `Nimmagadda_Saharshini_aicw_project_report.docx` | Detailed project report containing the literature survey, methodology, DFDs, implementation, results, limitations and conclusion. |
| `Nimmagadda_Saharshini_aicw_ppt.pptx` | Project presentation containing 13 slides covering the problem, proposed solution, tools, workflow, demo, impact and future scope. |
| `dashboard_screenshots/` | Screenshots of all four Power BI dashboard pages. |

## Project Demonstration

A video demonstration of the project is available at the link below.

[Watch the Project Demo](https://drive.google.com/file/d/1elQ67P4kfJBlGiu7Gxzkfw4s8z-8nNMK/view?usp=sharing)

## Limitations

While working on this project, I identified a few limitations:

- The analysis is based on a single dataset, so the findings may not apply to every educational institution.
- The risk score is based on predefined rules rather than a trained machine learning model.
- Some students who eventually dropped out were classified as Low Risk, which indicates that the scoring rules need further improvement.
- The Key Influencers visual identifies associations between variables, but these should not be interpreted as proof of cause and effect.
- The dashboard uses a static Excel dataset and does not currently support automatic live data updates.

## Future Scope

There are several ways in which this project can be improved in the future:

- Connect the dashboard to live college data using Power Automate or API integrations.
- Develop a machine learning model using algorithms such as Logistic Regression or Random Forest for improved risk prediction.
- Improve the existing risk scoring rules to identify more students who may be at risk.
- Include additional information such as attendance, family background and student engagement.
- Develop a Power Apps interface through which mentors can record the support provided to students.
- Track the results of interventions to understand whether the recommended actions help reduce student dropouts.

## Acknowledgements

I would like to thank the **Edunet Foundation, Microsoft, LinkedIn and SAP** for providing me with the opportunity to participate in the AICW Fellowship Program.

I am also grateful to my mentor, **Mahesh Kurhe**, for his guidance and support throughout this project.

I would like to thank **P.B. Siddhartha College of Arts and Science, Vijayawada**, for providing me with the opportunity to work on this project.

## Contact

**Nimmagadda Saharshini**  
Email: [saharshininimmagadda@gmail.com](mailto:saharshininimmagadda@gmail.com)

---

*This project was developed as part of the AICW Fellowship Program for academic and learning purposes. It is a project demonstration and is not intended to be used as a production-level student monitoring system.*
