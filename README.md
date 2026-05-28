# Gig Worker Safety vs Delivery Speed
### A Data-Driven Operations Optimization Framework for Bangalore Food Delivery

> **Timely context:** In January 2026, India's Labour Ministry directed Blinkit, Zepto, and Swiggy to remove 10-minute delivery promises citing gig worker safety risks. This project directly quantifies the practices flagged — over-batching, poor vehicle conditions, and unmanaged peak-hour rider assignments — using real order data.

---

## Project Summary

Analyzed 2,988 real food delivery orders from Bangalore to identify what makes deliveries late and whether operational policy changes could reduce that — without rejecting more than 30% of orders.

**Key finding:** 24% of orders carry 56% of all lateness. These orders are identifiable before dispatch using three features: over-batching, vehicle condition, and rider rating during peak hours (5PM–9PM).

| Metric | Value |
|--------|-------|
| Dataset | 2,988 Bangalore orders, 60 riders, 36 days |
| Baseline late rate | 29.35% |
| Optimized late rate (low-risk cohort) | 17.26% |
| Reduction below baseline | 41.2% |
| Orders served | 2,260 of 2,988 (75.6%) |
| Rejection used | 24.36% (within 30% cap) |
| High-risk cohort late rate | 66.9% |
| Holdout validation gap | < 3% (training vs unseen data) |

---

## Tools Used

- **SQL** — DB Browser SQLite for all analysis queries
- **Excel** — COUNTIFS simulation, Evolutionary Solver, Dashboard
- **Dataset** — Kaggle: Food Delivery Time Prediction by gauravmalik26

---

## What Was Built

### 1. Data Cleaning
- Filtered 2,988 Bangalore orders from 45,593 pan-India records
- Removed 69 rows with NaN in `multiple_deliveries` or `Delivery_person_Ratings`
- Added `delivery_time_mins`, `is_late` (>30 min = 1), `order_hour`, `distance_km` (Haversine — synthetic GPS, documented as limitation, not used in optimization)

### 2. SQL Analysis — 7 Queries
| Finding | Result |
|---------|--------|
| Overall late rate | 29.35% |
| Worst hour | 8PM at 51.15% late |
| Peak window (5–9PM) | 43.33% late |
| Traffic: Jam vs Low | 49.15% vs 8.95% — 5.5x difference |
| 2+ batched orders | 100% late (139 orders, 4.65% of dataset) |
| Best vs worst rider | 15.91% vs 41.67% on-time |
| Rating cliff at 4.5 | 80.2% → 11.68% — documented as dataset artifact |

### 3. Excel Dashboard
- 4 KPI cards — all formula-driven, no hardcoding
- 4 charts: hourly pattern, traffic breakdown, vehicle type, cumulative late rate
- Amber color scheme

### 4. Solver Optimization — COUNTIFS Simulation
**3 decision variables:**
- `Max_Batching` — maximum simultaneous orders per rider
- `Min_Vehicle_Condition` — minimum vehicle quality required
- `Min_Rating_Peak` — minimum rider rating for peak hours (5–9PM) only

**Peak-hour aware logic:**
- Non-peak hours: batch + vehicle filters only
- Peak hours (17:00–21:00): batch + vehicle + rating filters

**Solver settings:** Evolutionary method, minimize projected late rate, subject to ≤ 30% order rejection

**Result:**

| Variable | Before | After |
|----------|--------|-------|
| Max batching | 3 | 1 |
| Min vehicle condition | 0 | 0 |
| Min rating (peak only) | 2.5 | 4.7 |
| Late rate | 29.35% | 17.26% |
| Rejection | — | 24.36% |

### 5. Sensitivity Analysis
| Rejection Cap | Min Rating | Orders Served | Late Rate | Improvement |
|---------------|------------|---------------|-----------|-------------|
| 10% | 4.2 | 2,724 | 22.50% | 23.3% |
| 20% | 4.5 | 2,573 | 17.96% | 38.8% |
| 25% | 4.7 | 2,260 | 17.26% | 41.2% |
| 30% | 4.7 | 2,260 | 17.26% | 41.2% |

Note: Optimal solution uses only 24.36% rejection — the 30% constraint is not binding.

### 6. Holdout Validation (80/20 Split)
Split method: `rowid % 5 = 0` for holdout (597 orders), remainder for training (2,391 orders)

| Cohort | Training | Holdout | Difference |
|--------|----------|---------|------------|
| High-risk late rate | 67.42% | 64.94% | 2.48% |
| Low-risk late rate | 16.68% | 19.64% | 2.96% |

Both gaps under 3% — confirms risk segmentation is a genuine signal, not a retrospective artifact.

### 7. SLA Sensitivity
| Threshold | Late Rate |
|-----------|-----------|
| 25 minutes | 49.46% |
| 30 minutes (baseline) | 29.35% |
| 35 minutes | 17.17% |

Insight: Realistic ETA-setting (35 min) achieves similar late rate as policy optimization — ETA honesty is as powerful as rider assignment policy.

### 8. Rider Utilization Estimate
- Eliminating over-batching requires ~3 extra rider-days per day
- 5% capacity increase across 60 riders — operationally viable

---

## Key Recommendations

1. **Eliminate over-batching** — cap simultaneous deliveries at 1 per rider. 2+ batched orders are 100% late and directly linked to the 2026 Labour Ministry intervention.

2. **Restrict peak hours (5–9PM) to 4.7+ rated riders** — peak window averages 43.33% late rate. Proven riders significantly reduce this.

3. **Treat high-risk orders as intervention targets, not rejections** — 728 high-risk orders carry 66.9% historical late rate. Real operational response: longer ETA, fresh rider, no batching. Not cancellation.

**Revenue context:** At Swiggy/Zomato AOV of ₹425–436 (2024), these 728 orders represent ₹3.09–3.17 lakh over 37 days. Intervention cost is lower than churn from poor experience.

---

## Documented Limitations

- Retrospective simulation on historical data — not a causal forecast
- GPS coordinates are synthetic — Haversine calculated but not used in optimization
- Rating cliff at 4.5 is a dataset artifact — directional signal holds, exact threshold needs A/B validation
- 2+ batch sample is small (139 orders) — directional signal, not statistically definitive
- 30-minute SLA is an industry assumption, not in source data
- Holdout uses deterministic row split, not random sampling
- No live rider cost or revenue modeling beyond estimates
- Current policy baselines (C2=3, C3=0, C4=2.5) represent no-policy state, not actual platform thresholds

---

## Files in This Repository

| File | Description |
|------|-------------|
| `orders_real.xlsx` | Main project file — orders_real, Data, Dashboard, Solver_Shifts sheets |
| `delivery_ops_memo_final.docx` | One-page business recommendation memo |
| `project_guide_v2.docx` | Complete project explanation with all SQL queries, Excel formulas, and interview prep |
| `orders_clean2.csv` | Clean 2,988-row dataset exported from SQLite |

---

## Resume Bullet

> Built end-to-end ops optimization on real Bangalore food delivery data (Kaggle, 2,988 orders, 60 riders). COUNTIFS policy simulation with peak-hour aware rating filter identified optimal rider assignment rules. Retrospective segmentation shows low-risk cohort late rate of 17.26% vs 29.35% baseline — 41.2% below baseline. Validated on 20% holdout (< 3% variance). Key interventions: eliminate over-batching (linked to India's 2026 Labour Ministry gig worker intervention) and restrict peak hours (5–9PM) to 4.7+ rated riders. Model serves 75.6% of orders within 30% rejection constraint. Tools: SQL (DB Browser SQLite), Excel Solver (Evolutionary).

---

*Dataset: Kaggle Food Delivery Time Prediction (gauravmalik26) | Tools: SQL, Excel Solver | 2026*
