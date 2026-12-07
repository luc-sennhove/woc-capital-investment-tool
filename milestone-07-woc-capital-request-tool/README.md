# Milestone 7: Vibe-Coded Prototype: WOC Capital Request Tool

**Built:** November 29, 2026, with AI-assisted coding (Claude) · **Directed by:** Luc Senn Hove

| File | Contents |
| --- | --- |
| `index.html` | The tool. A single page with no installs or internet needed. |
| [`PROMPT_LOG.md`](PROMPT_LOG.md) | Prompts, what the AI produced, how the math was tested, and what changed across the five versions |
| `screenshot.png` | The tool after the demo comparison |

![WOC Capital Request Tool](screenshot.png)

## How to run it

**Live version:** https://luc-sennhove.github.io/woc-capital-investment-tool/milestone-07-woc-capital-request-tool/

Or download `index.html` and open it in any browser. The page opens with an empty request: pick a store and an asset type, then enter a cost. To build the three-store comparison in one click, use **Load demo: same $30k of skis at each store**.

## What it does

This is the "ROI engine" step of our future-state process: one standard financial test for every capital request.

1. A manager enters the purchase: store, asset type, cost and useful life.
2. The tool fills in what that asset type actually earned at that store in 2025, using benchmarks from WOC's dataset of 400 investments.
3. The tool returns **NPV, IRR and payback** under low, base and high revenue scenarios and a decision against the **hurdle rate**: Approve, Send to CFO, or Reject. Requests under $5,000 are marked fast track.
4. Inputs are checked against WOC's 2025 data. A cost outside what WOC paid for that asset type, or revenue typed more than 30% above the store's average, is flagged and needs CFO sign-off (the "manipulated inputs" control in our risk register).
5. Saved requests are ranked side by side by value returned per dollar, so competing purchases can be compared before money is committed.

## What the demo shows

The same $30,000 of high-end skis:

| Store | NPV at 10% | IRR | Decision |
| --- | --- | --- | --- |
| Park City | $81,229 | 151% | Approve |
| Sandy | $32,142 | 70% | Approve |
| Downtown SLC | $10,979 | 32% | Approve |

**Location changes the answer.** Park City returns about seven times the value of Downtown SLC for the same purchase, which is exactly what WOC cannot see today.

## Limits

- Benchmarks are averages from one year of data; the revenue decline and useful life are assumptions the user should challenge.
- Saved comparisons last until the page is reloaded. A production version would store requests in the shared data model and route approvals to the CFO.
- It is a prototype to show the decision logic, not a finished system.
