# Biomedical Journals Citation Record (CC0)

One CSV with citation figures for 7,930 biomedical journals: 26,173,500 items and 894,919,349 citations counted. It was computed on 8 December 2026 from the OpenCitations Meta release of June 2026 and the OpenCitations Index release of September 2026.

**Licence:** CC0 1.0. The file is built only from OpenCitations data, which is CC0.

**File:** [`journal-citation-record.csv`](journal-citation-record.csv)

## Columns

`journal`, `profile_url`, `items`, `citations`, `h_index`, `i10_index`, `two_year_score` (with its numerator and denominator), `journal_self_citation_share_percent`, and `citations_received_2010` to `citations_received_2025`.

## Limits you should know

- The counts are lower bounds, because OpenCitations covers works with a DOI or PubMed ID whose reference lists are open. Figures therefore differ from Scopus, Web of Science and OpenAlex.
- The two-year score is our own measure and is not the Journal Impact Factor.
- 3,516 journals in our directory have no row.

## Method, sources and other copies

- Method, sources and limits: https://biomedicalpublications.com/datasets/
- Archived copy with a DOI: https://doi.org/10.5281/zenodo.25008402
- Also on [Kaggle](https://www.kaggle.com/datasets/biomedicalpub/biomedical-journals-citation-record-cc0) and [Hugging Face](https://huggingface.co/datasets/BiomedicalPub/biomedical-journals-citation-record)

Published by [Biomedical Publications](https://biomedicalpublications.com/), an independent directory of biomedical journals. We are not a publisher and we do not rate journals.
