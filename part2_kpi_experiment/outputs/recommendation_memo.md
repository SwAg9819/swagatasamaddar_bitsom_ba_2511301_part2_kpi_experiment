# Recommendation Memo — New Onboarding & Activation Campaign

**To:** Product & Growth Leadership
**From:** Business Analyst
**Re:** Should the new onboarding/activation experience launch to all users?
**Decision:** **LAUNCH — with guardrail monitoring and one segment exception (see below).**

---

## 1. Executive Summary

The new onboarding and activation experience (Treatment) was tested against the existing experience (Control) on ~1,400 users in a randomised experiment. The Treatment **more than doubled the paid conversion rate, from 3.19% to 7.04%** (+3.85 pp, +121% relative), a statistically significant result (two-proportion z-test, one-tailed p = 0.00055; 95% CI on lift [+1.56, +6.15] pp). The entire activation funnel improved and engagement rose meaningfully. Aggregate revenue per user was not harmed.

Two guardrails warrant attention before a full launch: **support-ticket rate rose significantly (14.8% → 24.8%)** and **revenue per converted user fell** (the new converters are individually lower-value). One segment — **Social traffic** — did **not** benefit. The recommendation is therefore to **launch, with a support-capacity plan, revenue-quality monitoring, and Social-traffic users held back for investigation.**

## 2. Business Problem

**Decision to make:** whether to roll out the new onboarding/activation experience to 100% of users.
**Who it impacts:** all new signups (conversion & experience), the growth team (campaign ownership), support (ticket load), and finance (subscription revenue / LTV).
**Metric that should improve:** paid conversion rate (the North Star).
**Risks to monitor:** refunds, support load, revenue quality (low-value conversions), and any segment that performs worse under the new experience.
**Evidence required before recommending:** a statistically significant lift in the North Star **and** confirmation that guardrail metrics do not degrade enough to offset it.

## 3. North Star Metric

**Paid conversion rate = paid users / total users.** For a subscription product this is the moment recurring revenue is created, so it is the truest single measure of campaign success and the clearest link to growth (more conversions → more recurring revenue → higher LTV). Funnel and engagement metrics are **supporting** metrics: they are levers that feed conversion but are not themselves the business outcome. **Optimising it blindly is dangerous** — conversion can be inflated by pushing low-intent users through (raising refunds, support load, and churn while lowering revenue quality), which is exactly why guardrails are mandatory.

## 4. KPI Tree (summary)

North Star **Paid Conversion Rate** decomposes into three primary drivers — **Top-of-Funnel Reach** (landing-page visit rate, traffic-source mix), **Activation** (trial start rate, onboarding completion rate), and **Conversion Efficiency** (trial→paid rate, engagement / days-to-convert) — protected by four **guardrails**: refund rate, support-ticket rate, revenue quality (ARPU/ARPC), and segment-level decline. Full diagram: `outputs/kpi_tree.png`.

## 5. Experiment Result Summary

| Metric | Control | Treatment | Change |
|--------|--------:|----------:|-------:|
| Users | 690 | 710 | — |
| Landing-page visit rate | 63.6% | 72.4% | +8.8 pp |
| Trial start rate | 25.1% | 29.0% | +3.9 pp |
| Onboarding completion rate | 15.7% | 21.1% | +5.5 pp |
| **Paid conversion rate (North Star)** | **3.19%** | **7.04%** | **+3.85 pp** |
| ARPU | 51.97 | 54.25 | +2.28 (flat, n.s.) |
| Avg engagement score | 57.0 | 62.9 | +5.9 (p<0.0001) |
| Avg days to convert | 8.9 | 6.4 | −2.5 (faster) |

The full funnel lifts at every stage, conversion more than doubles, users engage more and convert faster.

## 6. Hypothesis Test Interpretation

H₀ (treatment does not increase conversion) is **rejected** at α = 0.05. One-tailed p = **0.00055**; the 95% CI on the lift is entirely positive. The improvement in the North Star is real and large, not sampling noise. (Details: `analysis/hypothesis_test_notes.md`.)

## 7. Guardrail Analysis

| Guardrail | Control | Treatment | Read |
|-----------|--------:|----------:|------|
| Refund rate | 0.00% | 0.42% (3 users) | Slight rise, **not significant** (p≈0.09). Low risk, keep watching. |
| Support-ticket rate (any) | 14.8% | 24.8% | **Significant rise** (p<0.0001). **Real operational risk** — more activated users generate more tickets. |
| Revenue per converted user (ARPC) | ~1,630 | ~770 | **Down ~half.** New converters are lower-value; partly a whale effect in Control's small converter pool, but a genuine revenue-quality watch-item. |
| ARPU (revenue per *all* users) | 51.97 | 54.25 | Flat / slightly up (n.s.) → aggregate economics **not harmed**. |
| Segment-level decline | — | — | **Social traffic regresses** (7.8% → 6.1%); **Basic plan** essentially flat (+0.3 pp). |

**Net read:** the conversion gain is genuine and aggregate revenue is protected (ARPU steady, total revenue slightly up). The two things to manage are **support capacity** and **revenue quality**, plus the **Social** segment.

## 8. Segment-Level Insight

Treatment lifts conversion in **nearly every segment**: strongest in **Referral** traffic (+8.5 pp), **Free** plan (+6.2 pp), **Tablet** (+5.3 pp) and **North** region (+5.4 pp). The exceptions:
- **Social traffic: −1.7 pp** — the only segment that performs *worse* under Treatment.
- **Basic plan: +0.3 pp** — effectively no benefit.

## 9. Final Recommendation

**LAUNCH the new experience to all users except Social-sourced traffic**, conditional on operational readiness:

1. **Roll out** to all segments showing significant gains (the large majority of users).
2. **Hold back Social traffic** and investigate why the new flow underperforms there before extending it.
3. **Pre-provision support capacity** — model for the ~10 pp higher ticket rate before launch; ideally address the ticket drivers in the new flow.
4. **Monitor revenue quality** (ARPC, refund rate) weekly post-launch; set an alert threshold so low-value conversions don't quietly erode unit economics.

This is a data-supported "launch" rather than an unconditional one: the North Star clears the significance bar decisively, and guardrails are manageable rather than disqualifying.

## 10. Risks & Limitations

- **Support load** could raise cost-to-serve; the recommendation depends on capacity being added.
- **Revenue quality**: ARPC drop is partly driven by a few high-value outliers in Control's small (22-user) converter pool, so the true gap may be smaller — but it should be watched, not assumed away.
- **30-day window**: no view of longer-term retention or churn of the new converters; a low-intent cohort could churn later.
- **Some segment cells are small** (e.g. Tablet, certain traffic sources), so segment-level lifts are directional rather than individually significant.
- **Mild assignment imbalance** in `traffic_source` missingness (18 Treatment vs 6 Control) — small relative to sample size but noted.

## 11. Next Steps

1. Ship to eligible segments behind a feature flag; keep a small holdout to keep measuring lift in production.
2. Run a focused follow-up on **Social** traffic (creative/flow mismatch?) and on the **Basic** plan.
3. Add monitoring dashboards for the four guardrails with alert thresholds.
4. Re-evaluate at **60–90 days** on retention and revenue quality before declaring full success.
