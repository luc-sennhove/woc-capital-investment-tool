# Prompt log: WOC Capital Request Tool

**AI tool:** Claude (Anthropic), used as a coding assistant in Claude Code · **Date:** November 29, 2026 · **Directed by:** Luc Senn Hove

This log records how the prototype was built with AI-assisted ("vibe") coding: what was asked, what the AI produced, how the output was checked, and what changed between versions.

## Prompt 1: choose what to build

The request Luc chose (selected from options the AI proposed):

> Build a WOC tool now: vibe-code a small WOC capital request tool tonight, with NPV, IRR and payback and a hurdle-rate check, using real WOC assets. It goes in the repo with the prompt log, and slide 10 is updated.

**Goal:** a working version of step 3 ("ROI engine") of the future-state process in the presentation. That step had been described but never built; the earlier Thunkable prototype (Milestone 3) only calculated single-period ROI.

## Step 2: ground it in WOC's data

The AI first analyzed `woc_track_e_finance.csv` (400 WOC investments in 2025) to build benchmarks for each asset type and store:

- first-year revenue as a multiple of purchase cost
- upkeep as a share of revenue
- average first-year ROI and the share of purchases that lost money

**Finding that shaped the design:** revenue relative to cost was about the same for assets bought early in 2025 (1.08×) and late in 2025 (1.11×). The dataset's "YTD" revenue therefore behaves like a first-year figure, not a partial year. The tool treats it as year-one revenue and projects later years with an explicit, editable revenue decline instead of assuming one year tells the whole story.

## Version 1: the tool

The AI generated a single HTML page (HTML, CSS and plain JavaScript, no external libraries) with:

1. A request form: store, asset type, cost, useful life, year-one revenue, annual upkeep, revenue decline per year and hurdle rate (default 10%, the low end of the CFO's 10–12% range in the roadmap).
2. A button that fills revenue and upkeep from the 2025 benchmark for that asset type and store.
3. NPV, IRR and payback under low (−20% revenue), base and high (+20%) scenarios.
4. A decision rule: **Approve** if NPV stays positive in the low case, **Send to CFO** if only the base case clears the hurdle, **Reject** if the base case does not. Requests under $5,000 are marked fast track, matching the roadmap.
5. A comparison table that ranks saved requests by present value returned per dollar invested, so requests of different sizes can be compared.

### How the output was checked

The finance functions were tested against hand-calculated answers before the page was trusted:

| Test | Expected | Tool |
| --- | --- | --- |
| NPV of −100, 60, 60 at 10% | 4.1322 | 4.1322 |
| IRR of −100, 60, 60 | 13.066% | 13.066% |
| Payback of −100, 60, 60 | 1.667 years | 1.667 years |
| Payback that never happens (−100, 10, 10) | none | "Not within life" |
| IRR with no sign change | none | "n/a" |

The page was then tested in a browser by saving three requests (skis at Park City, skis at Downtown SLC with a two-season life, and a tour van at Downtown SLC). The ranking and decisions matched the numbers: the Downtown SLC skis on a two-season life cleared the hurdle only in the base case and were sent to the CFO.

## Version 2: make it presentable

**Why:** testing v1 showed that a live demo would mean typing several inputs in front of the audience. The AI proposed a one-click demo instead.

**Change:** a "Load demo" button that evaluates the same $30,000 ski purchase at all three stores using each store's 2025 benchmark and ranks them.

**Result shown in the presentation:** the same $30,000 of skis is worth about **$81K** in present value at Park City, **$32K** at Sandy and **$11K** at Downtown SLC (3-year life, 15% yearly revenue decline, 10% hurdle rate).

## Version 3: fix found by using it (December 7, 2026)

**What happened:** while practicing the demo, Luc changed the purchase cost from $30,000 to $10,000 and asked:

> how do I know what to put on the bottom

The revenue and upkeep fields were still showing the $30,000 figures, because v2 only refilled them when the button was clicked. The page looked fine but would have calculated a wrong answer.

**Change:** a new cost now refills revenue and upkeep from the 2025 benchmark, and every other field recalculates the result as it is edited, so the form and the result can't disagree.

**How it was checked:** in a browser, Downtown SLC skis at $10,000 with a two-year life, with no button clicks. Revenue and upkeep refilled to $8,000 and $1,500, base-case NPV came to $289 (matching a hand calculation) and the decision was "Send to CFO." Typing revenue by hand still works and recalculates.

**Lesson:** the bug only showed up when a person used the tool, not when the AI wrote it. Same rule as the rest of our project: check the output yourself.

## Version 4: start empty for the live demo (December 7, 2026)

**Request (Luc):**

> when i open the tool its already filled out can we make it empty so I have to show them how to work it

**Change:** the page now opens with a blank request. Store and asset type start on "Choose...", cost and revenue are empty, and the result panel says to fill in the request. Useful life is set when the asset type is picked, and revenue and upkeep fill in as soon as store, asset type and cost are all entered. Saved comparisons are no longer kept between page loads, so every demo starts clean. The hurdle rate (10%) and yearly revenue decline (15%) stay pre-set because they are policy settings, not part of a request.

**How it was checked:** in a browser: the page loads empty; clicking Save with nothing entered does nothing; picking Park City, then High-End Skis, then typing $30,000 gives $55,900 revenue, $3,700 upkeep, NPV $81,229 and "Approve", the same numbers as before; "Load demo" still builds the three-store comparison.

## Version 5: flag inputs that don't make sense (December 7, 2026)

**What Luc noticed while testing:**

> i just feel like the tool doesnt totally make sense cus u could pick guided tour vans for 2000

He was right: v4 evaluated a $2,000 tour van without comment and even labeled it fast track. Every tour van purchase in WOC's 2025 data cost between $5,254 and $48,409.

**Change:** the tool now checks inputs against WOC's own 2025 data before it will approve anything.

- A cost below or above anything WOC paid for that asset type in 2025 is flagged.
- Revenue typed more than 30% above the 2025 average for that asset type at that store is flagged.
- A flagged request shows "Flagged: check inputs" with the reason, and needs CFO sign-off. It cannot come out as "Approve."

This is the third control in our risk register (Milestone 6): out-of-range assumptions are flagged so a requester cannot inflate the numbers to clear the hurdle rate.

**How it was checked:** in a browser: a tour van at $2,000 and at $60,000 were both flagged with the 2025 range shown; at $30,000 it was not. Revenue typed up to $45,000 on a $30,000 van (70% above the store average) was flagged; $30,000 (13% above) was not. The three-store ski demo still shows no flags and the same numbers as before.

**Limit:** the dataset records amounts, not what was bought, so the check is against what WOC spent, not against what a van should cost.

## Rules followed (from our AI governance plan)

- Every number on the page is calculated by code from visible inputs. The AI wrote the code; it does not generate any figure at run time.
- Assumptions (useful life, revenue decline, hurdle rate) are shown and editable, never hidden.
- The finance math was checked against hand calculations before use.
