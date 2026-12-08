# CRM Sales Performance Dashboard

**Interactive Tableau dashboards that track the full sales funnel, from lead generation to opportunity closure and won revenue.**

---

## Project Overview

This project analyses CRM data across two connected dashboards:

1. **Lead Analysis Dashboard**: how effectively leads are generated, managed and converted.
2. **Opportunity Analysis Dashboard**: how opportunities are performing, which accounts and industries drive revenue, and how win and loss rates look.

Together they give management one view of the sales process, so decisions on follow-ups, channel investment and pipeline focus are based on data.

## Business Problem

Sales leadership had limited visibility into:

- How many leads convert, and where the funnel leaks
- Which industries and lead sources bring the most leads
- Which accounts and industries generate the most won revenue
- Why the loss rate is higher than the win rate
- How actual amounts compare with expected amounts over time

## Objectives

- Measure lead volume, conversion rate and lead quality
- Identify the best and weakest periods for conversion
- Understand lead distribution across status, industry and source
- Track opportunities, win rate, loss rate and won revenue
- Highlight revenue concentration across accounts
- Support data-driven sales and marketing decisions

---

## Dashboard Previews

### Lead Analysis Dashboard
![Lead Analysis Dashboard](images/lead-analysis-dashboard.png)

### Opportunity Analysis Dashboard
![Opportunity Analysis Dashboard](images/opportunity-analysis-dashboard.png)

---

## Key KPIs

### Lead Analysis

| KPI | Value |
|---|---|
| Total Leads | 10,000 |
| Converted Leads | 1,033 |
| Lead Conversion Rate | 10.33% |
| Expected Revenue | $65.06M |
| Average Lead Score | 1.56 |

### Opportunity Analysis

| KPI | Value |
|---|---|
| Total Opportunities | 4,646 |
| Active Opportunities | 1,272 |
| Total Won Revenue | $136.26M |
| Win Rate | 42.77% |
| Loss Rate | 57.23% |

---

## Key Insights

### Lead Analysis
- **Conversion rate dropped in 2021 Q2, but it was a lead volume spike, not a conversion failure.** The rate fell to 3.24% (from a high of 17.86% in 2020 Q3). However, converted leads rose from 102 to 124 while total leads jumped from 571 to 3,832, about 38% of all leads, so the rate was diluted.
- **Those new leads were mostly early stage.** About 84% of the 2021 Q2 leads were in Prospect (2,138) or Nurturing (1,089), and expected revenue per lead was far lower than in 2020 Q3 (about $1,600 vs $10,400).
- **Most leads are stuck in the funnel.** Nurturing holds the largest share (5,303 leads), followed by Prospect (2,154), so follow-up and qualification need attention.
- **Lead volume is concentrated in two industries.** Safety and Security (5,357) and Life Sciences (4,120) dominate lead volume.
- **Inside Sales is the top source.** It brings 2,786 leads, followed by Website (2,195) and Trade Show (1,616). Advertisement is lowest of the top five at 625.
- **2021 Q3 is a partial quarter** (18 leads), so its 11.11% rate should not be compared with other quarters.

### Opportunity Analysis
- **Loss rate (57.23%) is higher than win rate (42.77%)**, which points to room to improve the closing process.
- **Revenue is concentrated in a few accounts.** The top 5 accounts bring in about $55.3M (about 41% of won revenue). PM Countermine & EOD leads at $26.61M, about double Federal Resources ($13.22M).
- **State and Local has the highest win rate (53.83%)**, while **Hospitality is far lower at 7.69%**, the weakest segment to investigate.
- **Biopharma/Pharmaceutical has the largest pipeline** (510 opportunities) but a lower win rate (48.77%), so there is room to win more. State and Local follows with 418.
- **Amount is higher than Expected Amount in every year shown** (for example, 2021: $375M vs $75.59M). The difference should be validated against the business definitions of both measures.
- **Opportunity creation peaked in 2016** (1,300 created, 186 active). Active opportunities then fell to 93 in 2018 and have risen every year since, to 239 in 2021.

> **Note:** Industry categories come from separate lead and opportunity tables, and each chart shows the top 5 only, so industry totals differ between the two dashboards.

---

## Dashboard Components

**Lead Analysis Dashboard**
- KPI cards (Total Leads, Converted Leads, Conversion Rate, Expected Revenue, Avg Lead Score)
- Conversion % by Quarter
- Leads by Status (donut chart)
- Top 5 Leads by Industry
- Top 5 Lead Sources
- Filters: Year of Created Date, Industry, Status

**Opportunity Analysis Dashboard**
- KPI cards (Total Opportunities, Active Opportunities, Total Won Revenue, Win Rate, Loss Rate)
- Top 5 Accounts by Won Revenue
- Win Rate by Industry
- Opportunity by Industry
- Amount vs Expected Amount by Year
- Active vs Total Opportunities
- Filters: Stage, Year of Close Date
- Navigation buttons to switch between the Lead and Opportunity dashboards

---

## Tools & Skills Used

- **Tableau**: dashboard design, calculated fields, filters, navigation
- **Data Visualization**: KPI cards, bar, donut and combo charts
- **Business Analysis**: BRD and FRD documentation, KPI definition, insight generation
- **CRM / Sales Analytics**: lead funnel, conversion, win and loss analysis

---

## Repository Structure

```
CRM-Sales-Performance-Dashboard/
│
├── README.md
├── BRD.md               # Business Requirements Document
├── FRD.md               # Functional Requirements Document
├── images/
│   ├── lead-analysis-dashboard.png
│   └── opportunity-analysis-dashboard.png
├── dashboard/
│   └── CRM_Sales_Dashboard.twbx
└── presentation/
    └── Dashboard_Presentation_Script.md
```

## Documentation

- **BRD (Business Requirements Document):** business problem, objectives, scope, stakeholders and KPIs: [`BRD.md`](BRD.md)
- **FRD (Functional Requirements Document):** dashboard functionality, filters, charts and navigation: [`FRD.md`](FRD.md)

---

## Recommendations

1. Improve follow-up on Nurturing and Prospect leads to move them toward Qualified and Converted.
2. Work the large 2021 Q2 batch of Prospect and Nurturing leads, and track converted lead counts alongside conversion rate so volume spikes do not hide performance.
3. Review the sales closing process to reduce the loss rate, starting with Hospitality (7.69% win rate).
4. Retain top accounts while building revenue from the wider customer base.
5. Compare lead volume with conversion performance by industry before allocating resources.
6. Validate the definitions of Amount and Expected Amount so the gap can be interpreted correctly.

---

## Author

**Neha Somawanshi**

- GitHub: [github.com/somawanshi24](https://github.com/somawanshi24)
- LinkedIn: [linkedin.com/in/neha-somawanshi-791378308](https://www.linkedin.com/in/neha-somawanshi-791378308/)
- Email: nehausomawanshi@gmail.com
