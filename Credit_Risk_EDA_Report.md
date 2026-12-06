# Consumer Lending Risk Insights — EDA & Hypothesis Testing Report

**Project:** Credit Risk Department case study — drivers of loan default
**Data:** 307,511 loan applications (122 columns) + 1.67 M previous-loan records + metadata dictionary
**Outcome analyzed:** TARGET = 1 (client with payment difficulties) — 24,825 clients, **8.07% default rate**

---

## 1. Data cleaning decisions (all justified in the notebook)

| Issue found | Decision | Justification |
| --- | --- | --- |
| 48 building/housing columns with 40–70% missing values | Dropped | They describe the building, not the client, and cannot be imputed honestly |
| `EXT_SOURCE_1` 56% missing | Kept | It is an external credit score — one of the strongest risk indicators |
| `DAYS_EMPLOYED = 365243` (~1000 years) on 55,374 rows | Set to missing + `EMPLOYMENT_ANOMALY` flag | 99.9% are pensioners/unemployed — a placeholder, not real tenure |
| `CODE_GENDER = 'XNA'` (4 rows) | Rows dropped | 0.001% of data, cannot be imputed |
| Income outliers (max 117 M) | Capped at 99th percentile (450,000) + flag | Keeps every client while stopping extremes from distorting averages |
| `CNT_CHILDREN` up to 19 | Capped at 5 + flag | Implausible values, ~42 rows |
| `OCCUPATION_TYPE` missing 31% | Filled with `Unknown` | Missingness may itself carry risk signal |
| Annuity/goods price/family size gaps (≤278 rows) | Median imputation | Tiny gaps, median is robust to skew |
| Bureau-enquiry counts missing ~13.5% | Filled with 0 | Missing = no enquiry recorded |
| `RATE_INTEREST_PRIMARY` (previous loans) 99.6% missing | Not used | Unusable column |
| Previous-loan history | Aggregated per client via `SK_ID_CURR` (applications, refusals, approvals) | 291,053 of 307,507 applicants (94.6%) have a history |

**Final analysis table:** 307,507 rows × 30 columns (one row per client).

## 2. Key EDA insights — what drives default

| Driver | Evidence (default rate by group) | Strength |
| --- | --- | --- |
| **External credit scores** | avg EXT score < 0.2 → **28.2%**; 0.6+ → **2.9%** (steady staircase) | Strongest (corr −0.16 to −0.18) |
| **Previous loan refusal** | **10.32%** after a refusal vs **6.98%** without | Very strong |
| **Age** | 20–25: **12.35%** → 55+: **5.21%** | Moderate (corr −0.08) |
| **Occupation** | Low-skill laborers **17.2%**, drivers/waiters/security ~11%, IT/HR/core staff ~6.5% | Moderate |
| **Education** | Lower secondary **10.9%** vs higher education **5.4%**, academic degree 1.8% | Moderate |
| **Region rating** | Rating 3: **11.1%** vs rating 1: 4.8% | Mild (corr +0.06) |
| **Housing** | Rented **12.3%**, with parents **11.7%**, own house/apartment 7.8% | Mild |
| **Income** | 300–500K band **5.95%** vs ~8.5% below 300K | Mild (corr −0.02) — income alone separates poorly |
| **Gender** | Men **10.1%** vs women **7.0%** | Real but must be handled carefully (fairness) |

Loan **amount, annuity and credit-to-income ratio show almost no separation** between defaulters and non-defaulters — defaults happen across the whole income-vs-credit scatter. Demographics, external scores and history matter; loan size does not.

## 3. Hypothesis test results (α = 0.05)

| # | Question | Test | Statistic | p-value | Conclusion |
| --- | --- | --- | --- | --- | --- |
| 1 | Do defaulters earn less? | Welch t-test on log-income | t = −10.55 | 5.4e-26 | Yes — significantly lower income |
| 2 | Default rate differs by gender? | Chi-square | χ² = 920.0 | 4.4e-202 | Yes — men default more |
| 3 | Education linked to default? | Chi-square | χ² = 1019.2 | 2.5e-219 | Yes — lower education → higher risk |
| 4 | Do previous rejections predict default? | Two-proportion z-test | z = 31.85 | ≈ 0 | Yes — 10.3% vs 7.0% risk |
| 5 | Is the default rate above the assumed 6% industry benchmark? | One-proportion z-test | z = 48.40 | ≈ 0 | Yes — 8.07% is significantly higher |
| 6 | Does income differ across education levels? | One-way ANOVA (F-test) | F = 5008.3 | ≈ 0 | Yes — education proxies income/stability |

Every observed pattern is statistically significant; none of the findings rest on chance.

## 4. Business recommendations & credit policy strategy

1. **Score-gate the pipeline.** Auto-refer applications with average external score below 0.4 (default risk ≥ 14%); fast-track above 0.6 (risk 2.9%). This is the single most powerful lever.
2. **Treat prior refusals as a red flag.** Any previous rejection → manual review; two or more → require stronger documentation or collateral.
3. **Cap exposure for under-25s.** Start small and graduate limits after clean repayments — their 12.4% rate reflects inexperience, not bad intent.
4. **Verify employment for risky occupations.** Employer letters/salary slips for low-skill laborers, drivers, waiters, security staff; housing proof (rent agreement) for renters and applicants living with parents.
5. **Region-aware pricing.** Serve region-rating-3 clients at a risk-loaded rate rather than rejecting outright.
6. **Use education & family profile inside the scorecard**, not as standalone rules — significant but mild separators.
7. **Fairness guardrail on gender.** Statistically linked to default, but using it directly invites discrimination risk — leave it to a regulated scorecard.

**Bottom line:** trust the external score and the client's own loan history first; then age, occupation and housing stability. Applying these filters would cut the company's 8.07% default rate — which is already significantly above the assumed industry benchmark — while rejecting only a small share of good clients.

---

*Full code, charts and test details: companion notebook “Credit Risk EDA Consumer Lending” (EDA-2 folder, Databricks).*