# IAV-CTI

A dataset for **intra-report attribution verification**. Given an attribution claim, can a reader locate passages in the same cyber threat intelligence report that jointly justify the relation, the author's endorsement, and the stated strength and scope?

| Collection | Source reports | Reports with claims | Claims | SUPPORTED | NOT_ESTABLISHED |
|---|---:|---:|---:|---:|---:|
| retrospective_v1 | 200 | 199 | 676 | 480 | 196 |
| prospective_v1 | 50 | 50 | 120 | 94 | 26 |
| Total | 250 | 249 | 796 | 574 | 222 |

## Reading the data

1. Start with [CLAIMS.jsonl](release/CLAIMS.jsonl). Each line is a JSON object. The proposition comprises `subject_activity`, `predicate`, `actor_or_cluster`, and any `confidence_language`. Use `claim_id` as the key.
2. Match `report_id` to the reports array in [SOURCE_MANIFEST.json](release/SOURCE_MANIFEST.json). Obtain the document from `source_url` and compare its SHA-256 with `pdf_sha256`. The field `pdf_file` is a reference name. Page numbers refer to the recorded edition. A newly printed web page may have different pagination and bytes.
3. Join [GOLD.jsonl](release/GOLD.jsonl) by `claim_id` **for evaluation only**. Its verdicts, votes, evidence locations and annotation fields are targets. Exclude the attribution sentence and near repetitions from evidence. SUPPORTED means that the report establishes the claim. NOT_ESTABLISHED indicates insufficient disclosed support and leaves the external truth of the claim open.

For example, `PRO-FULL-R001-C02` has evidence on pages 2, 3 and 5. The role tags distinguish activity, actor, link, author adoption and modality/scope. A span can have multiple roles. For page counts, deduplicate by claim and page. Hashes identify normalized text spans and do not encode recoverable quotations.

The primary collection uses three-person consensus review. Supported claims have a representative evidence span. The extension uses three independent judgments and a binary majority. Its role-tagged spans can include multiple entries per claim. Treat recorded spans as selected evidence, not exhaustive retrieval targets.

## Choosing a split

- **Paper evaluation** uses [PAPER_SPLIT.json](PAPER_SPLIT.json). Map a primary report to its outer fold via `report_assignment`. For each outer fold k in 1–4, use (k+1) modulo 5 for development and the remaining three folds for training. Pool the 540 outer predictions from 159 reports for the main comparison. Fold 0 informed method development. Keep all 120 extension claims separate for transfer evaluation.
- **Unified benchmark** uses [FOLDS.json](release/FOLDS.json) for grouped cross-validation on the combined release. This is a different experiment. Keep every report in one fold.

[DATASET_SUMMARY.json](release/DATASET_SUMMARY.json) gives collection totals. [RELEASE_MANIFEST.json](release/RELEASE_MANIFEST.json) records byte counts and SHA-256 hashes for the five core files in `release/`. The paper split is a separate report-level mapping.

## Source material

This distribution provides structured annotations and source metadata. Obtain the original documents from their publishers under the applicable terms. Publisher rights remain with the respective owners. The release excludes source PDFs, full report text, raw reviewer submissions, and reviewer identities.
