# IS 3060 KPMG Consulting Challenge: Group Project Proposal

**Track E: Finance · Group 3**

## Section 1: Team Information

| Field | Response |
| --- | --- |
| Team Name | Group 3 |
| Team Members | Luc Senn Hove, Hayes Deaver, Noah Gardinera, Spencer Ferries, Carson Malo, Brendan Song |
| Selected Project Track | Track E: Finance |
| GitHub Repository URL | https://github.com/luc-sennhove/team3project |

## Section 2: Track Selection and Problem Statement

**Problem Statement.** Wasatch Outfitters Collective has been making expensive capital decisions — purchasing gear fleets, vehicles, and store fixtures across three locations — based on intuition rather than data. There is no standardized process for evaluating whether a proposed asset purchase will generate an acceptable return, no visibility into which location is getting the most out of its existing assets, and no model to compare investment alternatives before committing capital. The result is a company that is growing in revenue but has no reliable way to know whether its capital is being deployed effectively or whether it is quietly destroying value through poor asset allocation.

**Why Track E.** Our team selected the Finance track because it sits at the intersection of the business problem we find most consequential — capital misallocation — and the analytical skills we are actively building as finance students. The other tracks address real problems, but most of them are operational or technical in nature. Track E asks a fundamentally different question: is WOC investing its money correctly? That question requires financial modeling, not just process documentation, and it is the type of question that finance and strategy professionals are expected to answer throughout their careers. Building a real ROI framework for a realistic client, even a fictional one, is more valuable preparation for that career than completing a generic dashboard or cybersecurity checklist.

**Preliminary Recommendation.** WOC should implement a standardized capital investment evaluation tool — combining a structured data model, a scenario-based ROI calculator, and a location-specific forecasting dashboard — so that its executive team can make asset purchase decisions based on projected NPV and payback period rather than intuition.

## Section 3: Team Roles and Responsibilities

| Team Member | Primary Role | Responsibilities |
| --- | --- | --- |
| Luc Senn Hove | Financial Modeling (Lab 1) | Create financial models to forecast growth and needs |
| Hayes Deaver | Financial Consultant (Lab 2) | Analyze financial models and datasets in order to improve financial decision-making |
| Noah Gardinera | Vibe-Coding (Lab 4) | Develop and test a prototype that calculates NPV, IRR, and payback period for WOC's potential investments |
| Spencer Ferries | Business Systems and Financial Analyst (Lab 3) | Create an investment interface for the executive team showing projections and comparing potential scenarios |
| Carson Malo | Lab 5 | Creating a virtual machine in Google Cloud |
| Brendan Song | Implementation and AI Governance Plan (Lab 6) | Develop a 6-12 month implementation plan for the financial tool, including how AI will be used responsibly |

## Section 4: Preliminary Work Plan

| Lab | Week | What Our Team Plans to Produce |
| --- | --- | --- |
| Lab 1: Tableau Dashboard & Business Strategy | 2 | A Tableau dashboard visualizing WOC's capital expenditure history across its three locations, highlighting which asset categories (rental gear, vehicles, retail fixtures) have the highest and lowest implied ROI based on available revenue and cost data. This becomes our baseline evidence for where investment decisions are currently weakest. |
| Lab 2: Database Logic & Solution Concept | 4 | A SQL schema that models WOC's capital purchases, asset lifetimes, revenue attribution by location, and depreciation schedules. We will write queries to surface location-specific ROI and use this data structure to define the inputs our financial forecasting tool will require. |
| Lab 3: Wix Prototype & Cloud Evaluation | 6 | A Wix prototype of a capital investment dashboard interface for WOC's executive team, showing how they would input a proposed purchase, see projected ROI by location, and compare scenarios. Paired with a cloud platform evaluation comparing two to three SaaS financial modeling tools on cost, usability, and fit for a company WOC's size. |
| Lab 4: Vibe-Coding Backend Prototype | 8 | A lightweight coded prototype (Python or JavaScript) that accepts asset cost, expected useful life, and location-specific revenue inputs and outputs NPV, IRR, and simple payback period. This gives WOC a working proof-of-concept for the ROI engine underlying our recommendation. |
| Lab 5: Cybersecurity Risk Register | 10 | A risk register identifying the top cybersecurity and data governance risks introduced by our proposed financial tool — specifically: unauthorized access to sensitive capital and revenue data, vendor risk from any third-party SaaS platform, and data integrity risks if inputs are manipulated. Each risk will include likelihood, impact, and a mitigation recommendation. |
| Lab 6: Implementation & AI Governance Plan | 12 | A phased six-to-twelve month implementation roadmap for deploying our capital ROI tool at WOC, including staff training, data migration from existing spreadsheets, and milestone checkpoints. An AI governance section will define where AI-assisted forecasting is appropriate versus where human CFO-level review is required before a capital decision is made. |

**Critical Dependency.** Lab 2 (the SQL schema) is the most critical dependency in our chain. The data structure we define in Week 4 — how we model asset cost, location attribution, revenue, and depreciation — directly determines what inputs our Lab 4 prototype can accept and what metrics our Lab 3 Wix dashboard can display. If the schema is underspecified or the data relationships are wrong, every downstream artifact will be built on a flawed foundation. Our contingency: if the schema proves harder than expected, we will simplify by scoping to a single asset category (rental gear only) and a single location, then expand from there rather than trying to model everything at once and delivering something broken.

## Section 5: Individual Learning Goals

### Luc Senn Hove

My long-term goal is real estate development, which means I need to get good at one thing: evaluating whether a capital investment will actually return more than it costs. Track E is the most direct path to that — building an ROI model for WOC is structurally the same as underwriting a real estate deal. The skill I want to walk away with is financial modeling in a structured data environment, moving past spreadsheet intuition toward something repeatable and defensible.

### Hayes Deaver

I am interested in becoming a financial analyst because I enjoy turning financial data into real-world recommendations for businesses. Track E connects to this goal because it thoroughly involves analyzing financial data, evaluating investments, and then communicating findings to executives. Through this project I hope to get better at analyzing and presenting financial data and recommendations, in order to better influence decision-makers.

### Noah Gardinera

I am interested in entrepreneurship and financial management because I want to own and grow businesses. Track E will help me learn how to use financial data to decide whether an investment is worth the cost. Through this project, I hope to improve my coding and financial analysis skills so I can make smarter investment decisions and better manage business resources.

### Spencer Ferries

I am interested in business systems and financial analytics because I enjoy keeping things well organized. A clean house or well-planned schedule gives me lots of satisfaction, so building a well-oiled system that allows our executive team to easily compare and view different numbers seems quite rewarding. Focusing on the Wix prototype will teach me how technology can organize a company's operations to optimize its financial performance. I hope this project allows me to better understand how to design a practical system to evaluate my team's investments based on cost, functionality, how scalable they are, and the business value in the long term.

### Carson Malo

For me my interests and studies are focused on the fields of accounting and finance. I enjoy the analytical and problem solving nature while the allure of being where decisions are made has kept me going. I hope to learn skills in this class that further this pursuit and make me as an individual a more desirable employee.

### Brendan Song

I am interested in finance and investing. I chose Track E because I want to better understand how financial data and technology can be used to make smarter investment decisions. Through this project, I hope to improve my ability to analyze investments and learn how AI can be used responsibly to support financial decision-making.
