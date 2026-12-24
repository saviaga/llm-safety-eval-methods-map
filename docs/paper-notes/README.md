# Topic notes on LLM safety evaluation methods

These notes synthesize methods, tools, and measurement practice relevant to LLM safety evaluation. They are **not map entries**: they do not change the paper counts on the area pages, and several of the sources they discuss are documentation, lab reports, policy reports, or preprints, which are labeled as such in each note.

| Note | Topic | Main sources |
|---|---|---|
| [Inspect AI and evaluation-harness architecture](inspect-ai-eval-harness.md) | Evaluation harness design and scoring | Inspect documentation; Meridian Labs |
| [Adding Error Bars to Evals](miller2024-error-bars-for-evals.md) | Standard errors, clustering, paired comparisons, power | Miller (2024), preprint |
| [Automated auditing tools: Petri, Bloom, and AuditBench](automated-auditing-petri-bloom-auditbench.md) | Automated behavioral auditing and auditing testbeds | Anthropic and Meridian Labs posts; AuditBench preprint |
| [METR Task Standard, time horizons, and Hawk](metr-task-standard-time-horizons-hawk.md) | Agent-evaluation formats, capability metrics, infrastructure | METR specification, results pages, and blog posts |
| [LLM-as-a-judge calibration and bias](llm-as-judge-calibration-and-bias.md) | Judge agreement, bias, and human calibration | Zheng et al.; JudgeBench; Wataoka et al.; Chae et al.; PRIMEAPE |
| [Multilingual safety and refusal asymmetry](multilingual-safety-and-refusal-asymmetry.md) | Cross-lingual safety measurement | Deng et al.; XSTest; multilingual safety preprints |
| [Sociotechnical and human–AI safety evaluation](sociotechnical-safety-evaluation.md) | Scope of capability-level safety claims | Weidinger et al. (preprint); NIST AI RMF documents |
| [Prevalence measurement and rare harms](prevalence-measurement-and-rare-harms.md) | Rare-event prevalence, label error, small-count intervals | Dobi et al. (preprint); Wei et al.; Wilson; Clopper–Pearson |
