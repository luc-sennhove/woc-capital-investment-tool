# Wasatch Outfitters Collective: Capital Investment Evaluation Tool

**IS 3060 KPMG IS Consulting Challenge · Track E: Financial Analytics & Decision Support · Group 3**

This repository holds the semester's work for our consulting engagement with Wasatch Outfitters Collective (WOC). It follows the six Track E milestones. Each milestone folder holds the course lab that produced it and a README explaining what it shows and how it feeds our recommendation.

## Consulting question

> How should Wasatch Outfitters Collective use financial data and decision support systems to evaluate capital investments and improve location-specific investment decisions?

## The client

WOC is an outdoor recreation and retail company in Salt Lake City with three stores: Downtown SLC, Sandy and Park City. It sells gear and runs rentals, repairs, guided trips and corporate events. It plans to open a fourth location. Its capital investments, including e-bikes, premium skis, tour vans and store remodels, have been approved on managers' experience and intuition, with financial data spread across separate spreadsheets.

## Problem statement

WOC makes expensive capital decisions without a standard financial test, and the data shows the cost of that. **In 2025 WOC made 400 capital investments totaling $11.0M that together lost $693K, and 57% of them lost money** ([Milestone 1](milestone-01-financial-performance-analysis/)). Specifically, WOC has:

- **No ROI test before buying.** Guided tour vans averaged -19.8% ROI and store remodels -15.5%, while high-end skis earned +18.7%.
- **No view by location.** The same asset swings from +75% ROI at Park City to -33% at Downtown SLC, and Sandy's investments averaged -15.4%.
- **No way to compare options** before money is committed, and no tracking of whether a purchase paid off.

## Our recommendation

WOC should adopt a **capital investment evaluation tool**, a decision support system that combines one data model, a standard ROI engine (NPV, IRR and payback against a hurdle rate) and a location-level executive dashboard, so every major purchase is approved on projected return rather than intuition.

We recommend a **90-day pilot on rental gear at Downtown SLC**, built in-house on Power BI, then expansion to Sandy, Park City, vans and fixtures over 6 to 12 months, before the fourth location opens.

## Track E milestones

| # | Milestone | Course lab | Folder | What it contributes |
| --- | --- | --- | --- | --- |
| 0 | Proposal | — | [`milestone-00-proposal/`](milestone-00-proposal/) | Track choice, problem statement, preliminary recommendation, roles and work plan |
| 1 | Financial Performance Analysis | Lab 2: Tableau | [`milestone-01-financial-performance-analysis/`](milestone-01-financial-performance-analysis/) | **WOC Tableau dashboard** on the Track E dataset: ROI by asset type and location, cost vs. profit, revenue vs. maintenance |
| 2 | Decision Support & Business Analysis | Lab 6: Gemini Collaboration | [`milestone-02-decision-support-analysis/`](milestone-02-decision-support-analysis/) | Team capital decision using AI-assisted analysis: integrate separate information into one decision, pilot with exit criteria, verify the AI |
| 3 | Executive Decision Dashboard Prototype | Lab 3: Thunkable | [`milestone-03-executive-dashboard-prototype/`](milestone-03-executive-dashboard-prototype/) | **WOC ROI Calculator** mobile prototype: standard, auditable ROI for any proposed asset, with an asset history |
| 4 | Cloud Analytics Evaluation | Lab 5: Google Cloud | [`milestone-04-cloud-analytics-evaluation/`](milestone-04-cloud-analytics-evaluation/) | Google Cloud VM lab plus a weighted platform evaluation: in-house Power BI (3.85) vs. Cube (3.30) vs. Jirav (3.15) |
| 5 | AI-Assisted Financial Dashboard Prototype | Lab 7: Web page with ChatGPT | [`milestone-05-ai-assisted-dashboard-prototype/`](milestone-05-ai-assisted-dashboard-prototype/) | Three AI-built drafts of a request-and-approval web app: validated intake, KPI dashboard, estimator and automatic finance routing, the same pattern as the WOC tool |
| 6 | Financial Governance & Implementation | Lab 11: Implementation & Change Mgmt | [`milestone-06-governance-and-implementation/`](milestone-06-governance-and-implementation/) | AI oversight rules, 30/90/365-day rollout with success measures, adoption plan and risk register |
| 7 | Vibe-coded prototype | AI-assisted coding (Claude) | [`milestone-07-woc-capital-request-tool/`](milestone-07-woc-capital-request-tool/) | **WOC Capital Request Tool**: NPV, IRR and payback against the hurdle rate using 2025 WOC benchmarks, with a ranked comparison and the full prompt log. Opens in any browser. |
| — | Executive presentation | — | [`presentation/`](presentation/) | The 12-slide recommendation deck |

## How the milestones build to the recommendation

1. **Analyze (M1):** WOC's own data shows which assets and stores lose money.
2. **Decide (M2):** a decision needs integrated information, a capped pilot and verified AI output.
3. **Prototype (M3):** a manager-facing tool that applies the same ROI test to every request.
4. **Choose a platform (M4):** cloud turns up-front cost into a monthly cost, and an in-house Power BI build wins for the pilot.
5. **Build with AI (M5):** an AI-assisted prototype of request intake, a dashboard and approval routing, tested by hand at every draft.
6. **Build the engine (M7):** a working, AI-coded version of the ROI check, tested against hand calculations.
7. **Govern and roll out (M6):** rules for AI, a hurdle rate, training, adoption and risk controls, in phases.

## Supporting labs

Other IS 3060 labs from the semester that informed specific parts of the recommendation:

| Folder | Lab | Used for |
| --- | --- | --- |
| [`supporting-labs/social-media-analytics/`](supporting-labs/social-media-analytics/) | Excel vs. ChatGPT analysis (Sep 6) | AI states wrong numbers confidently, so tested code calculates and AI only explains |
| [`supporting-labs/sql-database/`](supporting-labs/sql-database/) | SQL relational database lab (Sep 27) | How WOC's capital data should be structured and queried by store and asset |
| [`supporting-labs/cybersecurity-incident/`](supporting-labs/cybersecurity-incident/) | Ransomware incident investigation (Nov 15) | Basis for the access-control risks in the risk register |
| [`supporting-labs/ai-strategy-outsourcing/`](supporting-labs/ai-strategy-outsourcing/) | AI prototype and outsourcing decision (Nov 22) | Human-in-the-loop design behind the AI governance rules |

## Team

| Member | Primary responsibility |
| --- | --- |
| Luc Senn Hove | Financial performance analysis (Tableau) and executive dashboard prototype |
| Hayes Deaver | Financial analysis and data |
| Noah Gardinera | AI-assisted prototype |
| Carson Malo | Cloud and cybersecurity risk |
| Brendan Song | Implementation and AI governance plan |

## Note on data

WOC is a fictional client provided for the course, and `woc_track_e_finance.csv` is the course's Track E dataset. Figures marked as estimates (such as SaaS pricing) are our own and are labeled where they appear.
