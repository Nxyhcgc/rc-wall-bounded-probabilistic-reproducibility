# RC-wall bounded probabilistic prediction

Research materials for **Mechanics-informed bounded probabilistic prediction of peak shear strength of shear-critical reinforced-concrete walls**.

## Download

- [Complete data and code package](RC_wall_reproducibility.zip?raw=true)
- [Supplementary methods, tables index and figures](Supplementary_material_R3-1.docx?raw=true)

Download and extract the ZIP before running the scripts. The archive contains `data/`, `code/`, `original_code/`, `results/`, `supplementary/`, `provenance/`, `archived_runs/` and `validation/`.

## Verify saved results

From the extracted package directory, run:

```bash
python code/verify_results.py
```

This check uses the Python standard library. It verifies hashes, record and fold alignment, and recomputes metrics from saved predictions. It does not train a model. Full training commands and environment requirements are in the archive's `README.txt`. Numerical-package availability and cross-environment equivalence are not certified; see its environment notes.

## Scope and provenance

The scoped analysis contains 1,092 specimens from 91 Sources. The full audit-corrected database contains 1,115 specimens from 93 Sources. Both versions and the 23-record exclusion register are preserved. Cohort restriction was retrospective; missing source metadata and other limitations remain documented. Packaging does not certify unresolved records or remove cohort-selection uncertainty.

The archive is a byte-preserved snapshot prepared before GitHub publication. Its statements that public upload had not yet occurred describe that earlier packaging stage. This repository provides the subsequent public distribution. Journal-system attachment visibility remains a separate check.

The package includes saved estimators for evaluation reproduction, not an independently validated deployment model. Saved-result checks and code preflight passed locally; complete model training was not repeated for this publication step.

## File integrity

`RC_wall_reproducibility.zip` SHA256:

```text
215e4762076980d6c5bf6c65c66856f04339df37f16f19438adbb0362c5b32ec
```

The extracted archive includes a per-file `MANIFEST_SHA256.json`.

Original publication full texts and third-party software binaries are not redistributed. No blanket licence over underlying third-party material is asserted.
