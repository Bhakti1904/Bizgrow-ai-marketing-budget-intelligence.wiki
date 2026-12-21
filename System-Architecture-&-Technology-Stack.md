
# 🏗️ System Architecture & Technology Stack

## 1. Architecture Overview

BizGrow AI follows a workflow-driven architecture that integrates business data, financial analytics, AI-powered interpretation and automated recommendations.

The solution uses Google Sheets as the primary business data source and n8n as the workflow orchestration platform.

AI capabilities are incorporated through LLM APIs to interpret business information and generate meaningful insights.

The architecture is designed to connect three important business intelligence areas:

- Campaign Performance Analysis
- Competitor Intelligence
- Marketing Budget Intelligence

**Architecture Objective:** Transform structured marketing and financial data into actionable business recommendations through automation and AI.

---

## 2. High-Level System Architecture

The overall architecture follows this sequence:

**DATA SOURCE → WORKFLOW AUTOMATION → BUSINESS ANALYSIS → AI INTELLIGENCE → RECOMMENDATIONS**

### Architecture Diagram

```mermaid
flowchart TD
    A["Google Sheets<br/>Business Data"]
    
    A --> B["n8n Workflow Automation"]

    B --> C["Campaign Metrics"]
    B --> D["Competitor Metrics"]
    
    C --> E["Workflow 1<br/>Channel Analyst"]
    D --> E
    
    E --> F["Performance Insights<br/>ROAS & Campaign Analysis"]
    
    F --> G["Workflow 2<br/>Budget Strategist"]
    A --> G
    
    G --> H["Budget Reallocation<br/>Recommendations"]
    
    H --> I["AI-Powered<br/>Business Insights"]
    
    I --> J["Decision Support<br/>for Business Owner"]
```

---

## 3. Core Architecture Components

### 3.1 Data Management Layer – Google Sheets

Google Sheets acts as the central business data management layer.

It maintains structured information required by the automation workflows.

**Key Data Areas:**

| Data Area | Business Information |
|---|---|
| Campaign Data | Campaign names, channels, spend and revenue |
| Competitor Data | Competitor pricing, promotions and engagement |
| Budget Data | Marketing budget and spend information |
| Reallocation Data | Proposed budget movements and recommendations |

**Purpose:**

- Maintain structured business information.
- Provide input to n8n workflows.
- Store campaign and competitor information.
- Maintain recommendation outputs.
- Support business analysis.

### 3.2 Workflow Orchestration Layer – n8n

n8n acts as the central automation and orchestration platform.

It connects Google Sheets with business logic and AI services.

**Key Responsibilities:**

- Retrieve campaign and competitor records.
- Process structured business data.
- Execute calculations and business rules.
- Connect with AI services.
- Generate analytical outputs.
- Update relevant Google Sheets records.

**Why n8n?**

n8n allows multiple business processes to be connected through visual workflows, reducing repetitive manual activities and making the solution easier to maintain.

---

## 4. AI & Intelligence Layer

BizGrow AI incorporates Large Language Model (LLM) capabilities to interpret structured business information and generate contextual insights.

### 4.1 Groq API

**Purpose:** LLM inference for AI-powered business analysis.

Potential applications within the solution include:

- Interpreting campaign performance.
- Generating business-friendly summaries.
- Explaining performance observations.
- Supporting recommendation narratives.

### 4.2 Google Gemini AI

**Purpose:** AI-assisted interpretation and content generation.

Potential applications include:

- Analysing business information.
- Generating contextual insights.
- Supporting structured business recommendations.

The actual model used depends on the configuration of the respective n8n workflow.

**Important:** AI-generated insights complement the underlying financial calculations. Financial metrics and budget constraints should be calculated and validated using explicit business logic.

---

## 5. Workflow Architecture

BizGrow AI is organised around two primary business intelligence workflows.

### Workflow 1 – Channel Analyst

**Objective:** Understand marketing campaign performance and identify opportunities for improvement.

**Process:**

1. Retrieve campaign information from Google Sheets.
2. Process campaign-level records.
3. Calculate or evaluate campaign performance metrics.
4. Compare campaigns using ROAS.
5. Identify stronger and weaker-performing campaigns.
6. Incorporate competitor intelligence where relevant.
7. Generate AI-assisted campaign insights.
8. Present findings for business review.

**Key Output:**

- Campaign performance insights.
- ROAS analysis.
- Identification of high-performing campaigns.
- Identification of underperforming campaigns.
- Business recommendations.

### Competitor Intelligence

Competitor information provides additional market context for campaign and budget decisions.

**Process:**

1. Retrieve competitor information.
2. Review pricing and promotional activities.
3. Evaluate price gaps.
4. Assess competitor threat indicators.
5. Generate relevant competitor observations.

**Key Output:**

- Competitor pricing insights.
- Promotional activity observations.
- Competitive threat indicators.

### Workflow 2 – Budget Strategist

**Objective:** Generate marketing budget reallocation recommendations based on campaign performance and business requirements.

**Process:**

1. Retrieve available marketing budget information.
2. Review campaign performance insights.
3. Identify potential budget sources and destinations.
4. Determine proposed reallocation amounts using business rules.
5. Generate supporting business explanations.
6. Record recommendations in the reallocation dataset.
7. Present recommendations for human review.

**Key Output:**

- Proposed budget movements.
- Source and destination channels.
- Recommended reallocation amounts.
- Expected repeat-business impact.
- Supporting business rationale.

---

## 6. Technology Stack

| Technology | Layer | Role in BizGrow AI |
|---|---|---|
| n8n | Automation | Workflow orchestration |
| Google Sheets | Data Management | Business data storage |
| Groq API | AI Intelligence | LLM inference |
| Google Gemini | AI Intelligence | AI-assisted analysis |
| JavaScript | Business Logic | Calculations and data processing |
| GitHub | Documentation | Project documentation and version control |

---

## 7. End-to-End Data Flow

The solution follows the sequence below:

| Stage | Activity | Technology |
|---|---|---|
| 01 | Business data collection | Google Sheets |
| 02 | Data retrieval | n8n |
| 03 | Campaign performance analysis | n8n / JavaScript |
| 04 | Competitor analysis | n8n / Business Rules |
| 05 | AI-powered interpretation | Groq API / Gemini |
| 06 | Budget reallocation analysis | n8n / JavaScript |
| 07 | Recommendation generation | n8n / AI |
| 08 | Recommendation storage | Google Sheets |
| 09 | Business review | Human decision-maker |

---

## 8. Financial & Business Logic

The architecture separates financial calculations from AI-generated explanations.

### Campaign Performance

ROAS is calculated using:

**ROAS = Revenue Generated / Advertising Spend**

This allows campaigns to be compared based on revenue generated relative to marketing investment.

### Budget Reallocation

The initial marketing budget defined for the project is ₹30,000.

The reallocation process evaluates:

- Existing campaign performance.
- Potential sources of budget reduction.
- Potential destination channels.
- Recommended amounts.
- Expected business impact.

The proposed budget movements should remain within the available budget and be reviewed before implementation.

### AI Interpretation

AI supports the interpretation of calculated metrics by explaining:

- Why a campaign may be performing well or poorly.
- What competitor observations may mean.
- Why a budget movement is being recommended.

AI does not independently determine financial results or override budget constraints.

---

## 9. Controls & Validation

To improve the reliability of the solution, the architecture considers the following controls:

| Control Area | Validation |
|---|---|
| Data Quality | Validate missing or incorrect input values |
| Financial Accuracy | Verify campaign spend and revenue |
| ROAS Calculation | Check division and zero-spend cases |
| Budget Control | Validate available budget before reallocation |
| Data Integrity | Maintain consistent campaign identifiers |
| AI Output | Review recommendations for relevance |
| Human Approval | Require business review before executing changes |

---

## 10. Architecture Benefits

The proposed architecture supports:

1. **Automation:** Reduces repetitive manual analysis.
2. **Financial Visibility:** Connects marketing investment with campaign returns.
3. **Scalability:** Supports additional campaigns and competitor records.
4. **Decision Support:** Converts business data into understandable insights.
5. **Integration:** Connects business data with AI and automation services.
6. **Transparency:** Separates calculated financial metrics from AI interpretation.

---

## 11. Future Architecture Enhancements

Potential future improvements include:

- Interactive Power BI marketing dashboards.
- Automated monthly performance reporting.
- Historical campaign trend analysis.
- Advanced customer segmentation.
- Predictive marketing budget optimisation.
- Integration with additional business data sources.
- Improved approval and audit tracking for budget recommendations.

---

## 12. Conclusion

BizGrow AI demonstrates how financial understanding, AI capabilities and workflow automation can be integrated into a practical business intelligence solution.

By connecting Google Sheets, n8n, JavaScript and AI services, the architecture establishes a structured approach to analysing marketing performance, monitoring competitors and supporting budget allocation decisions.

**The ultimate objective is to move from manual marketing reporting towards intelligent, financially informed business decision support.**

---

**Document Owner:** Bhakti Solanki

**Project:** BizGrow AI – Marketing & Budget Intelligence

**Technology Focus:** n8n | Google Sheets | Groq API | Google Gemini | JavaScript

**Domain:** Finance | Artificial Intelligence | Workflow Automation
