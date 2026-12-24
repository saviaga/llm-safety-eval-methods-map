# Prevalence measurement and rare harms

[Methods map README](../../README.md) · [Science of evaluations](../02-science-of-evaluations.md) · [Methods index](../04-methods-index.md)

Topic note on estimating rare outcomes. It is not a map entry, and it does not change the map's paper counts.

## Sources and publication status

- Dobi, A., Manickavasagam, A., Thompson, B., Yang, X., & Farooq, F. (arXiv February 19, 2026; v2 August 17, 2026). "Measuring the Prevalence of Policy Violating Content with ML Assisted Sampling and LLM Labeling." arXiv:2602.18518v2. **Preprint.** https://arxiv.org/abs/2602.18518
- Wei, J. T.-Z., Zufall, F., & Jia, R. (2024). "Operationalizing content moderation "accuracy" in the Digital Services Act." AIES 2024. **Peer-reviewed, archival conference (FAccT/AIES).** https://arxiv.org/abs/2305.09601
- Wilson, E. B. (1927). "Probable inference, the law of succession, and statistical inference." *Journal of the American Statistical Association*, 22(158), 209–212. **Peer-reviewed.**
- Clopper, C. J., & Pearson, E. S. (1934). Exact binomial confidence interval based on the binomial distribution. **Peer-reviewed** (standard method).

Sources consulted: the Dobi et al. arXiv HTML (v2), sections 3–6 and limitations; the Wei et al. abstract. Checked December 24, 2026. For CLT intervals on ordinary evaluation scores, see [the note on error bars for evals](miller2024-error-bars-for-evals.md).

## Summary

When harms are rare, a uniform sample mostly returns negatives, raw accuracy is uninformative, and the false-positive rate of the labeler can dominate the estimate. The measurement response is a probability sample with known inclusion probabilities, inverse-probability weighting, intervals that behave well near zero, and a check of label error. The same logic applies to rare severe failures inside a safety evaluation.

## Estimand

Dobi et al. define **exposure-weighted prevalence**: the fraction of user views (impressions) that went to policy-violating content on a given day.

θ = Σ_j C_j Y_j / Σ_j C_j

C_j is the impressions of content unit j; Y_j is the violation label. This concerns what users see, not the fraction of posted items that violate policy. Segment prevalence θ_g uses segment impressions C_jg. One daily sample is designed to support many segments.

## Sampling and estimation

**Weights.** w_j = C_j^ν (s_j^γ + ε), with an auxiliary risk score s_j used only for sampling, never as a label.
- ν = 0, γ = 0: roughly uniform over content units.
- ν = 1, γ = 0: proportional to impressions.
- ν = 1, γ = 1: impressions × model risk score (the production setting described).
- ε > 0 keeps every in-frame unit at nonzero probability, including unscored items.

**Hansen–Hurwitz ratio estimator (probability-proportional-to-size sampling with replacement):**

θ̂ = Σ_i (z_i / p_{J_i}) / Σ_i (x_i / p_{J_i}), with x_i = C and z_i = C·Y.

Without replacement, a Horvitz–Thompson or Hájek-style ratio is the alternative.

**Uncertainty.** Taylor linearization for the ratio; 95% CI θ̂ ± 1.96·sqrt(Var̂). Bootstrap over the day's draws when weights are heavy-tailed. The Kish effective sample size is informative because variable weights reduce precision.

**Stratified auditing (Wei et al.).** For "accuracy" under the Digital Services Act, the authors argue that precision and recall are the informative metrics under class imbalance, and show in simulation that recall can be estimated efficiently with stratified sampling using trained classifiers.

## Label error

If the labeler has sensitivity r and false-positive rate f, and errors are homogeneous:

θ^(L) = r·θ + f·(1 − θ)

For rare policies, false positives dominate. The paper's illustration: at θ = 0.1%, even f = 0.1% makes roughly half of measured positives false detections. False positives add f·(1 − θ), which stays near f when θ is tiny, while missed cases subtract only (1 − r)·θ, which shrinks with θ, so relative bias is driven by f/θ.

**Rogan–Gladen correction:** θ = (θ^(L) − f) / (r − f), with uncertainty from sampling plus validation uncertainty on (r, f).

Estimate (r, f) on validation items drawn from the same probability design, because convenience samples misstate exposure-weighted error rates. Operational rule of thumb in the paper: consider correction when f̂ ≳ 0.1 · θ̂^(L).

## Intervals for small counts

**Wald interval** p̂ ± z·sqrt(p̂(1−p̂)/n) behaves badly near 0 or 1 and can have zero width at p̂ = 0.

**Wilson score interval** (Wilson, 1927) is asymmetric, avoids overshoot and zero-width intervals, and has coverage closer to nominal for small n or extreme p.

With z = 1.96, n trials, and p̂ = x/n:

center = (p̂ + z²/(2n)) / (1 + z²/n)

half-width = [z / (1 + z²/n)] · sqrt( p̂(1−p̂)/n + z²/(4n²) )

**Clopper–Pearson** is the exact interval from binomial tail probabilities. It is conservative: coverage is at least nominal, often above it.

**Rule of three.** If zero events are observed in n independent trials, an approximate 95% upper bound is 3/n. For example, zero harmful outputs in 60 independent trials gives an approximate upper bound of 3/60 = 0.05; a Wilson or Clopper–Pearson interval gives a more precise bound. Zero observed harms is not evidence of zero risk.

**Clustering caveat.** Wilson and Clopper–Pearson assume independent Bernoulli trials. If items are paired across languages, or several outputs come from the same prompt, these intervals apply within a stratum only with that caveat, or a cluster bootstrap is needed.

## Claims and evidence

| Claim | Evidence | Assessment |
|---|---|---|
| ML-assisted probability sampling can concentrate labels on high-risk, high-exposure content while remaining unbiased | Design-based estimator; empirical efficiency results in the preprint | Supported as a design; production efficiency figures are the authors' |
| Labeler false-positive rate dominates rare-event prevalence error | Algebra of the label-error equation plus a sensitivity study | Supported analytically under the stated error model |
| DSA "accuracy" should be read as precision and recall | Legal interpretation plus simulation of stratified recall estimation | Supported as an operational proposal; the authors note legal underspecification |
| Wald intervals are adequate for rare-harm rates | Standard interval literature shows poor behavior near boundaries | Not adequate near 0; prefer Wilson or exact intervals |

## Limitations and open questions

- **Wrong denominator.** Item prevalence and impression prevalence answer different questions.
- **Score drift.** If the auxiliary model changes, weights change; the paper notes this can widen intervals rather than bias the reweighted estimate.
- **Heavy-tailed weights.** A few high-weight positives can dominate; influence and effective sample size are worth checking.
- **Correlated label error.** If labeler errors vary with language, risk, or exposure, a single (r, f) correction is wrong.
- **Precision–recall tradeoff under imbalance.** A high-precision classifier can still miss most violations, so recall needs its own estimate.
- **Publication status.** The prevalence system paper is a preprint.
