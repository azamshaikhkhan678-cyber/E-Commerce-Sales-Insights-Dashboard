# E-Commerce Sales Insights Dashboard

## Objective
Analyze e-commerce sales, profit, category and product performance, regional revenue, payment preferences and monthly trends in Power BI.

## Project files
- `data/ecommerce_sales_sample.xlsx` — 360 synthetic order records plus KPI guide.
- `data/ecommerce_sales_sample.csv` — CSV version of the sample data.
- `powerbi/DAX_Measures.dax` — starter DAX measures.
- `docs/project_interview_notes.md` — explanation and build checklist.
- `images/dashboard_mockup_reference.png` — AI-generated design reference only.

## Important
The data is synthetic. The dashboard image is an illustrative mockup; its displayed numbers are not calculated from the included dataset and it is not a real Power BI screenshot or `.pbix`. Build and validate your own report in Power BI Desktop before submitting it as completed work.

## Build steps
1. Open Power BI Desktop → Home → Get data → Excel.
2. Load `data/ecommerce_sales_sample.xlsx`, sheet `Sales Data`.
3. Create the Date table from the DAX file and relate Date[Date] to Sales Data[Order_Date].
4. Add the measures in `powerbi/DAX_Measures.dax`.
5. Create KPI cards, category and region charts, monthly trend, top products and payment mode visuals.
6. Add slicers for Region, Category, Customer Segment and Order Date.
7. Save your actual report as `powerbi/Ecommerce_Sales_Insights.pbix`.
8. Capture a genuine screenshot of your report for submission.

Suggested GitHub repository: `E-Commerce-Sales-Insights-Dashboard`
