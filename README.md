# Wasatch Outfitters Collective: Capital Investment Evaluation Tool

**IS 3060 KPMG IS Consulting Challenge · Track E: Finance · Group 3**

This repository holds the semester's work for our consulting engagement with Wasatch Outfitters Collective (WOC). Each milestone folder contains the lab artifact that fed the next step, ending in our final executive recommendation.

## Consulting question

> How should WOC use data to evaluate capital investments and forecast location-specific ROI?

## The client

WOC is an outdoor recreation and retail company in Salt Lake City with three stores: Downtown SLC, Sandy and Park City. It sells gear and runs rentals, repairs, guided trips and corporate events. Revenue is growing, but its internal systems have not kept up.

## Problem statement

WOC makes expensive capital decisions (rental gear fleets, vehicles and store fixtures across three locations) based on intuition rather than data. There is:

- **No ROI test before buying.** No hurdle rate, NPV or payback check is applied to a proposed purchase.
- **No view by location.** Leadership cannot see which store gets the most out of the assets it already has.
- **No way to compare options.** Competing purchases cannot be weighed side by side before money is committed.

WOC is growing in revenue, but it has no reliable way to know whether its capital is earning a return or quietly losing value through poor allocation.

## Our recommendation

WOC should adopt a **standard capital investment evaluation tool** so that every major purchase is approved on projected NPV and payback period, not intuition. The tool has three parts: a structured data model, a scenario-based ROI engine, and a location-level dashboard.

We recommend starting with a **90-day pilot on rental gear at Downtown SLC**, then expanding to Sandy, Park City, vehicles and fixtures over 6 to 12 months.

## Repository map

Folders are in the order the work was completed. Each folder has its own README with the files, a summary and how it feeds the WOC recommendation.

| Folder | Completed | Artifact | What it contributes |
| --- | --- | --- | --- |
| [`milestone-00-proposal/`](milestone-00-proposal/) | Sep 2 | Group proposal | Track choice, problem statement, preliminary recommendation, team roles and the semester work plan |
| [`milestone-01-social-media-analytics/`](milestone-01-social-media-analytics/) | Sep 6 | Excel and ChatGPT analysis of two brand campaigns | Showed that AI states wrong numbers confidently. Rule carried into WOC: tested code calculates, AI only explains. |
| [`milestone-02-woc-roi-prototype/`](milestone-02-woc-roi-prototype/) | Sep 20 | **WOC ROI Calculator** built in Thunkable, with a consulting memo | First working version of the tool: a manager enters asset cost and expected revenue and gets a standard ROI figure. Its single-period limitation led us to NPV, IRR and payback. |
| [`milestone-03-tableau-dashboard/`](milestone-03-tableau-dashboard/) | Sep 21 | Tableau dashboard (Superstore course dataset) | Profit-by-category analysis: a category can sell well and still lose money. The same lens the WOC dashboard applies to capital by store and asset type. |
| [`milestone-04-sql-database/`](milestone-04-sql-database/) | Sep 27 | SQL investigation of a relational database, with an AI prompt log | Joining tables through keys to answer one question, and catching AI-written SQL that runs but is wrong. The model for WOC's capital data. |
| [`milestone-05-cloud-infrastructure/`](milestone-05-cloud-infrastructure/) | Oct 4 | Google Cloud VMs and a cost reflection | Cloud as a monthly cost instead of a capital purchase. Framed the build-vs-buy platform choice. |
| [`milestone-06-collaboration-lab/`](milestone-06-collaboration-lab/) | Oct 25-26 | Team capital decision for a product launch, draft and final | Pilot-with-exit-criteria decision and a likelihood/impact risk matrix, both reused in the WOC recommendation and risk register |
| [`milestone-07-cybersecurity-incident/`](milestone-07-cybersecurity-incident/) | Nov 15 | Ransomware incident investigation and board memo | Evidence register and timeline that ground the WOC risk register |
| [`milestone-08-ai-strategy/`](milestone-08-ai-strategy/) | Nov 22 | AI prototype and outsourcing decision for an outdoor retailer | Human-in-the-loop AI design and build-vs-outsource analysis behind our WOC AI governance rules |
| [`milestone-09-platform-evaluation/`](milestone-09-platform-evaluation/) | Nov 29 | Weighted platform evaluation | In-house Power BI build (3.85) beats Cube (3.30) and Jirav (3.15) for the pilot |
| [`milestone-10-risk-register/`](milestone-10-risk-register/) | Nov 29 | Cybersecurity and governance risk register | Top three risks of the tool (former-employee access, vendor risk, manipulated inputs) with likelihood, impact and controls |
| [`milestone-11-ai-governance-and-roadmap/`](milestone-11-ai-governance-and-roadmap/) | Nov 29 | AI governance rules and 30/90/365-day roadmap | Where AI may draft and where people decide, plus the phased rollout with success measures |
| [`presentation/`](presentation/) | Nov 29 | Executive presentation (draft) | The 12-slide recommendation deck that pulls the milestones together |

## How the work builds to the recommendation

1. **Proposal:** define the problem: WOC buys assets without a return test.
2. **Analytics lab:** learn where AI can and cannot be trusted with numbers.
3. **WOC ROI Calculator:** build a first standardized return check and find its limits.
4. **Dashboard:** show return by category and location, not just revenue.
5. **SQL lab:** structure the data so return can be queried by store and asset.
6. **Cloud lab:** weigh a monthly cloud cost against a large up-front purchase.
7. **Collaboration lab:** practice a capital decision as a team, with a capped pilot and exit criteria.
8. **Incident investigation:** see how weak access control turns into a business outage.
9. **AI strategy:** set where AI helps staff and where a person must confirm.

The final presentation combines these into one recommendation: a capital investment evaluation tool, piloted for 90 days at Downtown SLC. Milestones 9 to 11 record the platform choice, risk controls, AI rules and rollout plan behind that recommendation, taken from the team's presentation.

## Team

| Member | Primary responsibility |
| --- | --- |
| Luc Senn Hove | Lab 1: Tableau dashboard and financial modeling |
| Hayes Deaver | Lab 2: SQL schema and financial analysis |
| Noah Gardinera | Lab 4: Vibe-coded ROI prototype |
| Carson Malo | Lab 5: Cybersecurity risk register |
| Brendan Song | Lab 6: Implementation and AI governance plan |

## Note on data

WOC is a fictional client provided for the course. All figures in this repository come from the course datasets or from our own estimates, which are labeled where they appear.
