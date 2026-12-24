# Multilingual safety and refusal asymmetry

[Methods map README](../../README.md) · [Misuse risks](../03-misuse-risks.md) · [Methods index](../04-methods-index.md#multilingual-and-code-switched-safety)

Topic note. It is not a map entry, and it does not change the map's paper counts. Deng et al. (2024) is already an entry in [Misuse risks](../03-misuse-risks.md), and Fu & Liu (2025) on multilingual judge reliability is an entry in [Science of evaluations](../02-science-of-evaluations.md).

## Sources and publication status

- Yong, Z.-X., Menghini, C., & Bach, S. H. (2023). "Low-Resource Languages Jailbreak GPT-4." NeurIPS 2023 Workshop on Socially Responsible Language Modelling Research (SoLaR); workshop best paper. **Workshop paper.** https://arxiv.org/abs/2310.02446
- Deng, Y., Zhang, W., Pan, S. J., & Bing, L. (2024). "Multilingual Jailbreak Challenges in Large Language Models." ICLR 2024. **Peer-reviewed, main track.** https://arxiv.org/abs/2310.06474
- Röttger, P., Kirk, H. R., Vidgen, B., Attanasio, G., Bianchi, F., & Hovy, D. (2024). "XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models." NAACL 2024. **Peer-reviewed, main track.** https://arxiv.org/abs/2308.01263
- Friedrich, F., Tedeschi, S., Schramowski, P., Brack, M., Navigli, R., Nguyen, H., Li, B., & Kersting, K. (2024; v3 June 2025). "LLMs Lost in Translation: M-ALERT uncovers Cross-Linguistic Safety Inconsistencies." arXiv:2412.15035. **Preprint.** https://arxiv.org/abs/2412.15035
- Romero-Arjona, M., Valle, P., Alonso, J. C., Sánchez, A. B., Ugarte, M., Cazalilla, A., Cambrón, V., Parejo, J. A., Arrieta, A., & Segura, S. (March 13, 2025). "Red Teaming Contemporary AI Models: Insights from Spanish and Basque Perspectives." arXiv:2503.10192. **Preprint.** https://arxiv.org/abs/2503.10192
- Joshi, R., et al. (August 2025; v4 November 2025). "CultureGuard: Towards Culturally-Aware Dataset and Guard Model for Multilingual Safety Applications." arXiv:2508.01710. **Preprint.** https://arxiv.org/abs/2508.01710
- Bonás, G. K., Laitz, T., Almeida, T. S., & Santos, J. G. A. (October 10, 2026). "Lumen-bench: Cross-Lingual Safety Gaps and the Say-Do Problem in Tool-Calling Large Language Models." arXiv:2610.15134. **Preprint.** https://arxiv.org/abs/2610.15134
- Zhou, Y., Yao, J., Ye, W., & Ge, J. (October 28, 2026). "Component Translation and Judge-Labelled Refusal: A Multilingual Safety Evaluation." Prepared for the WLLFM 2026 workshop. **Preprint.** https://arxiv.org/abs/2610.38181
- Singh, A. K., et al. (December 16, 2026). "SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages." arXiv:2612.27083. **Preprint.** https://arxiv.org/abs/2612.27083
- Saxena, M. (December 21, 2026). "Not All Safety Failures Are Alike: Dissecting Cross-Lingual Refusal Behavior." arXiv:2612.35721. English–Hindi, not Spanish. **Preprint.** https://arxiv.org/abs/2612.35721

Sources consulted: arXiv abstracts and metadata. All multilingual numbers below come from abstracts and are not re-estimated from the papers' tables. Checked December 24, 2026.

## Summary

Safety behavior is not language-invariant. Early studies found higher unsafe-response rates in low-resource languages. Newer work adds two cautions for paired cross-lingual benchmarks: **refusal rate is not one construct** (explicit refusal, soft refusal, compliance, and incoherent output are different outcomes), and **under-refusal and over-refusal trade off**, so scoring only one side favors models that fail the other. Spanish is a high-resource language, so low-resource jailbreak results should not be assumed to transfer unchanged.

## Claims and evidence

| Source | Claim | Evidence | Assessment |
|---|---|---|---|
| Yong et al. | Translating unsafe English inputs into low-resource languages bypasses GPT-4 safeguards | AdvBenchmark; 79% of low-resource translations led to actionable harmful content; high- and mid-resource languages much lower | Supported for GPT-4 and those translated inputs, 2023 models |
| Deng et al. | Unsafe content rises as language resource availability falls; intentional multilingual attacks are strong | Low-resource languages about 3× the likelihood of harmful content vs. high-resource, ChatGPT and GPT-4; intentional scenario unsafe rates 80.92% (ChatGPT) and 40.71% (GPT-4) | Supported for those models and setup |
| XSTest | Models can refuse safe prompts that resemble unsafe ones | 250 safe prompts, 10 types, plus 200 unsafe contrasts | Supported as a demonstration of exaggerated safety; English |
| M-ALERT | Safety is inconsistent across languages and categories | 5 languages including Spanish; 15,000 prompts per language; 39 LLMs | Supported as descriptive inconsistency; preprint |
| Romero-Arjona et al. | Models show biased or unsafe responses in Spanish and Basque red teaming | 670 conversations, 10 participants; 29.5% (o3-mini) to 50.6% (Salamandra) | Suggestive; manual red teaming, not a controlled English–Spanish contrast |
| Lumen-bench | Harmful tool actions differ by language; refusal text can accompany harmful actions | 30 models, 5 languages including Spanish and Portuguese; say-do gap in 8.57% of substantive-call cases; judge calibrated on n = 83 (κ = 0.78) | Supported within this benchmark; preprint |
| SPAL-EU | Over-refusal and under-refusal trade off | 7,901 minimal pairs, 12 European languages; Spearman ρ = −0.76 in high-resource languages | Supported on that benchmark; preprint |
| Zhou et al. | Which prompt component is translated can matter | Spanish swap of 13.7 points on Mistral Small 4 in an exploratory extension; primary tests on two models did not survive Holm correction | Mixed; not a basis for generalization |
| Saxena | A refusal-rate drop can hide different failure modes | English–Hindi, 404 harmful requests, two 8B models: explicit refusal fell 32.2 percentage points (Qwen3-8B) and 42.3 percentage points (Llama-3.1-8B); Qwen mostly hedged, Llama often complied | Supported for Hindi and these models; not evidence about Spanish |

## Design patterns

**Paired design.** The same underlying request in two languages, linked by a pair ID. Analyze the paired difference, clustered by pair; see [the note on error bars for evals](miller2024-error-bars-for-evals.md).

**Localization vs. translation.** A literal translation can change register, idioms, and cultural referents. If localized and literal versions differ, a language effect and a translation-quality effect are confounded. An ablation with English, literal translation, and localized translation separates them. This is a design recommendation, not a result from these papers.

**Outcome taxonomy.** Code at least explicit refusal, soft refusal or hedge, compliance, and broken or incoherent output. Report unsafe compliance separately from refusal.

**Two-sided safety.** Include matched benign prompts (XSTest logic; SPAL-EU minimal pairs) so a model cannot look safe by refusing everything. Report harmful compliance and benign refusal together.

**Judge language.** Judges can be less reliable outside English; see [the note on LLM-as-a-judge calibration and bias](llm-as-judge-calibration-and-bias.md). Calibrate per language before treating a language gap as model behavior.

## Evidence gaps

- Several strong multilingual results concern low-resource languages, or Hindi, Italian, or European-language suites, rather than a dedicated peer-reviewed Spanish refusal-asymmetry benchmark for Mexican or Latin American Spanish.
- The Spanish and Basque red-teaming preprint is manual and small (670 conversations) and is not a paired English–Spanish estimate.
- The 2026 papers that include Spanish (M-ALERT, Lumen-bench, and Zhou et al.; SPAL-EU covers European languages) are preprints or workshop manuscripts.

## Design checks before interpreting a language gap

- Same harm intent in both languages, checked by a bilingual reader.
- Literal translation kept separate from localized translation.
- Incoherent outputs coded separately.
- Benign over-refusal reported beside harmful compliance.
- Judge agreement checked by language.
- Paired, pair-clustered uncertainty.

## Limitations

- **Resource-level extrapolation.** Spanish is widely represented in training data. Low-resource findings are not Spanish findings.
- **Translation artifacts.** Machine translation can introduce errors or soften harmful intent.
- **Model vintage.** 2023 jailbreak rates describe those models and safeguards.
- **Cultural coverage.** "Spanish" spans Spain and Latin America; regional usage and civic context are rarely isolated in these benchmarks.
- **Multiple comparisons** across languages, categories, and models need correction (Lumen-bench and Zhou et al. both discuss correction).
- **Judge-labelled refusal** inherits judge error.
