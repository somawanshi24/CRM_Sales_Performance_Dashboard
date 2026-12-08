# Functional Requirements Document (FRD)

**Project:** CRM Sales Performance Dashboard
**Prepared by:** Neha Somawanshi
**Version:** 1.1
**Related document:** [Business Requirements Document](BRD.md)

---

## 1. Introduction

This document specifies the functional requirements for the CRM Sales Performance Dashboard, built in Tableau. It translates the business requirements in the BRD into dashboard functions, data fields, calculations, filters and navigation.

## 2. System Overview

The solution contains two dashboards:

1. **Lead Analysis Dashboard**: lead generation, status, source and conversion
2. **Opportunity Analysis Dashboard**: opportunity outcomes, revenue and pipeline

Both share the same layout: a title banner, a CRM logo panel with filters, a row of KPI cards, and a set of charts. A button on each dashboard links to the other.

## 3. Data Requirements

### 3.1 Lead data

| Field | Description |
|-------|-------------|
| Lead ID | Unique identifier of a lead |
| Created Date (Lead) | Date the lead was created (used for year and quarter) |
| Status | Converted, Disqualified, MQL, Nurturing, Prospect, Qualified, SQL, Untouched |
| Industry (Lead) | Industry of the lead |
| Lead Source | Inside Sales, Website, Trade Show, Webinar, Advertisement, etc. |
| Lead Score | Numeric score of lead quality |
| Expected Revenue | Expected revenue linked to the lead |

### 3.2 Opportunity data

| Field | Description |
|-------|-------------|
| Opportunity ID | Unique identifier of an opportunity |
| Account | Customer account name |
| Industry | Industry of the account |
| Stage | Current stage (for example Won, Lost, Active stages) |
| Created Date | Date the opportunity was created |
| Close Date | Date the opportunity closed |
| Amount | Opportunity amount |
| Expected Amount | Probability-weighted expected amount |

> **Note:** Lead and opportunity industries come from separate tables, and each industry chart shows the top 5 only, so industry counts differ between the two dashboards.

## 4. Calculated Fields

| Measure | Logic |
|---------|-------|
| Total Leads | `COUNTD([Lead ID])` |
| Converted Leads | `COUNTD(IF [Status] = "Converted" THEN [Lead ID] END)` |
| Lead Conversion Rate (%) | `[Converted Leads] / [Total Leads]` |
| Average Lead Score | `AVG([Lead Score])` |
| Expected Revenue | `SUM([Expected Revenue])` |
| Total Opportunities | `COUNTD([Opportunity ID])` |
| Active Opportunities | Count of opportunities whose stage is open |
| Total Won Revenue | `SUM(IF [Stage] = "Won" THEN [Amount] END)` |
| Win Rate (%) | Won opportunities / (Won + Lost opportunities) |
| Loss Rate (%) | Lost opportunities / (Won + Lost opportunities) |

> Formulas show the intended logic. Adjust field and stage names to match the actual data source.

## 5. Functional Requirements: Lead Analysis Dashboard

| ID | Component | Functional Requirement | Business Req. |
|----|-----------|------------------------|---------------|
| FR-L1 | KPI cards | Show Total Leads, Converted Leads, Lead Conversion Rate (%), Expected Revenue and Avg Lead Score, updating with filters | BR-1 |
| FR-L2 | Conversion % by Quarter | Bar chart with quarter on the x-axis and conversion % on the y-axis, labels on each bar | BR-2 |
| FR-L3 | Leads by Status | Donut chart of lead counts by status, with total leads in the centre and a status colour legend | BR-3 |
| FR-L4 | Top 5 Lead by Industry | Horizontal bar chart of distinct Lead ID count by industry, sorted descending, limited to top 5 | BR-4 |
| FR-L5 | Top 5 Lead Source | Horizontal bar chart of leads by source, sorted descending, limited to top 5 | BR-5 |
| FR-L6 | Filters | Year of Created Date (slider), Industry (dropdown), Status (checklist), applied to all charts | BR-12 |
| FR-L7 | Navigation | An "Opportunity" button opens the Opportunity Analysis Dashboard | BR-13 |

## 6. Functional Requirements: Opportunity Analysis Dashboard

| ID | Component | Functional Requirement | Business Req. |
|----|-----------|------------------------|---------------|
| FR-O1 | KPI cards | Show Total Opportunities, Active Opportunities, Total Won Revenue, Win Rate (%) and Loss Rate (%), updating with filters | BR-6 |
| FR-O2 | Top 5 Accounts by Won Revenue | Horizontal bar chart of won revenue by account, sorted descending, top 5 | BR-7 |
| FR-O3 | Win Rate by Industry | Horizontal bar chart of win rate by industry, top 5 | BR-8 |
| FR-O4 | Opportunity by Industry | Horizontal bar chart of opportunity count by industry, top 5 | BR-9 |
| FR-O5 | Amount vs Expected Amount by Year | Side-by-side bars of Amount and Expected Amount for each year, with a legend | BR-10 |
| FR-O6 | Active vs Total Opportunities | Combination chart: bars for total opportunities and a line for active opportunities by year of created date | BR-11 |
| FR-O7 | Filters | Stage (dropdown) and Year of Close Date (slider), applied to the dashboard | BR-12 |
| FR-O8 | Navigation | A "Lead" button opens the Lead Analysis Dashboard | BR-13 |

## 7. Filter and Interaction Behaviour

| Filter | Type | Applies to |
|--------|------|------------|
| Year of Created Date (Lead) | Slider | All Lead dashboard views |
| Industry (Lead) | Single-value dropdown with (All) | All Lead dashboard views |
| Status | Multi-select checklist with (All) | All Lead dashboard views |
| Stage | Dropdown with (All) | Opportunity dashboard views |
| Year of Close Date | Slider | Opportunity dashboard views |

Additional behaviour:
- Hovering over a chart element shows a tooltip with the exact value.
- Changing a filter refreshes all KPI cards and charts on that dashboard.
- Each "Top 5" chart is sorted from highest to lowest.

## 8. User Interface Requirements

- Consistent orange and teal colour theme across both dashboards.
- Title banner at the top of each dashboard.
- KPI cards on the top row with an icon and a clear label.
- Filters grouped in the left panel.
- Data labels shown on bars and key points.
- Layout readable on a standard desktop screen.

## 9. Non-Functional Requirements

| Area | Requirement |
|------|-------------|
| Performance | Dashboards load and respond to filters within a few seconds for the dataset size |
| Usability | A non-technical manager can read the dashboards without training |
| Accuracy | KPI values reconcile with the source data |
| Maintainability | Calculated fields are named clearly so they can be updated |
| Refresh | Data refreshed by loading a new extract into the workbook |

## 10. Validation and Acceptance Criteria

| ID | Criterion |
|----|-----------|
| AC-1 | Lead KPIs show 10,000 total leads, 1,033 converted leads and a 10.33% conversion rate with all filters set to (All) |
| AC-2 | Opportunity KPIs show 4,646 total opportunities, 1,272 active, $136.26M won revenue, 42.77% win rate and 57.23% loss rate |
| AC-3 | Win rate and loss rate add up to 100% |
| AC-4 | Every filter changes the dashboard views it applies to |
| AC-5 | Navigation buttons open the correct dashboard |
| AC-6 | Top 5 charts are sorted in descending order |

## 11. Open Points

- Confirm the business definition of Amount and Expected Amount, since Amount is higher than Expected Amount in every year shown.
- Confirm which stages count as "Active" for active opportunities.
- Confirm whether win and loss rate should exclude active opportunities.
- Check the opportunity count behind Hospitality's 7.69% win rate to confirm it is not a very small sample.
- Confirm whether 2021 Q3 is a partial quarter (18 leads). If so, consider excluding it or marking it as partial in Conversion % by Quarter.
- Consider adding converted lead counts next to Conversion % by Quarter, since the 2021 Q2 drop (3.24%) came from a lead volume surge (3,832 leads) while converted leads rose (102 to 124).
