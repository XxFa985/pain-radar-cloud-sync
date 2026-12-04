# Pain Radar OS Cloud Sync Summary (2026-12-04)

- **Mode**: `incremental`
- **Started**: 2026-12-04 11:08:55 UTC
- **Finished**: 2026-12-04 11:10:26 UTC
- **Bundle Size**: 310.8 KB (plain) / 57.2 KB (gzip)

## Dimensions Collected
- **ClinicalTrials.gov**: 64 trials
- **openFDA Approvals**: 99 approvals
- **openFDA FAERS Signals**: 159 AE pain-point signals
- **Target Science (Open Targets + RCSB PDB)**: 14 targets
- **Molecule Profiles (ChEMBL)**: 0 molecules
- **Literature (Europe PMC)**: 137 publications

## Source Health
- `ctgov`: **ok** (1.4s) — 64 unique trials (nav18_sodium:9/9, kor_biased_mor:1/1, postop_long_acting:31/31, cgrp_migraine:10/10, pain_china:19/19, pain_terminated_watchlist:3/3)
- `openfda_approvals`: **ok** (5.0s) — 99 FDA approvals
- `openfda_faers`: **ok** (14.5s) — 159 FAERS signals across 14 pain drugs
- `opentargets_pdb`: **ok** (7.0s) — 14 targets (Open Targets + RCSB PDB), 0 ChEMBL IDs discovered
- `chembl`: **error** (44.0s) — HTTP Error 500: Internal Server Error
- `europepmc`: **ok** (18.9s) — 137 Europe PMC publications
