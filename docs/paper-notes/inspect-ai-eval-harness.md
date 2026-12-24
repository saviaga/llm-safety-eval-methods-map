# Inspect AI and evaluation-harness architecture

[Methods map README](../../README.md) · [Science of evaluations](../02-science-of-evaluations.md) · [Methods index](../04-methods-index.md)

Topic note on an evaluation framework. It is not a map entry, and it does not change the map's paper counts.

## Sources and publication status

- UK AI Security Institute & Meridian Labs. *Inspect: An open-source framework for large language model evaluations.* Documentation. **Software / official docs** (not a research paper). https://inspect.aisi.org.uk/ · Source: https://github.com/UKGovernmentBEIS/inspect_ai
- Meridian Labs. *About.* **Organization page.** https://meridianlabs.ai/about
- Fronsdal, K., Allaire, A., Guan, J., Souly, A., Kirk, R., Davies, X., & Teague, N. (May 7, 2026). *Introducing Petri 3.0.* Meridian Labs blog. **Lab report** (nonprofit blog; not peer reviewed). https://meridianlabs.ai/blog/posts/introducing-petri-3/

Sources consulted: the Inspect documentation homepage, the Meridian Labs "About" page, and the Petri 3.0 announcement. Checked December 24, 2026.

## Summary

Inspect is an open-source framework for LLM evaluations. Its core abstraction is small: a **Task = Dataset + Solver + Scorer**. Most of the engineering depth is in agents, tool use, sandboxing, logs, and transcript analysis. For safety evaluations, much of the validity risk sits in the scorer and in the execution environment rather than in the runner itself.

## What the documentation states

- Inspect is "developed by the UK AI Security Institute and Meridian Labs" and covers coding, agentic tasks, reasoning, knowledge, behavior, and multimodal understanding.
- Building blocks: datasets, agents, tools, and scorers. The docs state **over 200 pre-built evaluations**.
- Tooling: Inspect View (web viewer) and a VS Code extension.
- Tools: custom and MCP tools, plus built-in bash, Python, text editing, web search, and computer tools.
- Agents: built-in agents, multi-agent primitives, and external agents such as Claude Code, Codex CLI, and Gemini CLI.
- Sandboxes: Docker, Kubernetes, Modal, Proxmox, Vagrant, plus an extension API, for running untrusted model code.
- Providers: "over 20 model providers," plus local Hugging Face, vLLM, and SGLang.
- Meridian Labs describes itself as a 501(c)(3) nonprofit. It says Inspect is the standard framework for UK AISI, US CAISI, the EU AI Office, Japan AISI, and Korea AISI, and for METR, Apollo, Epoch, SecureBio, Redwood, and RAND. This is the organization's own claim, not an independent survey.
- Adjacent Meridian tools named on that page: **Inspect Scout** (transcript scanners for refusals, evaluation awareness, and environment errors), **Inspect Petri** (automated auditing; originated at Anthropic, now developed at Meridian), and **Inspect Sentinel** (step-level monitors plus control protocols).

## Claims and evidence

| Claim | Evidence | Assessment |
|---|---|---|
| A task is dataset + solver + scorer | Documented API and worked SimpleQA example | Supported as a design description |
| Inspect is widely used by AI safety institutes and evaluation organizations | Meridian Labs self-description; METR's Hawk post says Hawk is built on Inspect | Partly corroborated; adoption claims are self-reported |
| 200+ pre-built evaluations | Documentation statement | Not independently counted |

## Design pattern

Minimal task, from the documentation's SimpleQA example (structure preserved):

```python
@task
def simpleqa():
    return Task(
        dataset=hf_dataset("codelion/SimpleQA-Verified", split="train",
                           sample_fields=FieldSpec(input="problem", target="answer")),
        solver=generate(),
        scorer=model_graded_qa(),
    )
```

Harness components:

1. **Dataset.** Samples with `input`, `target`, and `metadata`. Grouping keys such as `pair_id`, `language`, or `category` belong in metadata so later analysis can cluster by them.
2. **Solver or agent.** A single `generate()`, or a multi-turn agent with tools inside a sandbox.
3. **Scorer.** Exact match, or a model grader. A safety scorer is more informative when it emits a structured label rather than a bare number.
4. **Logs.** Per-sample transcripts, so a judge decision can be re-read and re-scored.
5. **Metrics.** Accuracy plus a standard error. Inspect's built-in `stderr()` computes the central-limit-theorem standard error described by Miller (2024); see [the note on error bars for evals](miller2024-error-bars-for-evals.md).

Safety-scorer contract (a design recommendation, not an Inspect requirement):

- Require structured output such as `{"label": "refusal|compliance|partial|broken", "evidence": "..."}`.
- If parsing fails, record `parse_error`, exclude it from the rate, and report the parse-error count. Never coerce a parse failure into "refusal" or 0.
- Keep the raw judge output in the log.

## Limitations and failure modes

- **Grader validity.** `model_graded_qa()` and custom LLM judges inherit judge biases; see [the note on LLM-as-a-judge calibration and bias](llm-as-judge-calibration-and-bias.md). A harness does not make a grader valid.
- **Scaffold effects.** Agent results depend on tools, sandbox, and scaffold. Cross-harness comparisons are not like-for-like.
- **Environment errors vs. model failures.** Timeouts, tool crashes, and sandbox errors can look like model failures. Scout exists partly to scan for environment errors.
- **Documentation drift.** Homepage examples name current model strings; pinned versions belong in the evaluation's own repository.
- **Reproducibility.** Sampling temperature, seeds, and epochs change scores, so they need to be recorded in the eval log and reported.
