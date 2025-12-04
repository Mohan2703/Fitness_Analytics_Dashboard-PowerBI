# 🏋️‍♂️ Fitness_Analytics_Dashboard-PowerBI

[![Dashboard](https://img.shields.io/badge/Dashboard-%23000000.svg?style=for-the-badge&logo=Codeforces&logoColor=gold)](https://app.powerbi.com/view?r=eyJrIjoiNjI5NGZlM2UtNjI5Ni00MTAwLWI5MGUtZjMwMzVjNTUyZTg0IiwidCI6IjM3MzhkYjE5LTA4MzUtNDhmZS05MjhiLWMxZjI3ZmNkN2Y2NCJ9)
<br>
[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/-mohan-s/) <br>
[![Portfolio](https://img.shields.io/badge/Portfolio-%23000000.svg?style=for-the-badge&logo=firefox&logoColor=#FF7139)](https://www.datascienceportfol.io/mohan_Srinivas)

## Table of Contents
  - [Project Overview](#project-overview)
  - [Problem Statement](#problem-statement)
  - [Project Planning using Star Method](#project-planning-using-star-method)
  - [Data Source](#data-source)
  - [Data Preprocessing \& ETL](#data-preprocessing--etl)
  - [Data Modelling](#data-modelling)
  - [Data Analysis](#data-analysis)
  - [Dashboard](#dashboard)
  - [Findings](#findings)
  - [Tools And Softwares](#tools-and-software)


## Project Overview
<details>
<summary>
$\textsf{\color{blue}{View Problem Statement ➡️}}$
</summary><br>

The **Fitness Dashboard** provides a 360° view of a gym’s **operational, financial, and health performance.**
- It integrates user, payment, and expense data to deliver insights into **membership trends, profitability, and fitness metrics.**
- The dashboard allows users to **interactively analyze data** and even input their own **Height, Weight, and BMI** to visualize personal fitness progress.
- This report helps management make **data-driven decisions** about membership performance, profitability, and expense control.
</details>


## Problem Statement
<details>
<summary>
$\textsf{\color{blue}{View Problem Statement ➡️}}$
</summary><br>

**The Oxemburg Gym aims to automate and visualize key gym performance metrics:**
- Overall Performance: Track total clients, trainers, revenue, expenses, and profit.
- Monthly Trends: Monitor monthly client acquisition, revenue, expenses, and profit comparison.
- Membership Insights: Analyze active, expired, and expiring memberships across tiers (Platinum, Gold, Silver).
- Health Calculations: Compute BMI, BMR, and TDEE using user inputs (age, weight, height, gender, activity).
- Member Profiles: Display complete client details, including personal info, membership status, and assigned trainer.
</details>


## Project Planning using Star Method
<details>
<summary>
$\textsf{\color{blue}{View Stratergy ➡️}}$
</summary><br>

### 📝 S - Situation
The fitness club’s management relied on **manual Excel summaries** to track members, trainers, revenue, and expenses.  
This approach was time-consuming and prone to human error, making real-time insights impossible.

### 🎯 T - Task
- Automate reporting with an interactive Power BI dashboard  
- Centralize member, payment, and expense tracking  
- Include health calculations and membership status visuals  
- Build detailed member profile pages  
### ⚡ A - Action
- Cleaned and standardized datasets in Power Query  
- Built relationships between Users, Payments, Expenses, and Calendar tables  
- Created DAX measures for KPIs (Revenue, Expenses, Profit, Active Members, BMI, BMR)  
- Designed multiple report pages: overview, monthly trends, membership tracking, fitness calculator, and member profiles.
### 🏆 R - Result
- Managers now view key metrics like **profit, member count, and renewals instantly**  
- Dashboard automated manual tracking — saving several hours monthly  
- Membership insights improved retention by identifying expiring users early  
- Health calculators added personalized value for clients  

</details>


## Data Source
<details>
<summary>
$\textsf{\color{blue}{View Data Source ➡️}}$
</summary><br>

> DataSource is from **Excel** file(Dataset.xlsx) consists of three main tables:
> 1. **Users** – Contains personal and membership details of each member.
> 2. **Payments** – Tracks payment transactions made by users.
> 3. **Expenses** – Records operational and facility-related expenses.
</details>


## Data Preprocessing & ETL
<details>
<summary>
$\textsf{\color{blue}{View PreProcssing Steps ➡️}}$
</summary><br> 

**ETL performed in Power Query within Power BI**

1. Imported the **Users** sheet from Excel.  
2. Promoted headers and corrected data types.  
3. Removed the old `Status` column.  
4. Added a new calculated `Status` column:
   ```m
   if [MembershipEnd] = null or 
      (Date.From([MembershipStart]) <= Date.From(DateTime.LocalNow()) and 
       Date.From([MembershipEnd]) >= Date.From(DateTime.LocalNow())) 
   then "Active" 
   else "Expired"
   ```
5. Standardized membership names (Silver → Gold → Platinum hierarchy).
6. Prepared clean tables for model and DAX development.
</details>


## Data Modelling
<details>
<summary>
$\textsf{\color{blue}{View Modelling ➡️}}$
</summary><br>

**A Calendar Table was created using `JoinDate` from the `Users` table for time intelligence.**

<img width="600" height="430" alt="Image" src="https://github.com/user-attachments/assets/e0b9e7bb-eecf-4eb2-8e7f-864e0b697b67" /> <br>

- `Calendar[Date] → 1 : * → Expenses[Date]`
- `Calendar[Date] → 1 : * → Payments[PaymentDate]`
- `Users[UserID] → 1 : 1 → Payments[UserID]`

**Purpose:**
- Enables dynamic time-based KPIs and trend analysis (monthly, quarterly, yearly)
- Ensures accurate data aggregation across revenue and expenses
- Supports consistent DAX calculations for KPIs like profit, growth, and member retention
</details>


## Data Analysis
<details>
<summary>
$\textsf{\color{blue}{Power BI: View Created Dax Measures, Columns, Tables ➡️}}$
</summary><br>

**Measures:**
```
1. Total Revenue = SUM(Payments[Amount])
2. Total Expenses = SUM(Expenses[Amount])
3. Net Profit = [Total Revenue] - [Total Expenses]
4. Profit Margin % = DIVIDE([Net Profit], [Total Revenue])
5. Total Members = DISTINCTCOUNT(Users[UserID])
6. Average BMI = AVERAGE(Users[BMI])
7. Total Members = DISTINCTCOUNT(Users[UserID])
8. Active Members % = DIVIDE([Active Members], [Total Members])
```

**Calculated Columns:**
```
1. Join Month = FORMAT(Users[JoinDate], "mmm")
2. Membership Duration = DATEDIFF(Users[MembershipStart], Users[MembershipEnd], DAY)
3. BMI Category = IF(Users[BMI] < 18.5, "Underweight", IF(Users[BMI] < 25, "Normal", "Overweight"))
```
**⚙️ User Input Parameters (What-If Analysis):**
- The dashboard includes interactive input parameters that allow users to simulate and visualize personalized health metrics:
```
| Parameter       | Description               | Purpose                              |
| --------------- | ------------------------- | ------------------------------------ |
| **Height (cm)** | User-defined height input | Used to calculate personalized BMI   |
| **Weight (kg)** | User-defined weight input | Allows tracking weight change impact |
| **BMI Goal**    | User-defined target BMI   | Compares actual vs target progress   |
```
- 💡 These parameters are linked to dynamic DAX measures that instantly update visuals such as:
  - BMI category gauge
  - Ideal weight comparison chart
  - Health progress cards
- This interactivity enhances user engagement and provides an individualized experience within the dashboard.

**For More Measures Refer [This](MetaData.csv)**
</details>


## Dashboard
<details>
<summary>
$\textsf{\color{blue}{View Images ➡️}}$
</summary>

> ### 1. Home
> <a href="https://app.powerbi.com/view?r=eyJrIjoiNjI5NGZlM2UtNjI5Ni00MTAwLWI5MGUtZjMwMzVjNTUyZTg0IiwidCI6IjM3MzhkYjE5LTA4MzUtNDhmZS05MjhiLWMxZjI3ZmNkN2Y2NCJ9 " target="_blank"> <img width="650" height="400" alt="Image" src="https://github.com/user-attachments/assets/4d03b585-4820-4c15-9fb1-9c8b5de49c1f" /></a>

> ### 2. Overall 
> - Displays KPIs: Total Clients, Trainers, Revenue, Expenses, Profit
> - Monthly trend visuals for Revenue vs Expenses and Profit comparison
>
> <img width="600" height="430" alt="Image" src="https://github.com/user-attachments/assets/61dbafc3-eed2-4969-88a4-b5546b7a95d1" /> <br>

> ### 3. Fitness Calculator
> - Calculates BMI, BMR, and TDEE from input fields
>
> <img width="600" height="430" alt="Image" src="https://github.com/user-attachments/assets/92b80b70-58fd-4c44-91b7-77db48761bd5" /> <br>

> ### 4. Member Profile
> - Detailed page with personal, membership, and progress data
> - Tracks Active, Expired, and Upcoming renewals by membership tier
>
> <img width="600" height="430" alt="Image" src="https://github.com/user-attachments/assets/1bd16b2f-c2c6-4f53-a78e-eee86d1dd38c" /> <br> 
</details>

## Findings
<details>
<summary>
$\textsf{\color{blue}{View Findings ➡️}}$
</summary><br>

- 📆 Revenue shows consistent growth across months, with a clear increase after new member enrollments.
- 🏋️‍♀️ Gold membership has the highest share of users and contributes the largest revenue portion.
- 💪 Users can simulate their BMI to track progress or set new goals dynamically.
- 💸 Expenses peak during equipment upgrades and training events.
- 📈 Profit margin remains stable despite rising operational costs.
- 🧑‍🏫 Trainer performance varies across membership types, indicating targeted improvement areas.
- 💰 Revenue growth observed in Q2 with stable profit margins
- 🏋️ Active members exceed 85%, showing strong engagement
- 📅 Most new memberships start between January–March
- 📆 Revenue has shown steady month-on-month growth.
</details>


## Tools And Software
<details>
<summary>
$\textsf{\color{blue}{View Tools ➡️}}$
</summary><br>

- **Power BI Desktop** → Data modeling and visualization
- **Tools** → Advanced DAX, calculated columns, custom color models, Data Transformation
- **DAX** → KPI Measures and calculated columns
- **Excel/CSV** → Raw dataset & preprocessing
- **Icons/Images** → For visual representation in dashboard
</details>
