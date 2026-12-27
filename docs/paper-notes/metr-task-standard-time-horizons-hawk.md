# METR Task Standard, time horizons, and Hawk

[Methods map README](../../README.md) · [Science of evaluations](../02-science-of-evaluations.md) · [Methods index](../04-methods-index.md)

Topic note on agent-evaluation formats, a capability metric, and evaluation infrastructure. It is not a map entry, and it does not change the map's paper counts.

## Sources and publication status

- METR. *METR Task Standard*, version 0.5.0. **Software** (specification). https://github.com/METR/task-standard. The README currently states: "METR is no longer maintaining the Task Standard. Instead, we use Inspect to define tasks."
- Kwa, T., West, B., Becker, J., et al. (March 19, 2025). "Measuring AI Ability to Complete Long Software Tasks." METR blog, with an accompanying paper linked from METR's pages. **Lab report** (not peer reviewed). https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/
- METR. "Task-Completion Time Horizons of Frontier AI Models." Page last updated September 8, 2026; the page says it is no longer actively updated. **Lab report** (results page). https://metr.org/time-horizons
- Spiegelmock, M. (December 17, 2026). "Open-Source Agent Evaluation Platform" (Hawk). METR blog. **Lab report** (not peer reviewed). https://metr.org/blog/2026-12-17-hawk/ · Code: https://github.com/METR/hawk

Sources consulted: the Task Standard README and STANDARD.md v0.5.0, the Hawk blog post and README, the March 2025 time-horizon blog, and the time-horizons page. The Task Standard README notice was read on December 24, 2026.

## Summary

Three different things are easy to conflate. The **Task Standard** was a containerized task format, and METR now says it is unmaintained in favor of Inspect. **Time horizon** is a capability metric: the human-expert task duration at which an agent is predicted to succeed with a chosen probability. **Hawk** is cloud infrastructure that runs Inspect tasks and agent evaluations at scale, with a gateway meant to keep evaluation records trustworthy when agents can interfere with their harness.

## Task Standard: what it specified

- A task family is a directory with `$TASK_FAMILY_NAME.py` defining a `TaskFamily` class, an optional `manifest.yaml` for resources, and assets.
- A **driver** turns a task family into a task environment. The reference driver is a specification; other drivers are allowed if the environment is "~indistinguishable" to the agent.
- Build order: primary machine → task information → optional auxiliary VM → network restriction → start → run agent → score.
- Network: unless permissions include `"full_internet"`, internet access is blocked except for limited destinations such as an LLM API or proxy.
- The agent must not run as root on the primary machine, and must not see the data returned by `get_tasks`.
- Scoring: **end scoring** (`score` on a submitted string) or **intermediate scoring** (`intermediate_score` + `aggregate_scores`). A family must not implement both.
- README figures (as of January 2024, historical): about 200 task families and about 2,000 tasks, including AI R&D, cybersecurity, and general autonomy. Adaptors existed for GAIA, AgentBench, SWE-bench, picoCTF, HumanEval, and GPQA-Diamond.

## Time horizon: method

- For each task, estimate the human-expert completion time, usually the geometric mean of successful completion times by contracted professionals given the same instructions and affordances.
- For each agent, fit a logistic curve of success probability as a function of human task duration.
- The **50%-time horizon** is the duration where that curve crosses 50% success (similarly for 80%).
- METR states that the time horizon is **not** how long an AI can act autonomously, and not how long the AI itself spends. It is a difficulty measure in human-expert time.
- Original blog (March 2025): the 50% time horizon doubled about every 7 months over the prior 6 years. The same page now says some text and figures, including the doubling time, are out of date, and points to TH1.1.
- Time-horizons page: measurements above 16 hours are unreliable with the current task suite. Tasks come from RE-Bench, HCAST, and shorter novel software tasks, mostly software engineering, machine learning, and cybersecurity.
- Author-stated caveat: human duration estimates likely overestimate how long an expert takes, because contracted humans have less task context than professionals doing equivalent work.

## Hawk (December 17, 2026)

- Open-source platform for large-scale, long-duration agentic evaluations. METR says it is used by the EU AI Office, Trajectory Labs, SaferAI, and SecureBio.
- Successor in role to **Vivaria**, which METR describes as experimental and not well suited to growing agentic-evaluation needs. Hawk is designed on UK AISI's Inspect.
- Runs Inspect tasks and eval sets natively, and supports a generic task specification.
- **Gateway.** Tasks make LLM calls through a gateway and report telemetry through it. First purpose, trust: agents can cheat, "up to and including compromising their own harness," so calls recorded by the platform are more trusted than telemetry the task reports about itself. Second purpose, flexibility: tasks, "now mostly" written by AI agents, need not fit the Inspect task structure.
- AWS-native: eval sets launched on EKS; sandboxes; an LLM proxy (Middleman) holding credentials; results in PostgreSQL (Aurora); logs; a web viewer; access controls.
- Scale described: for METR's Frontier Risk Report, tens of thousands of simultaneous agent sandboxes, and individual evaluations running many days, sometimes hundreds of millions of tokens per run.
- Sandbox hardening named: gVisor, Kata, and Nitro on EKS, plus network proxies.
- Roadmap includes stronger sandbox hardening, task CI, project-based access controls, and integration with external agent monitoring.

## Claims and evidence

| Claim | Evidence | Assessment |
|---|---|---|
| Human task length predicts agent success | METR reports near-100% success under about 4 minutes of human time and under 10% above about 4 hours, at publication | Supported for their software and reasoning suite at that time |
| Time horizon doubled about every 7 months | Trend fit on historical models, with hierarchical bootstrap confidence interval | Supported as of the March 2025 publication; METR marks the figure as out of date |
| Hawk improves trustworthy, scalable agent evaluation | Architecture description and usage claims | Design rationale, not a measured evaluation of Hawk itself |
| Task Standard is the current METR format | README says it is no longer maintained; Inspect is used instead | Outdated if presented as current |

## Distinctions

| Term | What it is | What it is not |
|---|---|---|
| Task Standard | Containerized task-format specification, v0.5.0; README says unmaintained | METR's current task format |
| Vivaria | Earlier experimental METR platform | The December 2026 platform |
| Hawk | Cloud platform for Inspect and agent evaluations, blog dated December 17, 2026 | A benchmark or a capability score |
| Time horizon | Human-expert task duration at a chosen predicted success probability | How long the AI acts on its own |
| Inspect | Task framework: dataset, solver, scorer | A hosted multi-tenant platform by itself |

## Limitations and open questions

- **Metric interpretation.** A time horizon is not "hours of autonomous work," a misreading METR's FAQ warns against.
- **Suite dependence.** Horizons depend on the task mix and human baselines; extrapolation is a forecast, not a measurement.
- **Shortcut and harness risk.** Agent tasks can be solved by exploiting the environment. Hawk's gateway responds to agents compromising the harness, which is both a validity and a security issue.
- **Grading.** Deterministic scoring is easier to trust than rubric or LLM grading, but many agent tasks cannot be scored deterministically. Which was used needs to be recorded.
- **Infrastructure is not measurement validity.** Running an evaluation reliably does not make the task a valid measure of the capability.
