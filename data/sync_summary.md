# Pain Radar OS Cloud Sync Summary (2026-12-12)

- **Mode**: `incremental`
- **Started**: 2026-12-12 11:55:00 UTC
- **Finished**: 2026-12-12 11:57:02 UTC
- **Bundle Size**: 305.8 KB (plain) / 56.7 KB (gzip)

## Dimensions Collected
- **ClinicalTrials.gov**: 54 trials
- **openFDA Approvals**: 100 approvals
- **openFDA FAERS Signals**: 159 AE pain-point signals
- **Target Science (Open Targets + RCSB PDB)**: 14 targets
- **Molecule Profiles (ChEMBL)**: 0 molecules
- **Literature (Europe PMC)**: 139 publications

## Source Health
- `ctgov`: **ok** (1.1s) — 54 unique trials (nav18_sodium:9/9, kor_biased_mor:2/2, postop_long_acting:24/24, cgrp_migraine:11/11, pain_china:21/21, pain_terminated_watchlist:2/2)
- `openfda_approvals`: **ok** (5.7s) — 100 FDA approvals
- `openfda_faers`: **ok** (16.0s) — 159 FAERS signals across 14 pain drugs
- `opentargets_pdb`: **ok** (8.6s) — 14 targets (Open Targets + RCSB PDB), 0 ChEMBL IDs discovered
- `chembl`: **error** (49.4s) — HTTP Error 500: Internal Server Error
- `europepmc`: **ok** (41.7s) — 139 Europe PMC publications
