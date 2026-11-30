# Milestone 5: AI-Assisted Dashboard Prototype

**Course lab:** Lab 7, Building a Web Page with ChatGPT · **Completed:** November 1, 2026 · **Author:** Luc Senn Hove

| File | Contents |
| --- | --- |
| `index_v1.html` | Draft 1: the as-is process |
| `index_v2.html` | Draft 2: the improved process |
| `index_v3.html` | Draft 3: the innovative process with a dashboard and decision support |
| `Lab7_Report_SennHove.docx` | Process analysis, draft comparison, screenshots and the full AI prompt log (Word document) |

**To view a draft:** download the `.html` file and open it in a browser. Everything runs client-side.

## What it is

A web prototype built in three iterations with an AI web development assistant (ChatGPT), each prompt building on the previous draft. The lab's scenario is a request-and-approval process at a 12-person marketing agency (Northstar Marketing Collective, a fictional case): requests arrive through email, phone and text with missing information, budgets are approved informally, and nobody can see status.

| Draft | What was added | Process change |
| --- | --- | --- |
| 1. As-is | Responsive page documenting the current process | None; makes the problems visible |
| 2. Improved | Validated request form (required fields, minimum budget, future date) and a searchable, color-coded status tracker | One structured intake channel; status becomes shared information |
| 3. Innovative | KPI dashboard with filters and sorting, a budget estimator that flags unrealistic requests, a seven-stage workflow tracker, and **automatic routing of requests of $2,500 or more to finance approval** | A defined approval gate and decision support before submission |

The report includes the prompts for each draft, what the AI produced, and how each draft was tested.

## How it feeds the WOC recommendation

Draft 3 is the same pattern our WOC tool uses, applied to a different request type:

| Lab 7 feature | WOC capital investment tool |
| --- | --- |
| Validated request form | Capital request form: cost, useful life, expected use |
| Budget estimator that flags unrealistic requests | ROI engine: NPV, IRR and payback against the hurdle rate |
| Automatic finance routing above $2,500 | Approval tiers set by the CFO; items under $5,000 skip full review |
| KPI dashboard and workflow tracker | Executive dashboard of pending requests and results by store |

It also showed what AI-built prototypes need: every feature had to be tested by hand before the next draft, which is the same verification rule in our governance plan (Milestone 6).
