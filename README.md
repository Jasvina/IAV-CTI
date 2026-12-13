# IAV-CTI

A dataset for **intra-report attribution verification**. Given an attribution claim, can a reader locate passages in the same cyber threat intelligence report that jointly justify the relation, the author's endorsement, and the stated strength and scope?

**IAV-CTI covers 250 public CTI reports and contains 796 human-reviewed attribution claims.** The source manifest includes all catalogued reports, including any with no eligible claim.

## Reading the data

1. Start with [CLAIMS.jsonl](release/CLAIMS.jsonl). Each line is a JSON object. The proposition comprises `subject_activity`, `predicate`, `actor_or_cluster`, and any `confidence_language`. Use `claim_id` as the key.
2. Match `report_id` to the reports array in [SOURCE_MANIFEST.json](release/SOURCE_MANIFEST.json). Obtain the document from `source_url` and compare its SHA-256 with `pdf_sha256`. The field `pdf_file` is a reference name. Page numbers refer to the recorded edition. A newly printed web page may have different pagination and bytes.
3. Join [GOLD.jsonl](release/GOLD.jsonl) by `claim_id` **for evaluation only**. Its verdicts, votes, evidence locations and annotation fields are targets. Exclude the attribution sentence and near repetitions from evidence. SUPPORTED means that the report establishes the claim. NOT_ESTABLISHED indicates insufficient disclosed support and leaves the external truth of the claim open.

For example, `PRO-FULL-R001-C02` has evidence on pages 2, 3 and 5. The role tags distinguish activity, actor, link, author adoption and modality/scope. A span can have multiple roles. For page counts, deduplicate by claim and page. Hashes identify normalized text spans and do not encode recoverable quotations.

Each record retains its annotation provenance. The `annotation` field documents consensus review. Where reviewers voted independently, `vote_counts` records the votes and `verdict` gives the majority decision. Evidence spans identify selected passages and may include role labels.

## Evaluation

- [PAPER_SPLIT.json](PAPER_SPLIT.json) reproduces the paper protocol. Look up each report in `report_assignment`. For each fold in `outer_evaluation_folds`, use the next fold cyclically for development and the remaining folds for training. Fold 0 informed method design and is excluded from pooled outer predictions. Reserve `transfer_report_ids` for evaluation after freezing the model and thresholds.
- [FOLDS.json](release/FOLDS.json) provides a separate grouped cross-validation protocol over the full dataset. Keep all claims from a report together.

Use report IDs to join the evaluation files. The dataset records contain no split labels. [DATASET_SUMMARY.json](release/DATASET_SUMMARY.json) gives the dataset totals. [RELEASE_MANIFEST.json](release/RELEASE_MANIFEST.json) records byte counts and SHA-256 hashes for the core files.

## Source material

This distribution provides structured annotations and source metadata. Obtain the original documents from their publishers under the applicable terms. Publisher rights remain with the respective owners. The release excludes source PDFs, full report text, raw reviewer submissions, and reviewer identities.
