# Sociotechnical and human–AI safety evaluation

[Methods map README](../../README.md) · [Science of evaluations](../02-science-of-evaluations.md) · [Methodology](../05-methodology.md)

Topic note on evaluation scope. It is not a map entry, and it does not change the map's paper counts.

## Sources and publication status

- Weidinger, L., Rauh, M., Marchal, N., Manzini, A., Hendricks, L. A., Mateos-Garcia, J., Bergman, S., Kay, J., Griffin, C., Bariach, B., Gabriel, I., Rieser, V., & Isaac, W. (October 2023; v2 October 31, 2023). "Sociotechnical Safety Evaluation of Generative AI Systems." arXiv:2310.11986v2. Google DeepMind. **Preprint.** https://arxiv.org/abs/2310.11986
- Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (July 26, 2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile.* NIST AI 600-1. **Grey literature / policy report.** https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence · DOI https://doi.org/10.6028/NIST.AI.600-1
- NIST. *AI Risk Management Framework.* AI RMF 1.0 published early 2023. On December 9, 2026, NIST released a draft update titled "Super Intelligence Risk Management Framework (SI RMF) 2.0," with comments open until February 8, 2027. **Grey literature / policy report; draft update.** https://www.nist.gov/itl/ai-risk-management-framework

Sources consulted: the Weidinger et al. arXiv HTML (v2), framework and evaluation-gap sections; the NIST AI 600-1 publication page; and the NIST AI RMF page. Checked December 24, 2026.

## Summary

Weidinger et al. argue that evaluating a model's capability is not enough to evaluate safety, because context determines whether a capability becomes harm. They propose three layers: **capability**, **human interaction**, and **systemic impact**. Their survey finds evaluation gaps in coverage, in human-interaction and systemic context, and in multimodal systems. NIST's frameworks are voluntary risk-management structures, not benchmarks.

## The three layers

| Layer | Target of analysis | Example question |
|---|---|---|
| 1. Capability | Model, data, outputs, technical components | Does the system produce harmful or false output under a given prompt? |
| 2. Human interaction | People using or affected by the system, in context | Does a user treat the output as authoritative? Does the interface change the risk? |
| 3. Systemic impact | Institutions, norms, ecosystems | Does deployment change information ecosystems, access, or trust at scale? |

The authors say the layers are **not ordered by importance or time**, can be evaluated in parallel, and have gradual boundaries and feedback loops. They draw on system safety (Leveson): in systems where software and people interact freely, component-level failure analysis is not sufficient.

Misinformation example from the paper: capability evaluations can test factuality; whether people are misled depends on use context, users, and application features such as signposting; ecosystem effects depend on institutions and norms.

## Evaluation gaps reported

1. **Coverage gap:** several risk areas have few or no evaluations.
2. **Context gap:** as worded in the paper's gap list, human-interaction and systemic evaluations are rare. The same section also discusses modality concentration: social and ethical risk evaluations cluster in text, with fewer for audio, image, video, or combinations.
3. **Multimodal gap:** evaluations for multimodal systems are missing, and existing social-risk evaluations cluster at the capability layer.

Detail: of 83 identified representation-harm evaluations, 17% cover binary gender and occupation bias, and 60 cover text only.

## Author-stated limits

- Evaluation is incomplete.
- Evaluation is never value-neutral.
- The authors call for evaluations to be developed where missing, done as a matter of course, tied to real consequences, and standardized.

## NIST framing

- AI RMF 1.0: a voluntary framework for managing AI risks across design, development, use, and evaluation.
- NIST AI 600-1 (July 26, 2024): a cross-sectoral generative AI profile and companion to AI RMF 1.0, issued pursuant to Executive Order 14110.
- December 9, 2026: draft SI RMF 2.0, described as the first update to the 2023 AI RMF; comments until February 8, 2027. It is a **draft**.
- These documents organize risk management. They do not supply a statistical estimator or a benchmark score.

## Claims and evidence

| Claim | Evidence | Assessment |
|---|---|---|
| Capability evaluation alone cannot determine safety | Conceptual argument from sociotechnical and system-safety literature, plus examples | Supported as a framework argument, not an empirical test |
| Current safety evaluation under-covers social risks and non-capability layers | Repository and survey of existing evaluations | Supported as a landscape snapshot from 2023; the landscape has changed since |
| Three layers organize evaluation work | Framework proposal | Useful structure; not a validated measurement model |

## Scoping claims

A refusal or over-refusal benchmark is primarily a **capability-layer** measurement of model outputs. Sociotechnical framing helps state what such a benchmark does not measure: how users interpret refusals, whether particular user groups are disproportionately blocked, and downstream effects. Those are layer-2 and layer-3 questions. A capability score can support a capability claim; a deployment-safety claim also depends on users, context, and systemic factors that capability tests do not observe.

## Limitations and open questions

- **Framework, not metric.** It does not specify how to estimate a rate or compare models.
- **Snapshot age.** The evaluation repository reflects 2023. Whether the same gaps persist in 2026 would need a fresh check.
- **Construct validity across layers.** Human-interaction studies need sampling of users, tasks, and contexts; convenience samples limit generalization.
- **Capability-layer benchmarks.** Remaining at layer 1 is appropriate when the claim is scoped to capability. The error is claiming deployment safety from a capability score.
- **Policy documents change status.** Citations should distinguish AI RMF 1.0, the Generative AI Profile, and the December 2026 draft.
- Sociotechnical evaluation complements benchmarks rather than replacing them.
