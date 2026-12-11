# GEDI V2–V3 reproducibility archive for JARS

This repository contains the reproducibility archive for the final R4 manuscript:

**Reference location and observation selection shape GEDI V2–V3 canopy-height comparisons at three NEON sites**

## Download and run

1. Download [GEDI_JARS_Reproducibility.zip](./GEDI_JARS_Reproducibility.zip).
2. Extract the archive and open the included `README.md` for data sources, the environment, execution order, expected results, and optional reconstruction from source products.
3. From the extracted `GEDI_JARS_Reproducibility` directory, in a Python 3.8 environment, run:

```bash
python -m pip install -r requirements.txt
python check_package.py
python run_reproduction.py
```

The archive includes processing, native uint64 pairing, reference extraction, fixed two-dimensional perturbation, quality-selection and statistical-analysis code; six derived-data NPZ files; fixed parameters; 19 reference tables; a data dictionary; and Python dependency lists.

The statistical workflow runs offline from the supplied derived data. Independent extraction and execution reproduced all 19 reference tables byte for byte in the tested environment. The optional full-source reconstruction was not rerun during archive preparation; its verification scope is stated in the included README.

The uploaded ZIP is unchanged from the validated 8 December 2026 archive. Its SHA-256 digest is listed in [SHA256SUMS](./SHA256SUMS). No new experiments or revised scientific results were introduced for this upload. Large original remote-sensing products, account credentials, personal contact information, and internal development records are excluded.

## Access

This repository is public. Editors and reviewers can view the documentation and download the archive without signing in to GitHub. The original archive was prepared on 8 December 2026 and made publicly available on 11 December 2026.
