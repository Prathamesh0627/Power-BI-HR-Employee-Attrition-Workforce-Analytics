# HR Employee Attrition & Workforce Analytics

A four-page Power BI dashboard that helps HR leaders understand **who is leaving, why they leave, how attendance and overtime look, and how pay, performance and promotions relate to retention**.

- **File:** `HR_Employee_Attrition___Workforce_Analytics.pbix`
- **Tool:** Power BI Desktop (report page size 1280 × 720, base theme CY26SU02)
- **Fonts:** Georgia page titles

---

## Dashboard Pages

### 1. Executive HR Overview
A high-level snapshot of the workforce.
<img width="1337" height="737" alt="1_Executive HR Overview" src="https://github.com/user-attachments/assets/05acdce2-81fa-4695-b6a2-7ebdd41590a3" />


- **KPI cards:** Total Headcount, Active Employees, Attrited Employees, Attrition Rate, Avg Performance Rating
- **Headcount by Department** (clustered bar: total vs. active)
- **Headcount by Location** (clustered column: total, active, attrited)
- **Employee share by Department** (pie chart)
- **Slicer:** Gender

### 2. Attrition & Retention Analysis
Digs into the drivers behind employee exits.
<img width="1333" height="752" alt="2_Attrition   Retention Analysis" src="https://github.com/user-attachments/assets/9c0d23cd-8e54-4c3f-b966-78b6a78c0a0f" />


- **KPI cards:** Total Attrited, Attrition Rate, Overtime Attrition Rate, Avg Tenure of Attrited
- **Top Exit Reasons** (bar)
- **Monthly Exits Trend in 2025** (area, with Attrition Rate in tooltips)
- **Attrition Rate by Work-Life Balance & Job Satisfaction** (column)
- **Attrition Rate by Overtime & Business Travel** (clustered column)
- **Attrition Rate by Job Level** (column)
- **Slicer:** Department

### 3. Attendance & Punctuality (2025)
Tracks attendance behavior and overtime load.
<img width="1337" height="743" alt="3_Attendance   Punctuality (2025)" src="https://github.com/user-attachments/assets/3246590f-916b-4797-8c90-37c03fb30d8c" />


- **KPI cards:** Total Attendance Logs, Late Arrival Rate, WFH Share %, Avg Hours Worked, Total Overtime Hours
- **Attendance Status Breakdown** (bar)
- **Monthly Overtime Hours & Late Arrival %** (line + column combo)
- **Overtime Hours by Department** (pie)
- **Monthly summary table** (overtime hours, late arrival rate, avg hours worked, attendance logs)
- **Slicers:** Job Role, Location

### 4. Compensation, Performance & Career Growth
Links pay and growth to performance and retention.
<img width="1332" height="745" alt="4_Compensation, Performance   Career Growth" src="https://github.com/user-attachments/assets/051bcc5b-d3e4-4481-af4d-18963aa8605e" />


- **KPI cards:** Base Salary, Annual Bonus, Increment %, Promotions Count, Avg Performance Rating
- **Compensation & Increment by Department** (clustered bar)
- **Performance vs. Salary scatter** (performance rating × avg base salary, colored by attrition status, sized by training hours, one point per department)
- **Performance Rating vs. Promotion & Stagnation** (years since last promotion by rating)
- **Average Base Salary Trend by Change Reason** (area)
- **Base Salary share by Department** (donut)
- **Slicer:** Department

---

## Data Model

The model has **three tables**:

| Table | Contents (fields used in the report) |
|---|---|
| `employees` | `employee_id`, `department`, `job_role`, `job_level`, `location`, `gender`, `attrition`, `termination_date`, `exit_reason`, `overtime`, `business_travel`, `work_life_balance`, `performance_rating`, `promotions_count`, `years_since_last_promotion`, `training_hours_last_year` |
| `attendance` | `employee_id`, `date`, `status`, plus all of the report's calculated measures (see below) |
| `salary` | `base_salary`, `annual_bonus`, `increment_pct`, `effective_date`, `change_reason` |

Power BI's automatic date hierarchies are used on `termination_date`, `attendance.date` and `salary.effective_date`.

### Measures

These DAX measures are used across the pages. They live in the `attendance` table:

`Total Headcount` · `Active Employees` · `Attrited Employees` · `Attrition Rate` · `Overtime Attrition Rate` · `Avg Tenure of Attrited` · `Avg Tenure (Yrs)` · `Avg Performance Rating` · `Current Base Salary Avg` · `Total Attendance Logs` · `Late Arrival Rate` · `WFH Share %` · `Avg Hours worked` · `Total Overtime Hours`

> The formulas are stored in the compressed data model, so open the file in Power BI Desktop (Model view / Modeling tab) to see the exact DAX.

---

## Key Questions the Report Answers

- What is our overall headcount and attrition rate, and how does it vary by department and location?
- What are the top reasons employees leave, and when do exits peak?
- Do overtime, business travel, work-life balance or job level raise attrition risk?
- How do late arrivals, WFH usage and overtime hours change month to month?
- Are higher performers paid more, promoted sooner or more likely to stay?

---

## How to Use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `HR_Employee_Attrition___Workforce_Analytics.pbix`.
3. Use the page tabs along the bottom to move between the four views.
4. Use the slicers on each page (Gender, Department, Job Role, Location) to filter the visuals.
5. Click a chart element to cross-filter the other visuals on that page.

**Refreshing data:** the file was created in Power BI's cloud authoring experience and the data is stored inside the model. To connect a different source, use **Home → Transform data** and update the three source queries (`employees`, `attendance`, `salary`).

---

## Project Structure

```
HR_Employee_Attrition___Workforce_Analytics.pbix   # Report + data model
README.md                                          # This file
```

---

## Notes

- Attendance and trend pages focus on the **2025** period (per page and visual titles).
- Table relationships were not stored as auto-detected, so confirm them in Model view if you modify the model.
