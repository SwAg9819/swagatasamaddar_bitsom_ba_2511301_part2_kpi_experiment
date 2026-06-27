# Hypothesis Test Notes — Onboarding & Activation Campaign

## 1. Metric Being Tested

**Paid conversion rate** = users who converted to paid ÷ total users in the group.

This is the campaign's **North Star metric** (see KPI tree). The campaign's stated objective is to improve user conversion; for a subscription business, a paid conversion is the event that directly creates recurring revenue. Activation steps (landing-page visit, trial start, onboarding completion) are supporting metrics — they only matter insofar as they feed paid conversion — so the formal test is run on paid conversion itself.

## 2. Hypotheses

- **Null hypothesis (H₀):** The new campaign experience does **not** increase the paid conversion rate. `p_treatment ≤ p_control`.
- **Alternate hypothesis (H₁):** The new campaign experience **increases** the paid conversion rate. `p_treatment > p_control`.

## 3. Test Design

| Parameter | Choice |
|-----------|--------|
| Test | Two-proportion **z-test** (comparing two independent conversion proportions) |
| Tail | **One-tailed** (right-tailed) |
| Significance level (α) | **0.05** |
| Decision rule | Reject H₀ if **p-value < 0.05** |

**Why one-tailed:** The business decision is directional — leadership only wants to launch the treatment if it is *better* than control. A one-tailed test matches that decision and is the appropriate framing. (For completeness the two-tailed p-value is reported as well, and the conclusion is unchanged under either.)

**Why a two-proportion z-test:** The outcome is binary (converted / not converted) measured on two independent groups with large samples (n ≈ 690 and 710, with > 20 successes in each group), so the normal approximation is valid.

## 4. Test Inputs

| Group | Conversions | Users | Rate |
|-------|------------:|------:|-----:|
| Control | 22 | 690 | 3.19% |
| Treatment | 50 | 710 | 7.04% |

Pooled proportion `p̂ = (22 + 50) / (690 + 710) = 0.0514`.

## 5. Test Output

| Statistic | Value |
|-----------|------:|
| Absolute lift (T − C) | **+3.85 pp** |
| Relative lift | **+120.9%** |
| Z-statistic | **3.264** |
| P-value (one-tailed) | **0.00055** |
| P-value (two-tailed) | 0.00110 |
| 95% confidence interval on lift | **[+1.56, +6.15] pp** |

(Test evidence saved as `screenshots/hypothesis_test_output.png`.)

## 6. Interpretation Logic

The decision rule is: reject H₀ when p-value < α (0.05).

The one-tailed p-value is **0.00055**, far below 0.05, so we **reject the null hypothesis**. The treatment group's paid conversion rate is statistically significantly higher than control. The 95% confidence interval on the lift is entirely positive ([+1.56, +6.15] pp) and does not contain zero, which corroborates the result and tells us the *true* lift is very unlikely to be negligible. The effect size is also large in business terms — conversion more than doubles.

**Probability framing:** if the new experience truly had no effect, there is only about a **0.055% chance** of observing a lift this large or larger by random sampling. That is strong evidence the improvement is real, not noise.

## 7. Connection to the Business Decision

A statistically significant, large lift in the North Star metric is the primary evidence required to launch the treatment. However, statistical significance on conversion **alone is not sufficient** — the recommendation must also confirm that guardrail metrics (refund rate, support-ticket rate, revenue quality, and segment-level performance) have not degraded in a way that offsets the gain. Those guardrail checks are evaluated in `outputs/recommendation_memo.md`. The hypothesis test clears the first and necessary bar; the guardrails determine the final launch shape.
