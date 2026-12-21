
# 📊 Business Requirements & Data Model

## 1. Business Context

BizGrow AI – Marketing & Budget Intelligence is designed to address the challenges faced by small businesses in managing marketing investments and evaluating campaign effectiveness.

The initial business use case focuses on a women's boutique that uses multiple marketing channels, including Instagram and WhatsApp, to promote products, engage customers and generate sales.

The business requires a structured approach to evaluate marketing performance, understand competitor activities and make informed budget allocation decisions.

**Core Business Need:** Connect marketing performance with financial intelligence to improve the effectiveness of marketing investments.

---

## 2. Business Requirements

### 2.1 Business Objectives

The solution aims to:

1. Monitor marketing campaign performance across channels.
2. Measure the return generated from marketing investments.
3. Identify high-performing and underperforming campaigns.
4. Analyse competitor pricing, promotions and market activities.
5. Evaluate marketing budget utilisation.
6. Recommend potential budget reallocations.
7. Generate AI-powered explanations to support business decisions.

### 2.2 Key Business Challenges

| Business Challenge | Required Solution |
|---|---|
| Limited campaign visibility | Centralised campaign performance analysis |
| Difficulty measuring marketing returns | ROAS calculation and interpretation |
| Inefficient channel allocation | Identification of stronger and weaker campaigns |
| Limited competitor visibility | Competitor pricing and threat analysis |
| Manual budget decisions | Automated reallocation recommendations |
| Difficulty interpreting data | AI-generated business insights |

---

## 3. Functional Requirements

### FR-01: Campaign Performance Analysis

The system should:

- Retrieve campaign-level marketing data.
- Analyse campaign spend and revenue.
- Calculate Return on Ad Spend (ROAS).
- Compare performance across marketing campaigns.
- Identify the strongest and weakest-performing campaigns.
- Generate understandable performance insights.

### FR-02: Competitor Intelligence

The system should:

- Capture competitor information.
- Monitor promotional activities.
- Compare competitor pricing with our pricing.
- Calculate price gaps.
- Assess competitor threats.
- Provide competitor-related insights for business analysis.

### FR-03: Marketing Budget Intelligence

The system should:

- Evaluate campaign performance before recommending budget changes.
- Identify potential sources of budget reallocation.
- Identify channels or campaigns that may benefit from additional investment.
- Recommend the amount to be moved.
- Explain the business rationale behind each recommendation.
- Consider the overall marketing budget constraint.

### FR-04: AI-Powered Analysis

The system should:

- Interpret structured business data.
- Generate campaign performance summaries.
- Explain competitor-related observations.
- Provide contextual budget recommendations.
- Present insights in a clear and business-friendly format.

---

## 4. Non-Functional Requirements

| Requirement | Description |
|---|---|
| Automation | Reduce repetitive manual analysis |
| Accuracy | Maintain consistency in calculations |
| Scalability | Allow additional campaigns and competitors |
| Maintainability | Use structured datasets and workflows |
| Transparency | Provide reasons behind recommendations |
| Usability | Present insights in an understandable format |
| Human Oversight | Keep final budget decisions with the business owner |

---

## 5. Data Model Overview

BizGrow AI uses structured business data maintained in Google Sheets and processed through n8n workflows.

The solution is organised around three key datasets:

1. Campaign Metrics
2. Competitor Metrics
3. Budget Reallocation Recommendations

### 5.1 Campaign Metrics Dataset

**Purpose:** Evaluate the financial performance of individual marketing campaigns.

The dataset supports campaign-level analysis across different marketing channels.

Key business information includes:

| Data Element | Purpose |
|---|---|
| Campaign ID | Unique campaign identification |
| Campaign Name | Identifies the marketing campaign |
| Channel | Instagram, WhatsApp, etc. |
| Marketing Spend | Investment in the campaign |
| Revenue Generated | Revenue attributed to the campaign |
| ROAS | Measures marketing return |
| Performance Status | Helps identify campaign performance |

**Example Campaign Performance:**

| Campaign | Channel | ROAS |
|---|---|---:|
| Story Boost Daily | Instagram | 1.80 |
| Repeat Buyer Nudge | WhatsApp | 27.00 |
| Festive Saree Reel | Instagram | 1.44 |
| VIP Repeat Buyers | WhatsApp | 23.33 |

*The figures above represent illustrative campaign examples from the BizGrow project.*

### 5.2 Competitor Metrics Dataset

**Purpose:** Monitor competitor activities and evaluate potential competitive threats.

The competitor dataset contains the following fields:

| Field | Description |
|---|---|
| competitor_id | Unique competitor identifier |
| name | Competitor business name |
| promotion_details | Details of competitor promotions |
| price_point | Competitor product price |
| our_price | Our corresponding product price |
| social_engagement | Observed competitor social engagement |
| date_seen | Date when competitor information was captured |
| price_gap_pct | Percentage difference in pricing |
| competitor_threat | Assessed competitive threat level |

**Business Application:**

The dataset helps the boutique understand competitor pricing, promotional activities and social engagement.

It provides additional context for marketing decisions and competitive positioning.

### 5.3 Budget Reallocation Dataset

**Purpose:** Capture proposed marketing budget movements based on campaign performance and business requirements.

The recommendation dataset includes:

| Field | Description |
|---|---|
| realloc_id | Unique reallocation recommendation ID |
| spend_id | Reference to the related marketing spend |
| from_channel | Source channel for budget movement |
| to_channel | Destination channel for budget movement |
| amount_moved | Recommended amount to reallocate |
| expected_repeat_lift | Expected improvement in repeat-business performance |
| reason | Explanation supporting the recommendation |

**Illustrative Reallocation Records:**

| Reallocation ID | Amount Moved |
|---|---:|
| R202501 | ₹600 |
| R202502 | ₹2,000 |

These examples demonstrate how proposed marketing spend movements are recorded with supporting business explanations.

---

## 6. Key Financial & Marketing KPIs

### 6.1 Return on Ad Spend (ROAS)

ROAS measures the revenue generated for every rupee invested in advertising.

**Formula:**

ROAS = Revenue Generated / Advertising Spend

**Example:**

If a campaign generates ₹27,000 in revenue against an advertising spend of ₹1,000:

ROAS = 27,000 / 1,000 = 27x

This means the campaign generates ₹27 in revenue for every ₹1 spent on advertising.

### 6.2 Marketing Budget

The initial marketing budget defined in the project requirements is:

**₹30,000**

This budget acts as the base reference for evaluating marketing investments and budget reallocation opportunities.

### 6.3 Campaign Performance Comparison

Campaigns are compared using ROAS to identify relative performance.

- Higher ROAS indicates stronger revenue generation relative to advertising spend.
- Lower ROAS indicates weaker revenue generation relative to advertising spend.
- ROAS should be interpreted alongside campaign objectives, spend levels and business context.

---

## 7. Business Rules & Decision Logic

BizGrow AI follows a structured decision-making approach.

| Rule ID | Business Rule |
|---|---|
| BR-01 | Campaign performance is evaluated using campaign-level metrics. |
| BR-02 | ROAS is used to compare marketing campaign efficiency. |
| BR-03 | The strongest and weakest campaigns are identified using performance analysis. |
| BR-04 | Competitor pricing and promotional information provide additional market context. |
| BR-05 | Budget reallocation recommendations should consider campaign performance. |
| BR-06 | Total recommended budget movements must respect the available budget constraint. |
| BR-07 | Every reallocation recommendation should include a business justification. |
| BR-08 | AI recommendations support, rather than replace, human decision-making. |

---

## 8. Data Flow & Business Intelligence Process

The solution follows the process below:

**Step 1 – Data Collection**

Campaign and competitor information is maintained in Google Sheets.

**Step 2 – Data Processing**

n8n retrieves and processes the structured business data.

**Step 3 – Performance Analysis**

Campaign metrics, including ROAS, are evaluated.

**Step 4 – Competitor Analysis**

Competitor pricing, promotions and threat indicators are assessed.

**Step 5 – Budget Intelligence**

Campaign performance and budget information are used to generate potential reallocation recommendations.

**Step 6 – AI Interpretation**

AI models generate contextual explanations and business insights.

**Step 7 – Decision Support**

The business owner reviews the findings and decides on the appropriate marketing actions.

---

## 9. Data Governance & Control Considerations

To maintain reliable business intelligence, the solution should consider:

- Consistent campaign and competitor identifiers.
- Validation of spend and revenue information.
- Consistent reporting periods.
- Prevention of duplicate records.
- Validation of budget movements.
- Traceability of recommendations.
- Human review before implementing budget changes.

**Recommended Enhancement:** Introduce a reporting-period or month field in the campaign dataset to enable historical performance comparisons and monthly budget analysis. This is a proposed improvement to the current data structure.

---

## 10. Expected Business Outcomes

The business requirements and data model provide the foundation for:

- Structured marketing performance measurement.
- Better visibility into campaign efficiency.
- Improved competitor awareness.
- More informed budget allocation.
- Automated business intelligence.
- Financially oriented marketing decisions.

---

## 11. Conclusion

The BizGrow AI data model connects campaign performance, competitor intelligence and budget recommendations into a structured business intelligence solution.

By combining financial analysis, workflow automation and AI-powered interpretation, the project demonstrates how technology can support practical business and financial decision-making.

---

**Document Owner:** Bhakti Solanki

**Project:** BizGrow AI – Marketing & Budget Intelligence

**Domain:** Finance | AI | Workflow Automation

