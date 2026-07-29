````markdown
📊 Tableau Sales Dashboard

Business Questions Addressed

- Which salespersons contribute the highest overall revenue across regions?
- How have total sales changed over time, and are there any seasonal trends?
- Which chocolate products generate the highest share of revenue?
- Which countries achieve the highest total sales performance?

---

Data Source

- Connected **Product Sales Data.xlsx** to Tableau Desktop.
- Verified the dataset and prepared it for visualization.

---

Visualizations Created

1. Sales by Country
- **Chart Type:** Bar Chart
- **X-Axis:** Country
- **Y-Axis:** Amount
- **Title:** Sales by Country

2. Share by Brand
- **Chart Type:** Pie Chart
- **Legend:** Brand
- **Measure:** Amount
- **Title:** Share by Brand

3. Top 10 Sales Persons
- **Chart Type:** Column Chart
- **X-Axis:** Amount
- **Y-Axis:** Sales Person
- **Title:** Top 10 Sales Persons
- Applied a **Top 10 Filter** to display only the highest-performing salespersons.

4. Sales Trend for 2022
- **Chart Type:** Line Chart
- **X-Axis:** Month
- **Y-Axis:** Amount
- **Title:** Sales Trend for 2022

---

Business Summary KPIs

The following KPI cards were created:

- **Amount**
- **Boxes Shipped**
- **Shipment Count**

Calculated Field

Shipment Count

```text
COUNT([data])
```

---

Dashboard Design

- Created a dashboard using **Floating Layout**.
- Added all visualizations to a single interactive dashboard.
- Arranged charts and KPI cards for a clean and user-friendly layout.

---

Interactive Filter

Configured **Sales by Country** as a **Global Filter** by enabling **Use as Filter**.

This allows users to click on any country in the **Sales by Country** chart and automatically filter all other dashboard visualizations based on the selected country.
````
