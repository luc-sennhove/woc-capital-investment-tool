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

| Folder | Lab | Artifact | What it shows |
| --- | --- | --- | --- |
| [`milestone-00-proposal/`](milestone-00-proposal/) | Proposal | Group proposal | Track choice, problem statement, preliminary recommendation, team roles and the six-lab work plan |
| `milestone-01/` | Lab 1 | Tableau dashboard | WOC's capital spending history across the three locations, and which asset categories (rental gear, vehicles, fixtures) show the highest and lowest implied ROI. This is the baseline evidence for where decisions are weakest. |
| `milestone-02/` | Lab 2 | SQL schema and queries | Data model for capital purchases, asset lifetimes, revenue by location and depreciation, with queries that surface location-specific ROI. It defines the inputs the ROI engine needs. |
| `milestone-03/` | Lab 3 | Wix prototype and platform evaluation | Executive interface for entering a proposed purchase and comparing scenarios, plus a weighted comparison of an in-house build with Power BI against Cube and Jirav on cost, fit, usability, scalability and risk |
| `milestone-04/` | Lab 4 | Vibe-coded ROI prototype | Working prototype that takes asset cost, useful life and location revenue and returns NPV, IRR and payback period, with the prompt log used to build it |
| `milestone-05/` | Lab 5 | Cybersecurity risk register | Top risks the tool introduces (unauthorized access to financial data, SaaS vendor risk, manipulated inputs), each with likelihood, impact and a control sized for WOC |
| `milestone-06/` | Lab 6 | Implementation and AI governance plan | Phased 30-day, 90-day and 6-to-12-month rollout with success measures, plus rules for where AI may help draft analysis and where CFO review is required |
| `presentation/` | Final | Executive presentation | The final deck, with each slide tracing back to one of the artifacts above |

## How the milestones connect

Each lab is an input to the next:

1. **Lab 1** shows where capital decisions are weakest today.
2. **Lab 2** defines the data needed to measure return on each asset.
3. **Lab 3** designs what executives see and picks the platform to build it on.
4. **Lab 4** builds the ROI engine that runs on the Lab 2 data model.
5. **Lab 5** identifies the risks of putting real financial data into the tool.
6. **Lab 6** turns all of it into a rollout plan with human oversight on every decision.

## Team

| Member | Primary responsibility |
| --- | --- |
| Luc Senn Hove | Lab 1: Tableau dashboard and financial modeling |
| Hayes Deaver | Lab 2: SQL schema and financial analysis |
| Spencer Ferries | Lab 3: Wix prototype and platform evaluation |
| Noah Gardinera | Lab 4: Vibe-coded ROI prototype |
| Carson Malo | Lab 5: Cybersecurity risk register |
| Brendan Song | Lab 6: Implementation and AI governance plan |

## Note on data

WOC is a fictional client provided for the course. All figures in this repository come from the course datasets or from our own estimates, which are labeled where they appear.
