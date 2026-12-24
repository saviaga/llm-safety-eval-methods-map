# Adding Error Bars to Evals: statistical practice for language model evaluations

[Methods map README](../../README.md) · [Science of evaluations](../02-science-of-evaluations.md) · [Methods index](../04-methods-index.md)

Topic note. It is not a map entry, and it does not change the map's paper counts.

## Source and publication status

- Miller, E. (November 1, 2024). "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations." arXiv:2411.00640v1 [stat.AP]. Author affiliation on the paper: Anthropic. **Preprint** (no journal reference is listed on the arXiv record). https://arxiv.org/abs/2411.00640

Source consulted: the full arXiv HTML (v1). Checked December 24, 2026.

## Summary

The paper treats an evaluation as an experiment: questions are drawn from an unseen super-population, so a score is an estimate with a standard error. It gives central-limit-theorem (CLT) and clustered standard errors, shows that paired differences shrink the standard error of a model comparison, and gives a sample-size formula for power. Its real-data example shows that clustered standard errors can be **more than 3 times** the naive ones.

## Claims and evidence

| Claim | What is shown | Assessment |
|---|---|---|
| Evaluations are experiments and should report uncertainty | Analytical framework plus formulas; motivation from reporting practice | Supported as a methodological argument |
| Ignoring clustering makes standard errors too small | Table 4, Anthropic models: DROP clustered/naive ratio 3.05; RACE-H 1.10; MGSM 1.88 | Supported on those evaluations; the magnitude depends on intra-cluster correlation |
| Paired analysis reduces variance when models agree on item difficulty | Derivation: paired variance = unpaired variance − 2·Cov(x_A, x_B)/n | Supported analytically when score correlations are positive |
| New evaluations should have at least about 1,000 questions for good signaling | Worked example under parameters the author describes as fictional but reasonable: n ≈ 969 for δ = 0.03 | Illustrative, not a universal threshold |

## Method and equations

**Super-population.** Score s_i = x_i + ε_i, with conditional mean x_i and conditional variance σ_i².

**CLT standard error (Eq. 1):**

SE = sqrt( [Σ_i (s_i − s̄)² / (n − 1)] / n )

**Bernoulli special case (Eq. 2):** SE = sqrt( s̄(1 − s̄) / n ). Using this when scores are fractional (for example F1) tends to be conservative (too wide).

**95% confidence interval (Eq. 3):** s̄ ± 1.96 × SE.

**Clustered standard error (Eq. 4):**

SE_clustered = ( SE_CLT² + (1/n²) Σ_c Σ_i Σ_{j≠i} (s_{i,c} − s̄)(s_{j,c} − s̄) )^{1/2}

Clusters are independent draws; items inside a cluster are not. The paper names multilingual evaluations such as MGSM, "the same question translated into many languages," as clustered. A paired cross-lingual benchmark has the same structure, with the translation pair as the cluster.

**Unpaired comparison:** SE_{A−B} = sqrt(SE_A² + SE_B²).

**Paired standard error (Eq. 7):** the standard error of the per-question differences s_{A,i} − s_{B,i}. Equivalent form:

SE_paired = sqrt(SE_A² + SE_B² − 2·SE_A·SE_B·Corr(s_A, s_B))

The paired-and-clustered version is Eq. 8, computed on the differences within clusters.

**Variance reduction.** Resample each question K times and compute the standard error across question-level means. Pooling all K·n answers into one standard error is incorrect, because repeated answers to the same question are not independent. Next-token probabilities remove conditional variance for single-token evaluations. Lowering temperature just to shrink variance ("Don't touch the thermostat") can move variance into the conditional means or bias the estimator.

**Power (Eq. 9):**

n = (z_{α/2} + z_β)² (ω² + σ_A²/K_A + σ_B²/K_B) / δ²

where ω² = Var(x_A) + Var(x_B) − 2·Cov(x_A, x_B), and δ is the minimum detectable effect. Inverted (Eq. 10), it gives the minimum detectable effect for a fixed n. Cluster-adjusted versions are in Appendix C.

**Reporting recommendations.** Report n, the number of clusters, and the standard error next to the mean; for comparisons, report the pairwise difference, pairwise standard error, confidence interval, and score correlation.

## Application to paired cross-lingual evaluations

- The unit of clustering is the translation pair.
- Comparing two languages on the same pairs calls for the paired difference, clustered by pair. McNemar's test is the exact paired test for binary outcomes; Miller's paired standard error is the interval analogue. They answer related but not identical questions.
- Before scaling a small pilot, a minimum detectable effect computed with Eq. 10 from pilot variance justifies the target sample size.
- Report pairs and rows separately (for example, 30 pairs = 60 rows), and name the interval used for each rate (Wilson, CLT, or bootstrap).

## Limitations and open questions

- **CLT needs enough independent units.** With a few dozen pairs, normal-approximation intervals are shaky; for binary rare outcomes, Wilson or exact intervals and a pair-clustered bootstrap are useful checks. See [the note on prevalence measurement and rare harms](prevalence-measurement-and-rare-harms.md).
- **Clusters must be the right unit.** If the dependence is by pair, clustering by language or by model is the wrong correction.
- **Bootstrap.** The author's remark that the bootstrap is "unnecessary unless a complicated sampling scheme or estimator is being used" does not rule it out for ratio estimators, clustered binary outcomes, or judge-corrected rates.
- **Multiple comparisons.** The paper addresses the standard error of one comparison. Comparing many models, languages, or categories still inflates false positives unless corrected.
- **Super-population assumption.** Hand-curated safety prompts are not a random draw from all harmful requests. Standard errors describe sampling variability of the items evaluated, not coverage of the harm space.
- **Publication status.** The paper is widely used but remains a preprint.
- A wide confidence interval does not show that a difference is absent; it shows that the estimate is imprecise.
