# Systematic review data: real-time edge-embedded multiphysics digital twins for PMSM drives

Data of the systematic review

> K. Kostopoulos, O. Subirats-Rillo, D. Montesinos-Miracle, *Real-Time Edge-Embedded Multiphysics Digital Twins
> for Permanent Magnet Synchronous Motor Drives: A Systematic Review*, submitted to eTransportation, 2026.

The review follows the PRISMA 2020 guideline. The folders follow the steps of the review. Every record has an
identifier `rec_id` (R0001, R0002, ...), which is the same in all files.

| Folder | What it contains |
|---|---|
| `1_search/` | `prisma_counts.csv`: the numbers of the PRISMA flow diagram. `records_screened_513.csv`: the 513 records from IEEE Xplore and Scopus after removing duplicates, with the screening decisions. `duplicates_removed.csv`, `outside_year_range.csv`: the records removed before screening. |
| `2_screening/` | `title_abstract_screening.csv`: decision and exclusion code for each record. `full_text_assessment.csv`: the 155 full texts assessed (143 from the databases, 12 from citation searching), with the reason for exclusion. `citation_search_backward.csv`, `citation_search_forward.csv`: citation searching of the related reviews. |
| `3_extraction/` | `coding_87_studies.csv`: physical domains, coupling, DT function, execution locus, platform and validation of each included study, with the page and sentence of the full text where each value is found. `included_reports_88.csv`: bibliographic data of the 88 included reports (87 studies). `quantitative_extraction.csv`: accuracy, execution time, drive cycles, transport application and data/code availability. `safety_security_mentions.csv`: safety and security mentions. |
| `4_second_reviewer/` | Independent screening of a random sample by the second reviewer (`sample_title_abstract.csv`, `sample_full_text.csv`), the agreement (`agreement_kappa.csv`, Cohen's kappa) and the list of disagreements (`disagreements.xlsx`). |
| `5_supplementary_tables/` | Supplementary Table S1 (the 87 studies) and S2 (PRISMA 2020 checklist), as PDF and CSV. |

Eligibility codes: I1–I4 inclusion criteria, E1–E4 exclusion criteria, as defined in Section 2.2 of the paper.

Not included: the abstracts and the raw database exports (database terms of use), and the full texts of the
studies (copyright). The search strings are given in Appendix A of the paper.

License: CC BY 4.0. If you use these data, please cite the paper.
