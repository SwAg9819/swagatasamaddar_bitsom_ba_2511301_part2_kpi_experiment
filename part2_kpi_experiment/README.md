# Part 2 — KPI Framework, Business Experiment Analysis & Decision Recommendation

Framing the success metrics for a new onboarding/activation campaign, analysing a Control-vs-Treatment experiment, evaluating guardrails, and making a data-supported launch decision for a subscription-based digital product.

## Business Context

The company launched a new onboarding and activation experience to improve user conversion and early engagement. Users were randomly split into **Control** (existing experience) and **Treatment** (new experience). Leadership must decide whether to roll the Treatment out to all users.

- **Decision:** launch the new experience to 100% of users — yes/no/partial?
- **Impacted:** all new signups, the growth team, support operations, and finance (recurring revenue / LTV).
- **Metric that should improve:** paid conversion rate (North Star).
- **Risks to monitor:** refunds, support load, revenue quality, segment-level decline.
- **Evidence required:** a statistically significant North Star lift **and** healthy guardrails.

## Dataset Description

`data/campaign_experiment_data.xlsx` — 1,408 raw rows × 16 columns: user ID, signup date, experiment group, segment fields (region, device type, traffic source, plan type), funnel flags (landing-page visit, trial start, onboarding completion, paid conversion), `revenue_30d`, `support_tickets_30d`, `refund_requested`, `days_to_convert`, and `engagement_score`. After removing 8 exact duplicates, **1,400 users** remain (690 Control / 710 Treatment).

## North Star Metric Selected

**Paid conversion rate = paid users / total users.** For a subscription business this is the event that creates recurring revenue, making it the clearest measure of campaign success and the tightest link to growth. Funnel and engagement metrics are *supporting* metrics that feed it. Optimised blindly it can be gamed by pushing low-intent users through (raising refunds, support load and churn), which is why guardrails are mandatory.

## KPI Tree Summary

North Star **Paid Conversion Rate** → three primary drivers: **Top-of-Funnel Reach** (landing-page visit rate, traffic-source mix), **Activation** (trial start rate, onboarding completion rate), **Conversion Efficiency** (trial→paid rate, engagement / days-to-convert) → protected by four **guardrails**: refund rate, support-ticket rate, revenue quality (ARPU/ARPC), segment-level decline. See `outputs/kpi_tree.png`.

## Experiment Analysis Approach

1. **Data preparation** (`analysis/experiment_analysis.xlsx`): removed 8 exact-duplicate user IDs; checked group counts (690/710); handled missing values — `device_type` (18) and `traffic_source` (24) labelled *Unknown* and kept; `engagement_score` (14) excluded from the engagement average only; `days_to_convert` is legitimately null for non-converters (averaged over converters only); validated all five binary fields contain only 0/1 (no invalid values found); checked revenue outliers via IQR (4 high-value converters retained but flagged); confirmed segment distribution is balanced across groups.
2. **Summary metrics** (`outputs/experiment_summary.xlsx`): all 11 required metrics computed for Control vs Treatment using live Excel formulas (`COUNTIFS`/`AVERAGEIFS`/`SUMIFS`), plus segment breakdowns by region, device type, plan type and traffic source.
3. **Hypothesis test**: two-proportion z-test on paid conversion.
4. **Guardrails**: refund rate, support-ticket rate, revenue quality and segment decline evaluated before deciding.

## Hypothesis Test Summary

| | |
|---|---|
| H₀ | Treatment does not increase paid conversion (`p_T ≤ p_C`) |
| H₁ | Treatment increases paid conversion (`p_T > p_C`) |
| Test | Two-proportion z-test, **one-tailed**, α = 0.05 |
| Result | Control 3.19% vs Treatment 7.04%; **+3.85 pp (+121%)**; z = 3.264; **p = 0.00055**; 95% CI [+1.56, +6.15] pp |
| Decision | **Reject H₀** — significant lift |

Details in `analysis/hypothesis_test_notes.md`; evidence in `screenshots/hypothesis_test_output.png`.

## Guardrail Metrics Considered

| Guardrail | Control | Treatment | Read |
|-----------|--------:|----------:|------|
| Refund rate | 0.00% | 0.42% | Slight rise, not significant — low risk |
| Support-ticket rate | 14.8% | 24.8% | **Significant rise (p<0.0001)** — operational risk |
| Revenue per converted user | ~1,630 | ~770 | Down — lower-value converters (watch) |
| ARPU (all users) | 51.97 | 54.25 | Flat/up — aggregate revenue protected |
| Segment decline | — | — | **Social traffic regresses; Basic plan flat** |

## Final Recommendation

**LAUNCH — to all segments except Social-sourced traffic — with guardrail monitoring.** The North Star lift is large and significant and aggregate revenue is not harmed. Conditions: provision support capacity for the higher ticket rate, monitor revenue quality (ARPC/refunds), and investigate the Social segment before extending the rollout there. Full reasoning in `outputs/recommendation_memo.md`.

## Assumptions and Limitations

- Paid conversion is the right North Star for a subscription product; supporting metrics are treated as drivers.
- The ARPC drop is partly a whale effect in Control's small (22-user) converter pool, so the true revenue-quality gap may be smaller — watched, not assumed away.
- 30-day window: no long-term retention/churn signal on the new converters.
- Some segment cells are small (e.g. Tablet, certain traffic sources) → segment lifts are directional.
- Minor imbalance in `traffic_source` missingness (18 Treatment vs 6 Control), small relative to sample size.

## Screenshots Included

| File | Shows |
|------|-------|
| `screenshots/summary_metrics.png` | Control vs Treatment summary table (all 11 metrics) |
| `screenshots/hypothesis_test_output.png` | Two-proportion z-test inputs, output, p-value & decision |
| `screenshots/kpi_tree_preview.png` | KPI tree image |

## Repository Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```
