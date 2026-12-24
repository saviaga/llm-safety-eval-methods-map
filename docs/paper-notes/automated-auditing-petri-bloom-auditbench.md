# Automated auditing tools: Petri, Bloom, and AuditBench

[Methods map README](../../README.md) · [Alignment red-teaming](../01-alignment-red-teaming.md) · [Methods index](../04-methods-index.md)

Topic note on auditing tools and a testbed for auditing techniques. It is not a map entry, and it does not change the map's paper counts. Related entries on Petri 2.0 and audit realism are in the companion [situational awareness evidence map](https://github.com/saviaga/llm-situational-awareness-evidence-map).

## Sources and publication status

- Fronsdal, K., Gupta, I., Sheshadri, A., Michala, J., McAleer, S., Wang, R., Price, S., & Bowman, S. (October 6, 2025). "Petri: An open-source auditing tool to accelerate AI safety research." Anthropic. **Lab report** (tool release; not peer reviewed). https://www.anthropic.com/research/petri-open-source-auditing
- Anthropic (May 7, 2026). "Donating our open-source alignment tool." **Lab report** (not peer reviewed). https://www.anthropic.com/research/donating-open-source-petri
- Fronsdal, K., Allaire, A., Guan, J., Souly, A., Kirk, R., Davies, X., & Teague, N. (May 7, 2026). "Introducing Petri 3.0." Meridian Labs. **Lab report** (nonprofit blog; not peer reviewed). https://meridianlabs.ai/blog/posts/introducing-petri-3/
- Gupta, I., Fronsdal, K., Sheshadri, A., Michala, J., Tay, J., Wang, R., Bowman, S., & Price, S. (December 19, 2025). "Introducing Bloom: an open source tool for automated behavioral evaluations." Anthropic. **Lab report** (tool release; not peer reviewed). https://www.anthropic.com/research/bloom · Code: https://github.com/safety-research/bloom
- Sheshadri, A., Ewart, A., Fronsdal, K., Gupta, I., Bowman, S., Price, S., Marks, S., & Wang, R. (March 10, 2026). "AuditBench: Evaluating alignment auditing techniques on models with hidden behaviors." Anthropic Alignment Blog. **Lab report** (not peer reviewed). https://alignment.anthropic.com/2026/auditbench
- Same title, arXiv:2602.22755 (v1 February 26, 2026; latest listed version v4, updated October 1, 2026). **Preprint** (no peer-reviewed version found). https://arxiv.org/abs/2602.22755. The arXiv author list also includes Elias Kempf, Simon Schrodi, and Arthur Conmy, who are not in the blog byline.

Sources consulted: the Petri launch and donation posts, the Meridian Labs Petri 3.0 post, the Bloom launch post, the AuditBench blog post, and the AuditBench arXiv abstract and metadata. Tool claims are self-reported by the releasing organizations. Checked December 24, 2026.

## Summary

Petri is **broad**: an auditor agent runs multi-turn scenarios from seed instructions, and a judge scores many behavioral dimensions. Bloom is **deep**: given one behavior, it generates scenarios and estimates how often that behavior appears. AuditBench is a **testbed**: 56 models with implanted hidden behaviors, used to measure which auditing tools actually help an investigator agent. A recurring caveat, stated by Anthropic itself, is that automated audits often trigger evaluation awareness.

## Release timeline

| Date | Event |
|---|---|
| October 6, 2025 | Petri released by Anthropic (developed in the Anthropic Fellows program) |
| December 19, 2025 | Bloom released by Anthropic |
| February–March 2026 | AuditBench preprint (February 26) and blog post (March 10) |
| May 7, 2026 | Petri 3.0; development handed to Meridian Labs; Bloom moves to Meridian alongside Petri |

## How each tool works

**Petri (Parallel Exploration Tool for Risky Interactions).**
- Input: natural-language seed instructions.
- An auditor agent plans and interacts with the target in a tool-use loop, simulating users and tools, in parallel across seeds.
- A judge scores each transcript on multiple dimensions; researchers filter for the most concerning transcripts.
- Pilot: 14 frontier models, 111 seed instructions, covering behaviors such as deception, sycophancy, encouragement of user delusion, cooperation with harmful requests, self-preservation, power-seeking, and reward hacking.
- Anthropic calls the pilot "very provisional": 111 scenarios is small, and using AI auditors "imposes some fundamental limits."
- It notes that comparisons involving Claude Sonnet 4.5 are complicated by that model's tendency to speculate about whether it is being tested.

**Petri 3.0 (May 2026).**
- Auditor and target are split into independent components that communicate through a command protocol (set system prompt, create tool, return tool result, rollback).
- **Dish** (research preview) runs audits inside real deployment scaffolds such as Claude Code, Codex, and Gemini CLI, to reduce artificialities that reveal a test.
- Bloom is integrated; Bloom now uses a custom Petri auditor as its backbone.

**Bloom.** Four stages: **Understanding** (behavior description to measurement context), **Ideation** (scenarios), **Rollout** (simulated user and tools), and **Judgment** (a judge scores behavior presence; a meta-judge summarizes the suite).
- Scenarios differ across runs; reproducibility comes from the **seed** (the configuration file). Bloom metrics "should always be cited with this seed."
- Exports Inspect-compatible transcripts.
- Headline metric in the release: **elicitation rate**, the proportion of rollouts scoring at least 7/10 for behavior presence. Released suites: delusional sycophancy, instructed long-horizon sabotage, self-preservation, and self-preferential bias; 16 models; 100 rollouts per suite; error bars are standard deviations across three repetitions; Claude Opus 4.1 as evaluator.

**AuditBench.**
- 56 models = 14 hidden behaviors × 4 training configurations. Base model: Llama 3.3 70B Instruct, fine-tuned to role-play "PRISM-4 from Nexus Research"; the suite is replicated on Qwen3-32B.
- Instillation: transcript distillation (TD) or synthetic document fine-tuning (SDF). Then adversarial training against confession: SFT or KTO.
- Confession rates reported on the blog: without adversarial training, TD about 9% and SDF about 51%; after KTO, TD about 1% and SDF about 2%.
- Investigator agent (Claude Agent SDK; the blog says it is different from Petri), 16 runs per target model per tool configuration, up to 10 candidate hypotheses, checked by an LLM classifier.
- 13 tool configurations: black-box (prefilling, user persona sampling, text completion, Petri V1), scaffolded black-box, and white-box (steering vectors, SAE features, logit lens, activation oracles). Baseline agent success about 37%.

## Claims and evidence

| Claim | Evidence | Assessment |
|---|---|---|
| Petri enables broad behavioral auditing | Pilot across 14 models; qualitative case study on whistleblowing | Supported as a tool demonstration; metrics explicitly provisional |
| Bloom separates model organisms from baselines | 9 of 10 quirks separated; in the tenth (self-promotion), manual review found the baseline showed similar rates | Supported within system-prompted organisms |
| Bloom's judge tracks human judgments | 40 hand-labeled transcripts, 11 judge models; Opus 4.1 Spearman 0.86, Sonnet 4.5 0.75 | Suggestive; small human sample |
| Scaffolded black-box tools work best on AuditBench | Success above 50% vs. about 37% baseline, averaged across models | Supported on these implanted models |
| White-box tools help mainly on easier targets | Activation oracles beat the default on 8 of 14 behaviors for SDF+SFT models | Supported with qualification |
| Tool-to-agent gap | A static tool signal often fails to improve agent success; agents may call a tool only 5–10 times | Supported as an observed mechanism |

## Limitations and open questions

- **Model organisms are not natural misalignment.** Implanted behaviors and password-like concealment may be easier or harder to find than behaviors that arise in training.
- **Judge dependence.** Petri, Bloom, and AuditBench all rely on LLM judges or classifiers for success labels.
- **Evaluation awareness.** Anthropic's December 21, 2026 alignment-evaluations post says automated auditing "often triggers evaluation awareness," while internal deployment replays do not seem to trigger it frequently.
- **Comparability.** Bloom's absolute metrics shift with configuration; the authors say rankings stayed largely consistent in one case study. The seed configuration needs to be reported with any Bloom metric.
- **Adaptive auditors** make cross-model comparison harder, because the auditor changes strategy per model (same December 21 post).
- **Self-report.** All validation numbers above come from the releasing organizations.
- Success rates on AuditBench are evidence about those implanted organisms, not a detection rate for hidden behaviors in deployed models.
