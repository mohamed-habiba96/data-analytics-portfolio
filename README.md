# Data Analytics Portfolio - Mohamed Habiba

Junior data analyst in Alexandria, Egypt. I work in Power BI, SQL, Power Query and Excel, and this repository describes the two projects I have built end to end.

## Projects

### 1. Retail Sales and Profitability Dashboard

**The question.** Sales totals say how much a business sold, not where the profit comes from. This dashboard was built to show which sales channels and which product categories actually carry the margin.

**The data.** A large retail sales dataset with product, region, channel, revenue and cost fields.

**What I built in Power Query.** The transformation layer: cleaning and structuring the source data, handling data types, and preparing the product, region, channel, revenue and cost fields so they could be modelled.

**The Power BI model.** A data model on top of that clean layer, with the sales, cost and product fields related so the measures and slicers work off one set of definitions.

**DAX measures.** Revenue trend, profit margin and category performance.

**What the dashboard answers.** It compares distribution channels against each other and shows which product categories bring in the most margin. Slicers and drill-through let someone filter to the view they need without rebuilding the report.

### 2. Employee Attrition Dashboard

**The question.** An attrition number on its own does not tell an HR team where to act. This dashboard was built to show where attrition concentrates, not only the total.

**The data.** HR records covering demographics, tenure, salary bands and department turnover.

**What I built in Power Query and Excel.** The records were not ready to report on, so I cleaned and reshaped them first: consistent fields, types and categories that the dashboard could filter on.

**The Power BI model and DAX.** Dynamic KPIs built over the reshaped HR data, so the same measures respond to whatever the user filters.

**What the dashboard answers.** An executive view of attrition that can be filtered by department, job role and performance tier, so the reader can see which groups lose people fastest.

![Employee Attrition Dashboard](images/attrition-dashboard.jpg)

*The published dashboard: headcount and attrition KPIs, primary attrition reasons, employees by regional branch, and attrition and salary by department. Figures come from a public HR analytics dataset, not real company data.*

**Also public:** [adidas-us-sales-analysis](https://github.com/mohamed-habiba96/adidas-us-sales-analysis) - a Jupyter notebook with the analysis code in it, working through a public Adidas US sales dataset in pandas and matplotlib.

## Tools used

- **Power BI** - data model, DAX measures, slicers, drill-through
- **Power Query** - extraction, cleaning, type handling, reshaping
- **SQL** - queries, joins and aggregations for reporting
- **Excel** - pivot tables, dynamic formulas, XLOOKUP

## Contact

Mohamed Amin Habiba
[linkedin.com/in/mohamedhabiba1996](https://linkedin.com/in/mohamedhabiba1996)

