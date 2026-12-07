# Healthcare Claims Analysis & Process Optimization

## Project Overview

The Healthcare Claims Analysis & Process Optimization project focuses on analyzing healthcare insurance claims data to identify operational inefficiencies, understand claim denial patterns, monitor reimbursement performance, and improve claims processing workflows.

This project combines **Business Analysis and Data Analytics** to transform raw healthcare claims data into meaningful business insights through data cleaning, SQL analysis, Python-based exploration, business documentation, and interactive Power BI dashboards.

The project uses a synthetic healthcare claims dataset to simulate real-world healthcare billing and insurance operations.

## Business Problem

Healthcare organizations face several challenges in claims processing, including:

- High claim denial and rejection rates.
- Incomplete or incorrect patient and insurance information.
- Delays in insurance reimbursements.
- Accumulation of pending claims.
- Limited visibility into insurance provider and department performance.

The objective is to analyze these challenges and recommend data-driven process improvements.

## Project Objectives

- Analyze overall healthcare claims performance.
- Identify frequently occurring claim denial and rejection reasons.
- Evaluate insurance provider and department-wise performance.
- Monitor payment turnaround time and pending claim aging.
- Identify data quality issues and inconsistencies.
- Develop actionable business recommendations.
- Build an interactive dashboard for monitoring key business KPIs.

## Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data cleaning, validation and exploratory analysis |
| Pandas & NumPy | Data manipulation and analysis |
| SQL | Querying and analyzing claims data |
| SQLite | Database management |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations and measures |
| Excel | Data validation and reporting |
| Markdown | Business documentation |

## Project Workflow

1. **Business Understanding:** Identified business challenges, objectives, stakeholders, and project scope.
2. **Dataset Generation:** Created a synthetic healthcare claims dataset containing 5,000+ records.
3. **Data Cleaning:** Handled duplicate records, missing values, data type inconsistencies, and validation exceptions using Python.
4. **Exploratory Data Analysis:** Examined claim status, denial reasons, insurer performance, department trends, and payment timelines.
5. **SQL Analysis:** Used SQL queries to extract business insights and evaluate claims performance.
6. **Business Documentation:** Prepared BRD, FRD, user stories, acceptance criteria, and process workflows.
7. **Dashboard Development:** Designed an interactive Power BI dashboard with KPI cards, charts, and slicers.
8. **Business Recommendations:** Proposed improvements for insurance verification, denial management, reimbursement tracking, and pending-claim follow-up.

## Key Business Insights

The analysis of the synthetic dataset identified the following findings:

- **Claim Denial Analysis:** Invalid Insurance Details was the most frequently recorded denial/rejection reason, accounting for 210 claims (15.18% of denied and rejected claims).
- **Insurance Provider Performance:** UnitedHealthcare recorded the highest observed denial rate of 17.49% among the listed providers.
- **Department Performance:** Cardiology recorded the highest observed denial rate of 18.89% among the departments.
- **Payment Processing:** Records with an unknown insurance provider had the longest average payment time of 26.19 days.
- **Pending Claims:** Identified 795 pending claims with a combined billed value of 10,284,791.34.
- **Financial Performance:** Identified a billed-to-paid difference of 35,343,269.88, requiring further reconciliation to determine actual outstanding receivables.

*Note: These findings are illustrative results from synthetic data and do not represent actual healthcare organization performance. Monetary units are not specified.*

## Business Recommendations

- Introduce insurance eligibility and patient information validation before claim submission.
- Investigate recurring denial and rejection reasons to identify potential process gaps.
- Review insurer-specific claim requirements and submission procedures.
- Monitor department-level denial trends and improve documentation practices.
- Implement aging-based follow-up procedures for pending claims.
- Improve data quality by reducing missing or unknown insurance information.
- Reconcile billed, approved, denied, rejected, pending, and paid amounts to establish accurate financial reporting.

## Business Analysis Deliverables

- Business Requirements Document (BRD)
- Functional Requirements Document (FRD)
- User Stories and Acceptance Criteria
- Healthcare Claims Process Workflow
- Business Rules and KPI Definitions
- Business Recommendations

## Key Skills Demonstrated

Business Requirement Analysis | Data Cleaning | Data Validation | Exploratory Data Analysis | SQL Querying | Python | Power BI | DAX | KPI Development | Dashboard Reporting | Process Mapping | User Stories | Business Documentation | Data-Driven Decision Making

## Project Outcome

Developed an end-to-end analytical solution that demonstrates how healthcare claims data can be transformed into actionable business insights. The project combines technical analysis with business documentation and process improvement recommendations to support better operational monitoring and informed decision-making.
