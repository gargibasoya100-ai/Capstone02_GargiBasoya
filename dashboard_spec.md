# Quick-Commerce SLA Diagnostic — Dashboard Specification

## Overview

- Workbook Title: blinkit_sla_diagnostic (published under account Gargi Basoya)
- Canvas Size: 1200 x 768 pixels 
- SLA Target Threshold: 90.0% 


## C1: Worksheet Specifications (5 Sheets)
| Sheet | Role | Dimensions / Measures | Target |
| :--- | :--- | :--- | :--- |
| Sheet 1 | Overall SLA compliance KPI | Single text represents the overall SLA compliance % (81.534% in current view) | Evaluated against 90.0% SLA target |
| Sheet 2 | Weekly SLA compliance trend | Order week on Columns; SLA Compliance % on Rows (line chart) | Reference line at 0.90 (Target: 90%); verify current Average line is swapped to 0.90 |
| Sheet 3 | Day-part SLA compliance | Day-part bucket on Rows/Columns; SLA Compliance % (line/bar view) | Reference line at 0.90 (Target: 90%); uses day-part buckets rather than raw hours |
| Sheet 4 | Underperforming cluster breakdown | Cluster and City on Rows; SLA Compliance % on Columns; City in Context filter | Top/Bottom-N filter via `top N` parameter (3-8, active 5); `SLA Target Status` color encoding (>= 0.90 green, < 0.90 red); reference line at 0.90 |
| Sheet 5 | Category SLA compliance | Category on Rows/Columns; SLA Compliance % | Reference line at 0.90 (Target: 90%) |

## C2: Controls, Filtering Logic, and Annotations
- Global Filter: `City` applied across all 5 worksheets (All, Bengaluru, Mumbai). Added to Context on Sheet 4 so cluster ranking is computed within the selected city.
- Parameter: `top N` integer parameter (allowed range 3-8, active value 5).
- Ranking Caveat: Because `excess_late` is not exposed as a column in the Tableau pane, Sheet 4 uses Bottom/proxy ranking rather than a direct `excess_late` sort. Document the exact proxy metric and confirm whether the final published view shows lowest-performing clusters (including Whitefield) or highest-performing ones.
- Annotations:
  - Mark annotation: Anchor to a specific cluster mark (for example, Whitefield) showing its compliance rate and percentage-point gap below 90.0%.
  - Point annotation: Anchor to a specific inflection or trough on the weekly or day-part trend with its exact compliance value.
  - Area annotation: Highlight a sustained below-target span across time or clusters and state why compliance stayed under 90.0%.

## C3: Layout Order and Refresh Policy
1. Header / Controls: Dashboard title aligned with `City` filter and `top N` parameter controls for immediate slicing.
2. KPI Strip: Sheet 1 placed as a compact top band so charts retain vertical height inside 1200 x 768.
3. Temporal Diagnostics: Sheet 2 (weekly trend) and Sheet 3 (day-part breakdown) positioned to diagnose when SLA breaches peak.
4. Spatial & Catalog Breakdown: Sheet 4 (cluster ranking) and Sheet 5 (category compliance) positioned to isolate where SLA breaches concentrate.
- Refresh Cadence: Scheduled daily (post-ETL batch) rather than real-time streaming. Batch updates align with daily operational reviews while avoiding continuous warehouse queries, streaming ingestion overhead, and dashboard compute costs.

## Data Reconciliation Notes
- Evening Day-Part Check: Confirm the `Evening` SLA compliance percentage in this spec matches the reconciled output from the SQL and pandas pipeline before final submission.
- Reference Line Audit: Confirm Sheets 2, 3, 4, and 5 display the 90.0% target line rather than an unlabelled sample average.
