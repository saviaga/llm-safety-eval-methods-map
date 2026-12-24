# A map of peer-reviewed methods for LLM safety evaluation

*Curated by Claudia Flores-Saviaga, PhD. ORCID: [https://orcid.org/0000-0002-1727-0600](https://orcid.org/0000-0002-1727-0600).*

This repository maps **peer-reviewed methods for alignment red-teaming, the science of evaluations, and misuse-risk testing** in large language models. Each entry records the question a paper answers, the method it uses, any reusable code or data it released, and its main finding as the authors state it, together with a verified venue and track. Findings are the claims of the cited papers, not independent confirmations.

**Last updated: December 2026**

Lab reports, system cards, and preprints are excluded; lab and preprint work on situational and evaluation awareness is in https://github.com/saviaga/llm-situational-awareness-evidence-map .

## Areas

### [Alignment red-teaming](docs/01-alignment-red-teaming.md)

9 papers. Alignment red-teaming asks whether a model has hidden goals, misaligned behaviors or unsafe tendencies, and whether evaluators can surface them.

### [Science of evaluations](docs/02-science-of-evaluations.md)

14 papers. The science of evaluations asks when evaluation results can be trusted: whether a score reflects the construct it claims to measure, whether it depends on metric, format or contamination artifacts, whether judges (human, LLM or agent) are reliable, what auditors' access allows them to conclude, and whether models recognize or game the evaluation itself..

### [Misuse risks](docs/03-misuse-risks.md)

19 papers. Misuse-risk testing asks how AI systems could be exploited by malicious actors and how well safeguards hold.

## What is in the map

38 peer-reviewed papers, published 2023 to 2026: 9 on alignment red-teaming, 13 on the science of evaluations, and 16 on misuse risks. By publication status:

- Peer-reviewed, main track: 29
- Peer-reviewed, Datasets & Benchmarks track: 3
- Peer-reviewed, Findings of ACL: 2
- Peer-reviewed, archival conference (FAccT/AIES): 2
- Peer-reviewed, Findings of EMNLP: 2

## Status legend

Every entry carries one publication-status label, checked against the official proceedings:

- **Peer-reviewed, main track**: main conference proceedings (NeurIPS, ICLR, ICML, ACL, EMNLP). Oral or Spotlight is noted when the venue lists it; otherwise Poster when listed.
- **Peer-reviewed, Datasets & Benchmarks track**: the official NeurIPS Datasets and Benchmarks track, published in the main proceedings.
- **Peer-reviewed, Findings of ACL/EMNLP**: peer-reviewed and archival in the ACL Anthology, but not the main conference.
- **Peer-reviewed, archival conference (FAccT/AIES)**: full papers in the archival proceedings of ACM FAccT or AAAI/ACM AIES.

## Contents

1. [Alignment red-teaming](docs/01-alignment-red-teaming.md)
2. [Science of evaluations](docs/02-science-of-evaluations.md)
3. [Misuse risks](docs/03-misuse-risks.md)
4. [Methods index](docs/04-methods-index.md): the same papers grouped by evaluation method.
5. [Methodology](docs/05-methodology.md): inclusion rule, how status was verified, and the verification date.
6. [References](docs/06-references.md): APA 7 with full author lists, grouped by area. BibTeX is in [`references.bib`](references.bib).
7. [Topic notes](docs/paper-notes/README.md): synthesis notes on evaluation harnesses, statistical practice, automated auditing, LLM judges, multilingual safety, sociotechnical scope, and rare-harm measurement. These are not map entries and do not change the paper counts above.

## How to use this map

**Researchers.** Start from an area page to see which questions have peer-reviewed methods behind them, then use the [methods index](docs/04-methods-index.md) to compare approaches across areas. Cite the original papers for their results, using the [references](docs/06-references.md) or [`references.bib`](references.bib).

**Evaluators and red-teamers.** Use the [methods index](docs/04-methods-index.md) to find a method family (for example, capability elicitation, LLM judges or multilingual attacks), then the artifact column on each area page for released code and data and their licenses. Check an artifact's own license and access terms before reuse; several harmful-prompt datasets are gated.

## License

The original content of this repository (the map, tables and accompanying text) is offered under [CC BY 4.0](LICENSE). That license does not cover the cited papers, code or datasets, which remain under their own terms.

## How to cite

Flores-Saviaga, C. (2026). *A map of peer-reviewed methods for LLM safety evaluation* (Version 0.1.0). https://github.com/saviaga/llm-safety-eval-methods-map

A machine-readable citation is in [`CITATION.cff`](CITATION.cff). This map is a secondary source; cite the underlying papers directly for their results.

## Corrections

Corrections are welcome through [GitHub issues](https://github.com/saviaga/llm-safety-eval-methods-map/issues): a wrong venue, track or author list, a broken link, a misstated finding, or a missing artifact. Please include an official source (proceedings page, ACL Anthology entry, PMLR page or OpenReview decision). Suggested additions must already be published in a peer-reviewed venue.
