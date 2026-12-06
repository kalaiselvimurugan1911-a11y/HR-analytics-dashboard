# HR Analytics Dashboard | Power BI

An interactive Human Resources (HR) analytics dashboard built with **Microsoft Power BI** using an HR dataset. The project explores employee demographics, attrition, job satisfaction, salary, and work experience to demonstrate how data visualization can support HR reporting.

## Project Overview

This project uses employee-level data to examine workforce composition and attrition-related patterns. The Power BI report (`DASHBOARD.pbix`) is included with the dataset (`HR_Analytics.csv`) and separate KPI icon images.

## Dashboard Highlights

- **Total Employees** — overall employee count.
- **Active Employees** — employees who have not left the organization, based on the dataset's attrition field.
- **Attrition Count** — employees marked as having left.
- **Attrition Rate** — proportion of employees marked as having left.
- **Average Age** — average employee age.
- **Average Experience** — employee experience summary.
- **HR Analysis** — explore fields such as department, job role, job satisfaction, monthly income, overtime, and years at the company.

*The values shown in the report depend on the calculations and filters configured in the Power BI file.*

## Repository Contents

```text
hr-analytics-dashboard-powerbi/
├── README.md
├── DASHBOARD.pbix
├── HR_Analytics.csv
└── HR_Analytics_Separate_Icons/
    ├── total_employees.png
    ├── active_employees.png
    ├── attrition_count.png
    ├── attrition_rate.png
    ├── average_age.png
    └── average_experience.png
```

## Dataset

The `HR_Analytics.csv` file contains **1,480 records** and fields including:

- Employee details: `EmpID`, `Age`, `AgeGroup`, `Gender`, `MaritalStatus`
- Work details: `Department`, `JobRole`, `JobLevel`, `BusinessTravel`, `OverTime`
- Satisfaction: `EnvironmentSatisfaction`, `JobSatisfaction`, `RelationshipSatisfaction`, `WorkLifeBalance`
- Compensation: `DailyRate`, `HourlyRate`, `MonthlyIncome`, `SalarySlab`, `Salary Hike %`
- Experience: `TotalExperience(Years)`, `YearsatCompany`, `YearsinCurrentRole`, `YearsSincePromotion`, `YearsWithCurrManager`
- Attrition: `Attrition`

## Tools & Technologies

- **Microsoft Power BI Desktop** — data modelling and dashboard development
- **CSV dataset** — employee data source
- **PNG images** — KPI card icons

## How to Open the Dashboard

1. Download or clone this repository.
2. Open `DASHBOARD.pbix` in Microsoft Power BI Desktop.
3. If Power BI requests a data source, point it to `HR_Analytics.csv` in the downloaded repository folder.
4. Refresh the data if needed.
5. Explore the report and its available filters.

## Skills Demonstrated

- HR data analysis
- Power BI dashboard development
- Data visualization and KPI reporting
- Exploring employee attrition and satisfaction
- Working with CSV data
- Presenting workforce information through interactive reports

## Future Enhancements

- Add department and job-role slicers if not already present.
- Compare attrition across departments, age groups, and overtime status.
- Add clear definitions for each KPI and validate measures against the source data.
- Include a short insights section based on verified dashboard findings.

## Author

**Kalaiselvi M**  
Information Technology Student | Aspiring Data Analyst

- **GitHub:** https://github.com/kalaiselvimurugan1911-a11y

## Data Privacy

Before publishing this repository publicly, review the dataset's license and source. Avoid publishing personal or confidential employee information. The dataset contains employee identifiers and workforce-related attributes; share it only if you have permission and it is appropriate to do so.

---

*Created for learning and practicing Power BI, HR analytics, and data visualization.*
