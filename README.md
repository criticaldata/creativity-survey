<p align="center">
  <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7022759"><img src="https://img.shields.io/badge/SSRN-7022759-b31b1b.svg" alt="Paper on SSRN"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT licensed"></a>
</p>

# Loosening and tightening: a scoping review of constraint in human-AI creativity

Literature search code, per-stage screening outputs, screening logs, and full 72-reference traceability tables underpinning the paper **"Loosening and tightening: a scoping review of constraint in human-AI creativity"**.

The paper synthesizes literature across neurosymbolic AI, cognitive architecture, psychedelic neuroscience, uncertainty quantification, and ensemble methods to argue that creative capacity in human-AI systems depends on explicit architectural separation and dynamic oscillation between a divergent generation engine and a symbolically constrained convergent layer, with human collaborators integrated throughout.

## PRISMA-ScR Pipeline Summary

| Stage | Google Scholar | PubMed Central (BigQuery) | Combined |
|---|---:|---:|---:|
| Raw query hits | 870 (18 queries) | 250 (5 clusters x 50) | 1,120 |
| After within-PubMed cross-cluster deduplication | 870 | 232 (-18 cross-cluster duplicates) | 1,102 (Figure 1 identified) |
| After within-Google Scholar deduplication | 781 (-89 duplicates) | 232 | 1,013 |
| Automated pre-screening (`needs_review` pool) | 33 | 46 | 79 |
| Excluded after screening | 9 | 27 | 36 (`results/exclusion-log.csv`) |
| Included in scoping review | 24 | 19 | 43 (`results/screening-log.csv`) |
| Cited from scoping review | 23 | 19 | 42 (1 preprint excluded at verification) |
| Additional sources (13 Foundation + 17 Snowball) | - | - | 30 |
| **Total cited references** | - | - | **72 (`results/reference-traceability.csv`)** |

### Screening Protocol Notes

- **Three-rater screening protocol:** The 79 candidates retained for manual screening (33 Google Scholar, 46 PubMed Central) were evaluated under a three-rater majority-vote protocol combining two human reviewers (Google Scholar: Kacper Dobek and Torleif Markussen Lunde; PubMed Central: Torleif Markussen Lunde and Sebastian Cajas) with one LLM-assisted rater (ChatGPT `gpt-5.2`, OpenAI API, executed in December 2025). Ties and `Majority Maybe (2/3)` outcomes were resolved by human tiebreaker adjudication, and human reviewers verified all 43 included studies.
- **Post-screening verification:** Row 43 of `results/screening-log.csv` (Xiong & Zheng, Research Square preprint `rs-3883562`) bypassed the automated preprint blocklist (`researchsquare.com` was absent from the initial domain list) and passed initial screening; it was excluded during post-screening peer-review verification and omitted from the manuscript bibliography, with its neurosymbolic data-efficiency point covered by the already-included peer-reviewed study Velasquez et al. (2025, row 5). Row 33 (Runco & Pritzker, 2020, *Encyclopedia of Creativity*) was retained via tiebreaker as a foundational edited reference work, and row 18 (Tang, 2019, *Frontiers in Psychology*) was retained during screening as a peer-reviewed 2019 foundational team-creativity framework.
- **Role of `pubmed/5-gemini-crossvalidation/`:** `part5-gemini-review.py` (`models/gemini-2.0-flash`) was drafted as an exploratory cross-validation prototype and was never executed. No Gemini output files were generated, and Gemini played no role in any screening decision. The script is kept in the repository for archival transparency.
- **Copyright hygiene:** Published per-stage CSVs and results spreadsheets omit the `abstract` column to avoid redistributing publisher-copyrighted full abstracts, while preserving complete bibliographic metadata, filter flags, keyword counts, semantic distances, rater votes, and decision rationales.

## Repository Structure

```text
.
├── LICENSE                                         # MIT License
├── README.md                                       # Project documentation and inventory
├── google-scholar/
│   ├── 1-keyword-search/
│   │   ├── part-1-get-titles-links-google-scholar.py
│   │   ├── queries.txt                             # 18 structured query strings (year >= 2020)
│   │   └── queries/                                # 18 raw per-query CSVs (870 total records)
│   ├── 2-merge-deduplicate/
│   │   ├── part-2-concatenate-queries.py
│   │   ├── search_statistics.csv                   # Per-query counts (17 x 50 + 1 x 20 = 870)
│   │   ├── summary_all_queries.csv                 # Merged records (870 rows, abstracts omitted)
│   │   └── summary_all_queries_deduplicated.csv    # Deduplicated records (781 rows, abstracts omitted)
│   ├── 3-automated-prescreening/
│   │   ├── part-3-apply-criteria.py
│   │   ├── summary-filtered.csv                    # Post-grey/preprint filter (683 rows)
│   │   ├── summary-included.csv                    # Auto-include tier (9 rows)
│   │   ├── summary-needs-review.csv                # Manual-screening pool (33 rows)
│   │   └── summary-excluded.csv                    # Auto-excluded pool (641 rows)
│   └── 4-chatgpt-screening/
│       ├── part4-chatgpt-review.py                 # OpenAI gpt-5.2 abstract screening script
│       └── summary-reviewed-chatgpt.csv            # Logged rater votes & gpt-5.2 output (33 rows)
├── pubmed/
│   ├── 1-semantic-search/
│   │   ├── part-1-get-clusters.sql                 # BigQuery VECTOR_SEARCH query (5 clusters x 50)
│   │   └── data.csv                                # Raw semantic hits (250 rows, abstracts omitted)
│   ├── 2-deduplicate/
│   │   ├── part-2-clean-csv.py
│   │   ├── papers_for_review.csv                   # Deduplicated PMC records (232 rows)
│   │   └── processing_stats.txt                    # Per-cluster deduplicated counts
│   ├── 3-automated-prescreening/
│   │   ├── part-3.py
│   │   ├── papers-included.csv                     # Auto-include tier (13 rows)
│   │   ├── papers-needs-review.csv                 # Manual-screening pool (46 rows)
│   │   └── papers-excluded.csv                     # Auto-excluded pool (173 rows)
│   ├── 4-chatgpt-screening/
│   │   ├── part4-chatgpt-review.py                 # OpenAI gpt-5.2 PDF screening script
│   │   └── papers-reviewed-chatgpt.csv             # Logged gpt-5.2 output (46 rows)
│   └── 5-gemini-crossvalidation/
│       └── part5-gemini-review.py                  # Exploratory prototype (never executed)
└── results/
    ├── screening-log.csv                           # 43 PRISMA-ScR included studies & decisions
    ├── exclusion-log.csv                           # 36 manually excluded records & rationales
    ├── reference-traceability.csv                  # Complete 72-reference traceability table (CSV)
    ├── reference-traceability.md                   # Complete 72-reference traceability table (Markdown)
    └── final-papers-prisma.xlsx                    # Multi-sheet workbook (43 included, 36 excluded, 72 cited)
```

## Configuration and Reproducibility

All pipeline scripts resolve paths relative to their own directory by default and accept environment variable overrides (`OPENAI_API_KEY`, `OPENAI_MODEL`, `GEMINI_API_KEY`, `GS_QUERIES_DIR`, `GS_QUERIES_FILE`, `GS_ALL_QUERIES_CSV`, `GS_INPUT_CSV`, `GS_OUTPUT_CSV`, `PUBMED_RAW_CSV`, `PUBMED_DEDUP_DIR`, `PUBMED_DEDUP_CSV`, `PUBMED_PRESCREEN_DIR`, `PUBMED_INPUT_CSV`, `PUBMED_OUTPUT_CSV`, `PUBMED_PDF_DIR`). No API keys or local filesystem paths are hardcoded.

## License

MIT License. See [LICENSE](LICENSE) for details.

## Citation

To cite this work, cite the preprint:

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
