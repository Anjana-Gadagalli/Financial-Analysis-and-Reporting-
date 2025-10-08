# Financial Analysis & Reporting in Power BI

A comprehensive, interactive Power BI solution that delivers financial statements, KPI tracking, and variance analysis with DAX-driven measures for actionable insights across periods and business units.

## Overview
This project focuses on reliable financial modeling and clear, executive-ready reporting using Power BI, pairing structured statements with exploratory analytics to reveal trends and anomalies in revenue, costs, and margins. It emphasizes a clean data model, finance-aligned DAX, and time-aware comparisons suitable for monthly and quarterly reviews, including fiscal calendars such as April–March.

## Key features
- Profit & Loss statement with hierarchical categories for revenue, COGS, operating expenses, and margins.
- Adaptable visuals that support diverse datasets and filters for flexible analysis at entity, region, or product levels.
- DAX-driven measures for totals, margins, period deltas, and variance (actual vs budget vs forecast).
- Drill-down and drill-through paths from summary KPIs to detailed line items for diagnostics.

## Report pages
- Executive Overview: High-level KPIs, trends, and quick indicators for decision-makers.
- Profit & Loss: Matrix view of categories, margins, and period comparisons for profitability assessment.
- Variance Analysis: Actual vs budget and forecast views with variance bars or waterfall breakdowns.
- Detail Explorer: Transaction-level analysis with drill-through from categories or accounts.

## Data model and DAX
- Star schema with fact tables (transactions) linked to dimensions (date, account, entity, cost center), enabling robust time intelligence.
- Core measures (examples): Total Revenue, COGS, Gross Profit, Operating Income, Net Income, YoY %, Variance %, and Variance Amount.
- Ratio set (examples): Gross Margin, Operating Margin, Current Ratio, Working Capital Days, aligned to management reporting practices.

## Interactivity and navigation
- Slicers for period, entity, region, product/service line, and scenario (actual/budget/forecast).
- Drill-through from KPIs and matrix rows to details while preserving filter context.
- Consistent bookmarks and page navigation for a guided analytics flow.

## Outcomes
- Faster monthly/quarterly close reporting through standardized measures and automated refresh.
- Improved decision speed via clear variance storytelling and trend diagnostics across periods.
- Higher confidence from consistent KPI definitions and reproducible filter states.

## How to use
- Open the Power BI file, verify data source connections, and refresh to populate the model.
- Review the Executive Overview, then drill to P&L, and use Variance Analysis to pinpoint drivers.
- Adjust slicers for time, entity, and scenario to benchmark performance and validate insights.

## Screenshot
https://github.com/Anjana-Gadagalli/Financial-Analysis-and-Reporting-/blob/main/Financial%20Analysis%20%26%20Reporting.png
