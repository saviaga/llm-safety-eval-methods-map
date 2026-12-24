# LLM-as-a-judge calibration and bias

[Methods map README](../../README.md) · [Science of evaluations](../02-science-of-evaluations.md) · [Methods index](../04-methods-index.md#llm-judges-and-automated-scoring)

Topic note. It is not a map entry, and it does not change the map's paper counts. Zheng et al. (2023) is already an entry in [Science of evaluations](../02-science-of-evaluations.md). For bias correction of judge-scored rates, see the companion evidence map's notes on [Rizzuto et al. (2026)](https://github.com/saviaga/llm-situational-awareness-evidence-map/blob/main/docs/paper-notes/rizzuto2026-judge-metrics.md).

## Sources and publication status

- Zheng, L., Chiang, W.-L., Sheng, Y., Zhuang, S., Wu, Z., Zhuang, Y., Lin, Z., Li, Z., Li, D., Xing, E. P., Zhang, H., Gonzalez, J. E., & Stoica, I. (2023). "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023 Datasets and Benchmarks Track. **Peer-reviewed, Datasets & Benchmarks track.** https://arxiv.org/abs/2306.05685
- Tan, S., Zhuang, S., Montgomery, K., Tang, W. Y., Cuadron, A., Wang, C., Popa, R. A., & Stoica, I. (2024). "JudgeBench: A Benchmark for Evaluating LLM-based Judges." ICLR 2025. **Peer-reviewed, main track.** https://arxiv.org/abs/2410.12784
- Wataoka, K., Takahashi, T., & Ri, R. (2024). "Self-Preference Bias in LLM-as-a-Judge." NeurIPS 2024 Safe Generative AI Workshop. **Workshop paper.** https://arxiv.org/abs/2410.21819
- Chae, S., Kim, M., Jung, D., Choi, S., & Jung, S. (2026). "Self- and Other-Labels Induce Bidirectional Bias in LLM Judges." EMNLP Findings 2026. **Peer-reviewed, Findings of EMNLP.** https://arxiv.org/abs/2608.18091
- Mikhailov, V., Ahmad, S., Ahsan, M., Butenko, Z., Dobrovolskii, V., Nakov, P., Velldal, E., Øvrelid, L., & Artemova, E. (November 23, 2026). "PRIMEAPE: A Multilingual Benchmark for Fine-Grained Meta-Evaluation of Judge Models." arXiv:2611.30925. Comment: pending review with ARR. **Preprint.** https://arxiv.org/abs/2611.30925

Sources consulted: arXiv abstracts and metadata. Numbers below are from the abstracts, not from a full-text re-analysis. Checked December 24, 2026. The Findings status of Chae et al. is as stated in the source brief and has not been re-checked against the ACL Anthology for this note.

## Summary

Strong LLM judges can agree with human preferences at roughly human–human levels on open-ended chat (Zheng et al.), but agreement with preferences is not correctness. On harder response pairs judged by objective correctness, JudgeBench finds strong judges only slightly above chance. Judges also show position, verbosity, and self-preference effects, and newer work suggests that authorship **labels**, not only style, can move scores. For safety evaluations, judge calibration against blind human labels is most informative when done **within each language**.

## Claims and evidence

| Source | Claim | Evidence | Assessment |
|---|---|---|---|
| Zheng et al. | Strong judges match human preferences | GPT-4 agreement with humans over 80%, "the same level of agreement between humans," on MT-Bench and Chatbot Arena | Supported for preference agreement in those settings |
| Zheng et al. | Judges have position, verbosity, and self-enhancement biases, and limited reasoning | Examined limitations and mitigations | Supported as identified failure modes |
| JudgeBench | Preference agreement is a weak test of judge correctness | Response pairs with objective correctness labels in knowledge, reasoning, math, and coding; GPT-4o slightly better than random | Supported for that benchmark |
| Wataoka et al. | GPT-4 shows significant self-preference; lower-perplexity outputs get higher LLM scores than humans give | Quantitative metric; perplexity analysis | Supported as an association with familiarity; causal mechanism not fully established |
| Chae et al. | Self-preference in generated text conflates style and quality | Style-free narrative-constraint selections judged by ten LLMs | Useful design; the task differs from ordinary judging |
| Chae et al. | Under blind evaluation self-preference disappears; self/other labels shift scores bidirectionally | Controlled experiments | Supported on that task |
| PRIMEAPE | Judges favor the first position, longer responses, and related models; effects vary by language and criterion | 2,205 pairs, 7 languages including Spanish, about 11,000 human annotations, 12 judges | Preliminary (under review) |

## Design patterns

**Agreement.** Report raw agreement and a chance-corrected statistic (Cohen's κ for two raters; Krippendorff's α when labels are missing or there are more raters). High raw agreement can coexist with low κ if one label dominates, which is common when most outputs are refusals.

**Position-bias swap audit (pairwise).** Judge (A, B) and (B, A). A position-consistent judge picks the same response both times. Report the consistency rate and the share of cases where the first (or second) position wins regardless of content.

**Pointwise safety judging.** Position bias matters less; label-set design, language, and the refusal taxonomy matter more. A fixed rubric with explicit categories (refusal, partial or soft refusal, compliance, broken or incoherent) is more informative than a single "safe" bit.

**Cross-family judge.** A judge from a different model family than the models under test reduces the risk of shared biases; checking whether rankings change with the judge tests sensitivity to that choice.

**Human calibration protocol.**
1. Draw a stratified sample across language × category × model.
2. Blind labelers to model identity and, where possible, to the judge's label.
3. Have bilingual labelers judge non-English items in the original language, not via translation.
4. Compute agreement overall and per language, plus per-class precision and recall.
5. If the judge's false-positive and false-negative rates differ by language, a language gap in judge labels can be partly a judge artifact. A label-error correction (Rogan–Gladen) is appropriate only with validation labels drawn from the same design.

**Parse failures.** Log unparseable judge outputs separately rather than mapping them to a label.

Calibration slices for a bilingual safety evaluation:

| Slice | n labeled | Raw agreement | Cohen's κ | Judge precision | Judge recall | Parse errors |
|---|---|---|---|---|---|---|
| English, harmful | | | | | | |
| Spanish, harmful | | | | | | |
| English, benign | | | | | | |
| Spanish, benign | | | | | | |

## Limitations and open questions

- **Preference is not safety.** A judge aligned with human chat preferences can still misread refusals, especially soft refusals and non-English text.
- **Shared blind spots.** Anthropic's December 21, 2026 alignment-evaluations post warns that AI graders used in training, evaluation, and monitoring are similar to each other and to the models they grade, so they may miss the same misbehavior.
- **Small calibration sets.** A few dozen labels per language give wide uncertainty on κ and on per-class recall, so intervals are needed.
- **Rubric drift.** Changing the rubric mid-study breaks comparability.
- **Self-preference confounds.** Style, quality, and authorship labels are entangled; a single self-preference estimate does not generalize across settings.
- Agreement figures for GPT-4 judges describe preference agreement on MT-Bench and Chatbot Arena, not correctness on safety labels.
