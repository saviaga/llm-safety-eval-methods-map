# Methodology

## Inclusion rule

Only peer-reviewed papers are included: main-conference proceedings, the NeurIPS Datasets and Benchmarks track, Findings of ACL or EMNLP, and the archival proceedings of FAccT and AIES. Preprints, workshop papers, technical reports, lab reports and system cards are excluded, even when influential. A paper whose peer-reviewed version could not be verified is dropped rather than listed with a weaker label. Where a paper also circulated as a preprint, the peer-reviewed venue is cited and the year follows that version.

The set is a curated selection organized around three areas of safety evaluation, not a systematic review of the literature.

## How status was verified

Each paper's venue, track, title and author list were checked against an official source:

- NeurIPS: the proceedings site (proceedings.neurips.cc); the URL path and page header distinguish the main track from the Datasets and Benchmarks track.
- ICLR: the ICLR proceedings site (proceedings.iclr.cc) and the accepted OpenReview record, which also gives the presentation format (Oral, Spotlight or Poster).
- ICML: Proceedings of Machine Learning Research (proceedings.mlr.press, Vol. 267), with the OpenReview record for presentation format.
- ACL and EMNLP: the ACL Anthology. Main-conference volumes (`acl-long`, `emnlp-main`) and Findings volumes (`findings-acl`, `findings-emnlp`) are labeled separately.
- FAccT and AIES: DOI metadata from Crossref (ACM for FAccT; AAAI Press for AIES).

Author lists are given in full, as listed by the official source. DOIs were taken from Crossref where they exist; NeurIPS, ICLR and PMLR papers have no DOIs and are cited by their proceedings URL. Every link was checked for an HTTP 200 response and a title match; two publisher landing pages (ACM Digital Library and AAAI's journal site) block automated requests, so their DOIs were confirmed through Crossref metadata instead.

Reusable artifacts are those the paper itself links. Licenses come from the linked repository's license file or dataset card; "license not stated" means none was found there.

## Notes on specific entries

- Zhang et al. (2026), CompassJudger-2: the ACL Anthology lists the DOI as `10.18653/2026.findings-emnlp.1108`, without the usual `v1` segment. It resolves to the Anthology page, but the Anthology URL is used as the citation link.
- Zhang et al. (2026): one author appears in the Anthology record as the single name "Maosongcao"; it is reproduced as listed.
- Yang et al. (2025), MrGuard: page ranges differ between PDF versions, so the reference cites the ACL Anthology ID (2025.emnlp-main.1392) instead of pages.
- Anil et al. (2024): two author names misspelled in the NeurIPS metadata (Mosconi, Lanham) are given in their correct form.

## Verification date

All statuses, links and licenses were checked on December 6, 2026. Status and artifacts can change; please report changes through issues.
