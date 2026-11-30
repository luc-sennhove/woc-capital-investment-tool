# Milestone 2: WOC ROI Calculator Prototype (Thunkable)

**Completed:** September 20, 2026 · **Author:** Luc Senn Hove

| File | Contents |
| --- | --- |
| `Lab3_Thunkable_WOC_ROI_Calculator.pdf` | Lab write-up, consulting memo and app screenshots |

**Live prototype:** https://ai.thunkable.com/copy/f176cb443d9ac8e20c1c8f4b01fa8436

## What it is

A no-code mobile prototype built in Thunkable. Part 2 is a **WOC ROI Calculator**: a store manager enters an asset name, initial cost and estimated annual revenue and gets an ROI figure calculated the same way every time. The results screen shows the inputs and the formula next to the output, and an Asset History list keeps a record of past evaluations. (Part 1 is a warm-up quote estimator unrelated to WOC.)

## How it feeds the WOC recommendation

This is the first working version of the evaluation tool. The memo names its main limitation: single-period ROI ignores asset life and the timing of cash flows. That limitation is why the final recommendation moves to NPV, IRR and payback period against a hurdle rate.
