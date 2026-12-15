# Workforce Retirement Analysis (Pewlett-Hackard)

**Business question:** How many employees will retire soon, in which roles, and who could mentor their replacements?

**Answer:** About **64% of the workforce** is approaching retirement, much of it in senior roles. The company needs a hiring plan for those titles and a mentorship program to pass on their knowledge before they leave.

**Tools:** PostgreSQL · pgAdmin · SQL (joins, `DISTINCT ON`, filtering, aggregation) · ERD design

## Data model

I designed a 6-table employee database (employees, titles, salaries, departments, department managers, department employees) and mapped the relationships before writing any queries.

![Entity relationship diagram](EmployeeDB.png.png?raw=true)

## Findings

### 1. Retiring employees by title
I joined employee and title history, kept only each person's current title, and counted retirement-age employees by role.

![Retiring titles](Unique%20Titles.png?raw=true)

### 2. Mentorship candidates
I filtered current employees by birth year to find people who are eligible to mentor incoming hires.

![Mentorship eligibility](Mentorship%20Eligibility.png?raw=true)

## Recommendation
- Prioritize hiring plans for the senior titles with the most upcoming retirements.
- Launch the mentorship program now, while senior staff can still train their replacements.
- Next step: break retirements down by department to show managers where the gaps hit first.

## Files
- `schema.sql`: table definitions
- `queries.sql`: analysis queries
- `Pewlett-Hackard-Analysis-Folder/`: source data and query outputs
