# HR Attrition Analysis for Adecco India (Power BI)

## About the Project

This is a Power BI project I did as part of my data analytics course. Adecco India (a software company in the case study) was losing a lot of employees, mostly junior staff in the Sales team. My job was to analyse their HR data, find out why people are leaving and suggest what the company can do to keep them.

The case study was provided by Jobaaj as part of my course.

## Requirements

The case study gave me 20 questions (10 basic and 10 medium), each with a hint on how to solve it. Some examples:

* What is the overall attrition rate and which department has the highest?
* What is the average age and income of people who left?
* Does gender, marital status, overtime, training or stock options affect attrition?
* What are the top three factors linked to attrition?
* Is job satisfaction or performance related to age, tenure, work life balance or promotions?

I tried to follow every hint exactly, so if a hint said PivotTable I used a matrix with a rate table, and if it said scatter plot with a trendline I made exactly that.

## Dataset

IBM HR Analytics Employee Attrition dataset from Kaggle. It has 1,470 employees and 35 columns like age, department, job role, income, overtime, satisfaction scores and whether the employee left or not. This is a public dataset used for learning, not real company data.

## Tools and Technologies

* **Power BI Desktop** for the dashboard
* **Power Query** for cleaning and transforming the data
* **DAX** for measures, correlation and the t test
* **Excel** for the first look at the data

## Process

1. **Data cleaning:** Checked for duplicates and blanks (there were none), fixed data types, trimmed text and checked that values like years in current role were never more than years at the company.
2. **Data preparation:** Added an Attrition Flag (1 for left, 0 for stayed), text labels for the rating columns and groups for age, tenure, income, distance and training.
3. **DAX measures:** Created Total Employees, Employees Left, Attrition Rate, averages, correlation measures, a gender t test and a correlation table for finding the top factors.
4. **Dashboard:** Built four pages for the 20 questions using cards, matrices, tables, bar charts and scatter plots with trend lines. I kept the visuals for each question next to each other, added borders and sized the tables to fit their rows so the pages look clean.
5. **Slicers:** Added slicers for Department, Gender, Job Role, Age Group and Over Time at the top of the four question pages. They are synced, so a selection on one page carries over to the other pages.
6. **Drill through:** Added a Department Details page. Right click any department to see its attrition by job role, job level, overtime and tenure, plus a list of people who left.

## Dashboard Preview

**Basic Questions 1 to 5**
![Basic questions 1 to 5](HR_1.png)

**Basic Questions 6 to 10**
![Basic questions 6 to 10](HR_2.png)

**Medium Questions 1 to 5**
![Medium questions 1 to 5](HR_3.png)

**Medium Questions 6 to 10**
![Medium questions 6 to 10](HR_4.png)

**Department Details (Drill Through)**
![Department details](HR_5.png)

## Key Insights

* Overall attrition is **16.12%** (237 out of 1,470 employees).
* **Sales** has the highest attrition at **20.63%**.
* People who left were younger (33.6 vs 37.6 years) and earned about **30% less**.
* Employees doing **overtime** leave three times more (30.5% vs 10.4%). In Sales it goes up to **37.5%**.
* The top three factors are **total working years, job level and years in current role**, meaning junior and less experienced staff leave the most.
* **Single** employees leave at 25.5%, almost double married and divorced employees.
* Employees with **no stock options** leave at 24.4% compared to 9.9% for those who have them.
* Low job involvement means high attrition (33.7% at the lowest level vs 9.0% at the highest).
* Employees in their **first two years** leave the most (29.8%).
* Gender, age, tenure, work life balance and promotions showed little or no effect on satisfaction or performance.

## Recommendations

* Reduce overtime, especially in the Sales team.
* Give at least basic stock options to junior employees.
* Set up mentoring and a clear career path for new joiners in their first two years.
* Review the salaries of the lowest paid group.
* Run engagement programs for employees with low job involvement.
* Make sure everyone gets some training every year.

## Future Improvements

* Add exit interview data.
* Predict which employees may leave.
* Track attrition month by month.

## How to Use

Download the .pbix file and the Excel file, keep them in the same folder and open the .pbix in Power BI Desktop. If refresh shows an error, go to Transform data, then Data source settings, then Change Source, and select the Excel file.

Use the slicers at the top of each page to filter the results. To open the Department Details page, right click a department in any department chart or table and choose Drill through. In Power BI Desktop, use Ctrl and click on the back arrow to return.

## Author

**Manisha Mali**

LinkedIn: [www.linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)
