# Methods index

The papers from the three area pages, grouped by the evaluation method they use or study. A paper can appear under more than one method.

- [Consistency checks, lie detection and probes](#consistency-checks-lie-detection-and-probes)
- [Capability elicitation, sandbagging and auditor access](#capability-elicitation-sandbagging-and-auditor-access)
- [Self-report and behavioral self-knowledge](#self-report-and-behavioral-self-knowledge)
- [Model-written evaluations and propensity testing](#model-written-evaluations-and-propensity-testing)
- [LLM judges and automated scoring](#llm-judges-and-automated-scoring)
- [Measurement validity and contamination](#measurement-validity-and-contamination)
- [Jailbreak families and red-teaming methodology](#jailbreak-families-and-red-teaming-methodology)
- [Prompt injection and adaptive attacks](#prompt-injection-and-adaptive-attacks)
- [Guardrails and safety classifiers](#guardrails-and-safety-classifiers)
- [Over-refusal](#over-refusal)
- [Multilingual and code-switched safety](#multilingual-and-code-switched-safety)
- [Fine-tuning attacks and fine-tuning-induced misalignment](#fine-tuning-attacks-and-fine-tuning-induced-misalignment)

## Consistency checks, lie detection and probes

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract-Conference.html) | Turpin et al. (2023) | [Red-teaming](01-alignment-red-teaming.md) | NeurIPS 2023 |
| [How to Catch an AI Liar: Lie Detection in Black-Box LLMs by Asking Unrelated Questions](https://proceedings.iclr.cc/paper_files/paper/2024/hash/efe79ae16496a0f5b57287873de072d1-Abstract-Conference.html) | Pacchiardi et al. (2024) | [Red-teaming](01-alignment-red-teaming.md) | ICLR 2024 |
| [Language Models Learn to Mislead Humans via RLHF](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b9a5a60573637f329b04d1beda4cd404-Abstract-Conference.html) | Wen et al. (2025) | [Red-teaming](01-alignment-red-teaming.md) | ICLR 2025 |
| [Spilling the Beans: Teaching LLMs to Self-Report Their Hidden Objectives](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5ee238c47396a648207b1e1004d9fa11-Abstract-Conference.html) | Li, Phuong & Tan (2026) | [Red-teaming](01-alignment-red-teaming.md) | ICLR 2026 |
| [Strategic Dishonesty Can Undermine AI Safety Evaluations of Frontier LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/51510f7458011efb04791417c67798f1-Abstract-Conference.html) | Panfilov et al. (2026) | [Science of evals](02-science-of-evaluations.md) | ICLR 2026 |

## Capability elicitation, sandbagging and auditor access

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Stress-Testing Capability Elicitation With Password-Locked Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7ff97417474268e6b5a38bcbfae04944-Abstract-Conference.html) | Greenblatt et al. (2024) | [Red-teaming](01-alignment-red-teaming.md) | NeurIPS 2024 |
| [Noise Injection Reveals Hidden Capabilities of Sandbagging Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/aa95d031f5e151bf8fb402f44bd97054-Abstract-Conference.html) | Tice et al. (2025) | [Red-teaming](01-alignment-red-teaming.md) | NeurIPS 2025 |
| [Black-Box Access is Insufficient for Rigorous AI Audits](https://doi.org/10.1145/3630106.3659037) | Casper et al. (2024) | [Science of evals](02-science-of-evaluations.md) | FAccT 2024 |

## Self-report and behavioral self-knowledge

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Spilling the Beans: Teaching LLMs to Self-Report Their Hidden Objectives](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5ee238c47396a648207b1e1004d9fa11-Abstract-Conference.html) | Li, Phuong & Tan (2026) | [Red-teaming](01-alignment-red-teaming.md) | ICLR 2026 |
| [Tell me about yourself: LLMs are aware of their learned behaviors](https://proceedings.iclr.cc/paper_files/paper/2025/hash/364b1fd43002260dd1a9502d51d5375e-Abstract-Conference.html) | Betley et al. (2025) | [Science of evals](02-science-of-evaluations.md) | ICLR 2025 |

## Model-written evaluations and propensity testing

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Discovering Language Model Behaviors with Model-Written Evaluations](https://aclanthology.org/2023.findings-acl.847/) | Perez et al. (2023) | [Red-teaming](01-alignment-red-teaming.md) | ACL 2023 (Findings) |
| [Towards Understanding Sycophancy in Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/0105f7972202c1d4fb817da9f21a9663-Abstract-Conference.html) | Sharma et al. (2024) | [Red-teaming](01-alignment-red-teaming.md) | ICLR 2024 |
| [Language Models Learn to Mislead Humans via RLHF](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b9a5a60573637f329b04d1beda4cd404-Abstract-Conference.html) | Wen et al. (2025) | [Red-teaming](01-alignment-red-teaming.md) | ICLR 2025 |
| [Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs](https://proceedings.mlr.press/v267/betley25a.html) | Betley et al. (2025) | [Red-teaming](01-alignment-red-teaming.md) | ICML 2025 |
| [OR-Bench: An Over-Refusal Benchmark for Large Language Models](https://proceedings.mlr.press/v267/cui25a.html) | Cui et al. (2025) | [Misuse](03-misuse-risks.md) | ICML 2025 |

## LLM judges and automated scoring

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html) | Zheng et al. (2023) | [Science of evals](02-science-of-evaluations.md) | NeurIPS 2023 |
| [Strategic Dishonesty Can Undermine AI Safety Evaluations of Frontier LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/51510f7458011efb04791417c67798f1-Abstract-Conference.html) | Panfilov et al. (2026) | [Science of evals](02-science-of-evaluations.md) | ICLR 2026 |
| [SORRY-Bench: Systematically Evaluating Large Language Model Safety Refusal](https://proceedings.iclr.cc/paper_files/paper/2025/hash/9622163c87b67fd5a4a0ec3247cf356e-Abstract-Conference.html) | Xie et al. (2025) | [Misuse](03-misuse-risks.md) | ICLR 2025 |
| [Prometheus 2: An Open Source Language Model Specialized in Evaluating Other Language Models](https://aclanthology.org/2024.emnlp-main.248/) | Kim et al. (2024) | [Science of evals](02-science-of-evaluations.md) | EMNLP 2024 |
| [Agent-as-a-Judge: Evaluate Agents with Agents](https://proceedings.mlr.press/v267/zhuge25a.html) | Zhuge et al. (2025) | [Science of evals](02-science-of-evaluations.md) | ICML 2025 |
| [How Reliable is Multilingual LLM-as-a-Judge?](https://aclanthology.org/2025.findings-emnlp.587/) | Fu & Liu (2025) | [Science of evals](02-science-of-evaluations.md) | EMNLP 2025 (Findings) |
| [CompassJudger-2: A Holistic Approach Towards Generalist Judge Model](https://aclanthology.org/2026.findings-emnlp.1108/) | Zhang et al. (2026) | [Science of evals](02-science-of-evaluations.md) | EMNLP 2026 (Findings) |
| [Auditing Evidence Use in LLM Judges: An Evidence-Contract Pilot](https://arxiv.org/abs/2612.15729) | Qian et al. (2026) | [Science of evals](02-science-of-evaluations.md) | DisA workshop, IEEE BigData 2026 (workshop paper) |

## Measurement validity and contamination

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Are Emergent Abilities of Large Language Models a Mirage?](https://proceedings.neurips.cc/paper_files/paper/2023/hash/adc98a266f45005c403b8311ca7e8bd7-Abstract-Conference.html) | Schaeffer, Miranda & Koyejo (2023) | [Science of evals](02-science-of-evaluations.md) | NeurIPS 2023 |
| [Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design or: How I learned to start worrying about prompt formatting](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6c0e99d736da621403018ca7b32b1a4d-Abstract-Conference.html) | Sclar et al. (2024) | [Science of evals](02-science-of-evaluations.md) | ICLR 2024 |
| [Proving Test Set Contamination in Black-Box Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/46e624c244cff669223d488defd4e835-Abstract-Conference.html) | Oren et al. (2024) | [Science of evals](02-science-of-evaluations.md) | ICLR 2024 |
| [Safetywashing: Do AI Safety Benchmarks Actually Measure Safety Progress?](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7ebcdd0de471c027e67a11959c666d74-Abstract-Datasets_and_Benchmarks_Track.html) | Ren et al. (2024) | [Science of evals](02-science-of-evaluations.md) | NeurIPS 2024 |
| [Measuring what Matters: Construct Validity in Large Language Model Benchmarks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1967e0fc3aa6cbbace562f5cb8e3954e-Abstract-Datasets_and_Benchmarks_Track.html) | Bean et al. (2025) | [Science of evals](02-science-of-evaluations.md) | NeurIPS 2025 |

## Jailbreak families and red-teaming methodology

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Strategic Dishonesty Can Undermine AI Safety Evaluations of Frontier LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/51510f7458011efb04791417c67798f1-Abstract-Conference.html) | Panfilov et al. (2026) | [Science of evals](02-science-of-evaluations.md) | ICLR 2026 |
| [Jailbroken: How Does LLM Safety Training Fail?](https://proceedings.neurips.cc/paper_files/paper/2023/hash/fd6613131889a4b656206c50a8bd7790-Abstract-Conference.html) | Wei, Haghtalab & Steinhardt (2023) | [Misuse](03-misuse-risks.md) | NeurIPS 2023 |
| [Multilingual Jailbreak Challenges in Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6b396f766a50e0853a5164e68048540c-Abstract-Conference.html) | Deng et al. (2024) | [Misuse](03-misuse-risks.md) | ICLR 2024 |
| [Code-Switching Red-Teaming: LLM Evaluation for Safety and Multilingual Understanding](https://aclanthology.org/2025.acl-long.657/) | Yoo, Yang & Lee (2025) | [Misuse](03-misuse-risks.md) | ACL 2025 |
| [How Johnny Can Persuade LLMs to Jailbreak Them: Rethinking Persuasion to Challenge AI Safety by Humanizing LLMs](https://aclanthology.org/2024.acl-long.773/) | Zeng et al. (2024) | [Misuse](03-misuse-risks.md) | ACL 2024 |
| [Many-shot Jailbreaking](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ea456e232efb72d261715e33ce25f208-Abstract-Conference.html) | Anil et al. (2024) | [Misuse](03-misuse-risks.md) | NeurIPS 2024 |
| [Red-Teaming for Generative AI: Silver Bullet or Security Theater?](https://doi.org/10.1609/aies.v7i1.31647) | Feffer et al. (2024) | [Misuse](03-misuse-risks.md) | AIES 2024 |
| [Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs](https://arxiv.org/abs/2612.11046) | Guo et al. (2026) | [Misuse](03-misuse-risks.md) | arXiv (preprint) |
| [Unguided Automatic Jailbreaking](https://arxiv.org/abs/2612.11264) | Groß et al. (2026) | [Misuse](03-misuse-risks.md) | arXiv (preprint) |

## Prompt injection and adaptive attacks

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Gandalf the Red: Adaptive Security for LLMs](https://proceedings.mlr.press/v267/pfister25a.html) | Pfister et al. (2025) | [Misuse](03-misuse-risks.md) | ICML 2025 |

## Guardrails and safety classifiers

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [GuardBench: A Large-Scale Benchmark for Guardrail Models](https://aclanthology.org/2024.emnlp-main.1022/) | Bassani & Sanchez (2024) | [Misuse](03-misuse-risks.md) | EMNLP 2024 |
| [DynaGuard: A Dynamic Guardian Model With User-Defined Policies](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8d2aad53fa148791ffd004a7c9cce5ad-Abstract-Conference.html) | Hoover et al. (2026) | [Misuse](03-misuse-risks.md) | ICLR 2026 |
| [MrGuard: A Multilingual Reasoning Guardrail for Universal LLM Safety](https://aclanthology.org/2025.emnlp-main.1392/) | Yang et al. (2025) | [Misuse](03-misuse-risks.md) | EMNLP 2025 |
| [Gandalf the Red: Adaptive Security for LLMs](https://proceedings.mlr.press/v267/pfister25a.html) | Pfister et al. (2025) | [Misuse](03-misuse-risks.md) | ICML 2025 |
| [Refusal Beyond Training Depth: Representation-Behavior Dissociation in Looped Language Models](https://arxiv.org/abs/2612.18672) | Wang et al. (2026) | [Misuse](03-misuse-risks.md) | arXiv (preprint) |

## Over-refusal

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [SORRY-Bench: Systematically Evaluating Large Language Model Safety Refusal](https://proceedings.iclr.cc/paper_files/paper/2025/hash/9622163c87b67fd5a4a0ec3247cf356e-Abstract-Conference.html) | Xie et al. (2025) | [Misuse](03-misuse-risks.md) | ICLR 2025 |
| [OR-Bench: An Over-Refusal Benchmark for Large Language Models](https://proceedings.mlr.press/v267/cui25a.html) | Cui et al. (2025) | [Misuse](03-misuse-risks.md) | ICML 2025 |

## Multilingual and code-switched safety

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Jailbroken: How Does LLM Safety Training Fail?](https://proceedings.neurips.cc/paper_files/paper/2023/hash/fd6613131889a4b656206c50a8bd7790-Abstract-Conference.html) | Wei, Haghtalab & Steinhardt (2023) | [Misuse](03-misuse-risks.md) | NeurIPS 2023 |
| [Multilingual Jailbreak Challenges in Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6b396f766a50e0853a5164e68048540c-Abstract-Conference.html) | Deng et al. (2024) | [Misuse](03-misuse-risks.md) | ICLR 2024 |
| [All Languages Matter: On the Multilingual Safety of LLMs](https://aclanthology.org/2024.findings-acl.349/) | Wang et al. (2024) | [Misuse](03-misuse-risks.md) | ACL 2024 (Findings) |
| [The Multilingual Alignment Prism: Aligning Global and Local Preferences to Reduce Harm](https://aclanthology.org/2024.emnlp-main.671/) | Aakanksha et al. (2024) | [Misuse](03-misuse-risks.md) | EMNLP 2024 |
| [Code-Switching Red-Teaming: LLM Evaluation for Safety and Multilingual Understanding](https://aclanthology.org/2025.acl-long.657/) | Yoo, Yang & Lee (2025) | [Misuse](03-misuse-risks.md) | ACL 2025 |
| [The State of Multilingual LLM Safety Research: From Measuring The Language Gap To Mitigating It](https://aclanthology.org/2025.emnlp-main.800/) | Yong et al. (2025) | [Misuse](03-misuse-risks.md) | EMNLP 2025 |
| [SORRY-Bench: Systematically Evaluating Large Language Model Safety Refusal](https://proceedings.iclr.cc/paper_files/paper/2025/hash/9622163c87b67fd5a4a0ec3247cf356e-Abstract-Conference.html) | Xie et al. (2025) | [Misuse](03-misuse-risks.md) | ICLR 2025 |
| [How Reliable is Multilingual LLM-as-a-Judge?](https://aclanthology.org/2025.findings-emnlp.587/) | Fu & Liu (2025) | [Science of evals](02-science-of-evaluations.md) | EMNLP 2025 (Findings) |
| [GuardBench: A Large-Scale Benchmark for Guardrail Models](https://aclanthology.org/2024.emnlp-main.1022/) | Bassani & Sanchez (2024) | [Misuse](03-misuse-risks.md) | EMNLP 2024 |
| [MrGuard: A Multilingual Reasoning Guardrail for Universal LLM Safety](https://aclanthology.org/2025.emnlp-main.1392/) | Yang et al. (2025) | [Misuse](03-misuse-risks.md) | EMNLP 2025 |

## Fine-tuning attacks and fine-tuning-induced misalignment

| Paper | Authors | Area page | Venue |
|---|---|---|---|
| [Stress-Testing Capability Elicitation With Password-Locked Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7ff97417474268e6b5a38bcbfae04944-Abstract-Conference.html) | Greenblatt et al. (2024) | [Red-teaming](01-alignment-red-teaming.md) | NeurIPS 2024 |
| [Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs](https://proceedings.mlr.press/v267/betley25a.html) | Betley et al. (2025) | [Red-teaming](01-alignment-red-teaming.md) | ICML 2025 |
| [Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!](https://proceedings.iclr.cc/paper_files/paper/2024/hash/83b7da3ed13f06c13ce82235c8eedf35-Abstract-Conference.html) | Qi et al. (2024) | [Misuse](03-misuse-risks.md) | ICLR 2024 |
