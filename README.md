# Business Insights 360 — Cross-Functional Analytics for AtliQ Hardwares

> **AtliQ is making money at the product level (36.5% gross margin) but still posting a net loss (−6.6%). The problem isn't how much it sells — it's cost and forecasting. North America is the weakest region, at −13.7% net profit.**

A Power BI report covering the Finance, Sales, Marketing, Supply Chain, and Executive views of AtliQ Hardwares — a global computer-hardware company that sells through retailers, direct channels, and distributors. The goal was to move the business off Excel-and-intuition reporting and onto one self-serve tool that answers, for every team: where are we making money, where are we losing it, and how good is our demand forecasting? *(All figures in USD, millions. Reporting year: FY2021.)*

## Background & Overview

AtliQ grew fast across global markets but ran its reporting on spreadsheets and gut feel — and got caught out by losses, especially after expanding in the Americas. Leadership needed a clearer picture across all functions.

This project delivers that picture through five connected views:

- **Finance** — the full profit-and-loss story
- **Sales** — performance by customer and country
- **Marketing** — profitability and performance by product and region
- **Supply Chain** — how accurate the demand forecasts are
- **Executive** — a single top-level summary for leadership

## Executive Summary

For FY2021, AtliQ posted **$823.8M in net sales** at a **36.5% gross margin** — but a **net loss of −6.6%** (roughly −$54.7M). The gap between a healthy gross margin and a negative bottom line points to a cost problem, not a sales problem. **North America** is the biggest drag at −13.7% net profit, and demand forecasting is systematically under-predicting sales at major accounts, causing lost sales through stock-outs. The sections below break each of these down.

## Insights Deep-Dive

**1. The loss sits below the gross-margin line.**
Gross margin is a healthy 36.5%, and every product segment is margin-positive (~36%). But net profit is −6.6%, driven by operational expense. This is a cost-and-operations issue, not a pricing or product-mix one.

**2. North America is the worst-performing region.**
NA posts −13.7% net profit on $177.9M of net sales — strong sales, poor profit conversion. LATAM is the only region with positive net profit (+6.2%); APAC (−7.5%) and EU (+1.4%) sit in between.

**3. Forecasting is under-predicting demand.**
Overall forecast accuracy is 80.2%, but several large customers — Amazon, BestBuy, Costco — are flagged **Out of Stock** with negative net error. In plain terms: the forecast expected less than customers actually wanted, so shelves ran empty and sales were lost.

## Recommendation

Before chasing more top-line growth, AtliQ should focus on two things:

1. **Fix the cost structure in North America**, where the P&L turns negative despite strong sales. That region is where profit is leaking fastest.

- **Owner**: NA Regional Finance Lead, with Operations
- **Expected impact**: Moving NA from −13.7% toward breakeven would close most of AtliQ's overall −6.6% net loss, since NA is the single largest drag identified
- **Metric to track**: NA Net Profit % (quarterly)

2. **Close the forecasting gaps at its biggest accounts** (Amazon, Costco), where out-of-stock events show demand is being under-forecast.

- **Owner**: Demand Planning / Supply Chain, with the named account leads
- **Expected impact**: Reduces stock-out-driven lost sales at these accounts without any change to pricing
- **Metric to track**: Forecast Accuracy % at named-account level (currently 80.2% overall)

The lever here is better margin conversion and inventory accuracy — not selling more.

## Caveats & Assumptions

- Sales data is loaded through December 2021; any months after that are out of scope.
- Confidential fields in the underlying dataset are masked, as this is a training/simulated version of the company's data.
- Figures are point-in-time for FY2021 and would shift as newer data is loaded.

## Data Structure

The report is built on a Snowflake schema, where some lookup tables are themselves broken into smaller reference tables. This model has four layers:

- Core dimensions describe the business: dim_customer, dim_market, dim_product, dim_date.

- Calculated dimensions are smaller lookup tables split out from the core ones — sub_zone (from dim_market), category (from dim_product), fiscal_year (from dim_date) — so slicers and visuals can filter at just that level without pulling in every column of the parent table.

- Fact tables hold the actual transactions: fact_actuals_estimates (real sales and estimates) and fact_forecast_monthly (forecast numbers).

- Cost and price allocation tables feed the P&L build: gross_price, manufacturing_cost, freight_cost, pre_invoice_deductions, post_invoice_deductions, and Operational Expenses — each one joined in by product, market, and fiscal year.

There's also a dedicated Key Measures table that holds all the DAX measures (kept separate from any data table, which is standard best practice), plus a few supporting tables for the target comparison, market share, and a what-if parameter (Target Gap Tolerance) that drives an interactive slider.

## Tools & Skills

Power BI · DAX (dynamic benchmark / last-year / target switching, time intelligence) · Power Query · star-schema data modeling · profit-and-loss analysis · performance-matrix and top-N analysis · stakeholder-oriented dashboard design

## Screenshots

**Home / Navigation** — overview of all views and how to use the report
![Home](home.png)

**Finance View** — P&L statement and net-sales trend vs. benchmark
![Finance View](finance-view.png)

**Sales View** — key metrics by customer and country, net sales vs. gross margin
![Sales View](sales-view.png)

**Marketing View** — product category performance and regional net-profit breakdown
![Marketing View](marketing-view.png)

**Supply Chain View** — forecast accuracy and stock-out/excess-inventory risk by customer
![Supply Chain View](supply-chain-view.png)

**Executive View** — consolidated top-level summary across all functions
![Executive View](executive-view.png)

---

*The data is from a simulated but realistic company (AtliQ Hardwares); confidential fields are masked.*
