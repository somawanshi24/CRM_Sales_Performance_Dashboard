# Business Requirements Document (BRD)

**Project:** CRM Sales Performance Dashboard
**Prepared by:** Neha Somawanshi
**Version:** 1.1
**Document type:** Business Requirements Document

---

## 1. Purpose

This document describes the business need, objectives, scope and success measures for the CRM Sales Performance Dashboard. The solution consists of two connected Tableau dashboards, **Lead Analysis** and **Opportunity Analysis**, that give sales management a single view of the funnel from lead generation to won revenue.

## 2. Background

The organisation tracks leads and opportunities in a CRM system. Raw CRM records show individual entries but do not easily answer questions such as how many leads convert, which channels perform best, or why more opportunities are lost than won. Management needs a consolidated, visual and filterable view to answer these questions without manual reporting.

## 3. Business Problem

Sales and marketing leadership has limited visibility into:

- Lead volume, conversion rate and lead quality
- The stage at which leads stall in the funnel
- Which industries and lead sources produce the most leads
- Which accounts and industries produce the most won revenue
- The balance between win rate and loss rate
- How actual opportunity amounts compare with expected amounts over time

## 4. Business Objectives

| ID | Objective |
|----|-----------|
| BO-1 | Measure lead volume, conversion rate, expected revenue and average lead score |
| BO-2 | Identify strong and weak periods for lead conversion |
| BO-3 | Show how leads are distributed by status, industry and source |
| BO-4 | Track opportunities, win rate, loss rate and won revenue |
| BO-5 | Identify revenue concentration across accounts and industries |
| BO-6 | Compare Amount with Expected Amount and track active vs total opportunities over time |
| BO-7 | Support data-driven decisions on follow-up, channel investment and pipeline focus |

## 5. Scope

### In scope
- Lead Analysis Dashboard (KPIs, conversion trend, status, industry and source views)
- Opportunity Analysis Dashboard (KPIs, accounts, industries, amount vs expected, active vs total)
- Interactive filters (Year of Created Date, Industry, Status, Stage, Year of Close Date)
- Navigation between the two dashboards
- Supporting documentation (BRD, FRD) and a short presentation script

### Out of scope
- Changes to the CRM system or data entry processes
- Real-time data refresh and automated alerts
- Predictive modelling or lead scoring model development
- Sales rep level performance tracking

## 6. Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Sales Head / Sales Management | Overall conversion, win/loss and revenue performance |
| Marketing Team | Lead source and industry performance |
| Sales Operations | Funnel health, stuck leads, pipeline monitoring |
| Account Managers | Key account revenue and retention focus |
| Business Analyst (author) | Requirements, design and delivery of the dashboards |

## 7. Business Requirements

| ID | Requirement | Linked Objective | Priority |
|----|-------------|------------------|----------|
| BR-1 | Display total leads, converted leads, lead conversion rate, expected revenue and average lead score | BO-1 | High |
| BR-2 | Show conversion percentage by quarter | BO-2 | High |
| BR-3 | Show the distribution of leads by status | BO-3 | High |
| BR-4 | Show the top 5 industries by lead volume | BO-3 | Medium |
| BR-5 | Show the top 5 lead sources by lead volume | BO-3 | Medium |
| BR-6 | Display total opportunities, active opportunities, total won revenue, win rate and loss rate | BO-4 | High |
| BR-7 | Show the top 5 accounts by won revenue | BO-5 | High |
| BR-8 | Show win rate by industry | BO-5 | Medium |
| BR-9 | Show the number of opportunities by industry | BO-5 | Medium |
| BR-10 | Compare Amount with Expected Amount by year | BO-6 | Medium |
| BR-11 | Compare active opportunities with total opportunities by year | BO-6 | Medium |
| BR-12 | Allow users to filter by year, industry, status and stage | BO-7 | High |
| BR-13 | Allow users to move easily between the Lead and Opportunity dashboards | BO-7 | Low |

## 8. Key Performance Indicators

| KPI | Definition | Value shown |
|-----|------------|-------------|
| Total Leads | Distinct count of Lead ID | 10,000 |
| Converted Leads | Leads with status Converted | 1,033 |
| Lead Conversion Rate | Converted Leads / Total Leads | 10.33% |
| Expected Revenue | Sum of expected revenue on leads | $65.06M |
| Average Lead Score | Average of lead score | 1.56 |
| Total Opportunities | Count of opportunities | 4,646 |
| Active Opportunities | Opportunities still open | 1,272 |
| Total Won Revenue | Sum of amount for won opportunities | $136.26M |
| Win Rate | Won / (Won + Lost) opportunities | 42.77% |
| Loss Rate | Lost / (Won + Lost) opportunities | 57.23% |

## 9. Assumptions

- CRM data is available as a single extract with lead and opportunity records.
- Field definitions (for example Amount vs Expected Amount) are agreed with the business.
- Dashboards are refreshed manually when a new data extract is loaded.
- Users have access to Tableau (Desktop, Server, Public or a shared workbook).

## 10. Constraints

- Charts that show a "Top 5" display only five categories, so totals may not equal the overall KPI.
- Insights depend on the data period covered by the extract.
- Industry categories in the lead and opportunity data come from separate tables, so industry totals differ between the two dashboards.
- The last quarter in the lead data (2021 Q3) is partial, so its conversion rate is not comparable with full quarters.

## 11. Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Unclear definition of Amount vs Expected Amount | Misleading comparison | Validate definitions with business owners |
| Incomplete or inconsistent CRM data (for example missing industry) | Inaccurate counts | Data cleaning and validation before loading |
| Top 5 views hide smaller categories | Missed insights | Provide filters and drill-down where needed |

## 12. Success Criteria

- Stakeholders can see conversion, win/loss and revenue performance in one place without manual reports.
- Weak conversion periods and stalled lead statuses can be identified from the dashboard.
- Management can compare lead volume with conversion performance before allocating resources.
- Dashboards are used in sales review meetings.

## 13. Key Business Insights Expected

- Conversion varies by quarter (high of 17.86% in 2020 Q3, low of 3.24% in 2021 Q2). The 2021 Q2 drop reflects a surge in lead volume (3,832 leads), not fewer conversions, so conversion rate must be read alongside lead counts.
- Most leads sit in Nurturing (5,303) and Prospect (2,154) rather than progressing to conversion.
- Loss rate (57.23%) is higher than win rate (42.77%).
- Won revenue is concentrated in a few accounts, and win rate differs sharply by industry (for example, Hospitality at 7.69% vs State and Local at 53.83%).


