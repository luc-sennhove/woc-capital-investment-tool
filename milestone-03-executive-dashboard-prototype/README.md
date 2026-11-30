# Milestone 3: Executive Decision Dashboard Prototype

**Course lab:** Lab 3, Thunkable Mobile App Development · **Completed:** September 20, 2026 · **Author:** Luc Senn Hove

| File | Contents |
| --- | --- |
| `Lab3_Thunkable_WOC_ROI_Calculator.pdf` | Lab write-up, WOC consulting memo and app screenshots |
| `WOC_ROI_Calculator_home.png` | Home screen: asset inputs and asset history |
| `WOC_ROI_Calculator_result.png` | Results screen: tractor test case, $40,000 cost and $42,000 annual revenue, 5.0% ROI with the formula shown |

**Live prototype:** https://ai.thunkable.com/copy/f176cb443d9ac8e20c1c8f4b01fa8436

| Home screen | Results screen |
| --- | --- |
| ![Home screen](WOC_ROI_Calculator_home.png) | ![Results screen](WOC_ROI_Calculator_result.png) |

## What it is

A mobile **WOC ROI Calculator** built in Thunkable (Part 2 of the lab). A store manager enters an asset name, initial cost and estimated annual revenue and gets an ROI figure calculated the same way every time. The results screen shows the inputs and formula next to the output, so the number can be audited, and an Asset History list keeps a record of past evaluations. (Part 1 is a warm-up quote estimator unrelated to WOC.)

## How it feeds the WOC recommendation

This is the first working version of the evaluation tool: a standard financial check at the moment a manager asks for capital. The memo names its main limitation, which is that single-period ROI ignores asset life and the timing of cash flows. That is why the full recommendation adds NPV, IRR and payback period against a hurdle rate.
