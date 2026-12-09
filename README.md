# Loosening and tightening: a scoping review of constraint in human-AI creativity

[![SSRN](https://img.shields.io/badge/SSRN-7022759-b31b1b.svg)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7022759)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Reproducible search scripts, per-stage screening outputs, and reference traceability tables for our PRISMA-ScR scoping review on constraint in human-AI creativity.

## Summary

| Metric | Value |
|---|---|
| Records identified | **1,102** (870 Google Scholar across 18 queries + 232 PubMed Central across 5 clusters after cross-cluster deduplication from 250 raw hits) |
| After deduplication | **1,013** (-89 within-Google Scholar duplicates) |
| Screened manually | **79** (33 Google Scholar + 46 PubMed; 3-rater majority vote: 2 human reviewers + `gpt-5.2`, plus human tiebreaker) |
| Excluded after screening | **36** ([`results/exclusion-log.csv`](results/exclusion-log.csv)) |
| Included in scoping review | **43** ([`results/screening-log.csv`](results/screening-log.csv); 42 cited after excluding 1 preprint at verification) |
| Total cited references | **72** (42 scoping review + 13 foundation + 17 snowball; [`results/reference-traceability.csv`](results/reference-traceability.csv)) |

## Quick Reproduction

Requires **Python 3.10+** and `pandas` (plus `openai` if re-running step 4 with `OPENAI_API_KEY`).

```bash
# Google Scholar deduplication & automated filtering
python google-scholar/2-merge-deduplicate/part-2-concatenate-queries.py
python google-scholar/3-automated-prescreening/part-3-apply-criteria.py

# PubMed Central deduplication & automated filtering
python pubmed/2-deduplicate/part-2-clean-csv.py
python pubmed/3-automated-prescreening/part-3.py
```

> **Note:** Published CSVs omit the `abstract` column for publisher copyright compliance. `pubmed/5-gemini-crossvalidation/part5-gemini-review.py` is an unexecuted prototype retained for transparency.

## Repository Structure

| Path | Contents |
|---|---|
| [`google-scholar/`](google-scholar/) | 18 keyword queries, deduplication, automated filtering, and `gpt-5.2` screening outputs |
| [`pubmed/`](pubmed/) | BigQuery SQL semantic search, cross-cluster deduplication, filtering, and `gpt-5.2` outputs |
| [`results/`](results/) | `screening-log.csv` (43), `exclusion-log.csv` (36), `reference-traceability.{csv,md}` (72), and `final-papers-prisma.xlsx` |

## License

MIT License. See [LICENSE](LICENSE).

## Citation

```bibtex
@misc{cajas2026loosening,
  author       = {Cajas, Sebastian and Dobek, Kacper and Krawiec, Krzysztof and
                  Lunde, Torleif Markussen and Abulibdeh, Rawan and
                  Nageswaran, Neha and Giancotti, Raffaele and Arslan, Janan
                  and Mwavu, Rogers and Patel, Milit S. and Kleinlein, Ricardo
                  and Celi, Leo Anthony},
  title        = {Loosening and tightening: a scoping review of constraint in
                  human-{AI} creativity},
  year         = {2026},
  howpublished = {SSRN},
  url          = {https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7022759},
  doi          = {10.2139/ssrn.7022759}
}
```
