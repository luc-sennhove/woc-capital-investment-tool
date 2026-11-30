# Milestone 1: Financial Performance Analysis

**Course lab:** Lab 2, Tableau Data Visualization · **Completed:** September 21, 2026 · **Author:** Luc Senn Hove

| File | Contents |
| --- | --- |
| `WOC_Dashboard.png` | Screenshot of the finished WOC Dashboard |
| `Part2_WOC_Dashboard.twbx` | **WOC Dashboard**, packaged with its data. Opens directly in Tableau. |
| `Part2_WOC_Dashboard.twb` | The same workbook unpackaged; reads `woc_track_e_finance.csv` from this folder |
| `woc_track_e_finance.csv` | Track E dataset: 400 WOC capital investments in 2025 |
| `Part1_Superstore_Dashboard.twb` | Part 1: Tableau practice dashboard on the Global Superstore course dataset |

## The WOC Dashboard

![WOC Dashboard: Avg ROI by asset type and location, cost vs net profit, revenue vs maintenance](WOC_Dashboard.png)

Three views on one dashboard:

1. **Avg ROI by Asset Type:** which kinds of purchases earn a return
2. **Cost vs Net Profit:** whether bigger investments pay off
3. **Revenue vs Maintenance:** where upkeep eats the revenue an asset brings in

## What the data shows

WOC made **400 capital investments in 2025 totaling $11.0M, and together they lost $693K. 57% of them have negative net profit.**

| Asset type | Investments | Avg ROI | Share losing money |
| --- | --- | --- | --- |
| High-End Skis | 83 | **+18.7%** | 41% |
| E-Bikes | 105 | -0.6% | 49% |
| Store Remodel | 100 | -15.5% | 67% |
| Guided Tour Vans | 112 | **-19.8%** | 67% |

| Location | Investments | Avg ROI |
| --- | --- | --- |
| Park City | 138 | +4.0% |
| Downtown SLC | 137 | -6.7% |
| Sandy | 125 | **-15.4%** |

**The same asset performs very differently by store.** High-End Skis averaged **+75% ROI at Park City and -33% at Downtown SLC**. E-Bikes averaged +36% at Downtown SLC. A company-wide view hides this, and WOC's separate store spreadsheets cannot show it at all.

## How it feeds the WOC recommendation

This is the evidence for the problem. WOC is spending millions without a return test, and the right purchase depends on the location. The evaluation tool puts this location-by-asset view in front of every purchase decision.

**Limitations:** ROI here is year-to-date net profit divided by initial cost, so assets bought late in 2025, and long-lived assets like vans and remodels, have had less time to earn back their cost. The recommendation's NPV and payback analysis over each asset's useful life addresses this. The data is the course's fictional WOC dataset.

## Part 1: Superstore practice dashboard

Built first to learn Tableau's sheet, dashboard and story workflow. Its finding was that Tables sold $757K but lost $64K, the same lesson the WOC data repeats: a purchase can bring in revenue and still lose money.
