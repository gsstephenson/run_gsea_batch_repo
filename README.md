# GSEA Batch Pipeline

This repository packages the shell pipeline that generated the CU Boulder RINN lab GSEA results linked in `log1/GSEA_outputs`. The script orchestrates Broad Institute's `gsea-cli.sh` across every GEO dataset dropped into `Input_for_GSEA`, iterating over the RINN lab gene sets and automatically retrying with multiple chip annotations whenever needed.

## Contents

- `run_gsea_batch.sh` – orchestrates parallel GSEA CLI runs across all detected datasets and gene set collections.
- `README.md` – the document you are reading.
- `demo/` – lightweight synthetic inputs you can point the pipeline at to verify your installation.

## Prerequisites

- GSEA desktop package 4.4.0 (or compatible) installed locally. The script assumes the CLI entry point is at `/opt/GSEA_Linux_4.4.0/gsea-cli.sh`; override by exporting `GSEA_HOME` or `GSEA_CLI` before launch if your install lives elsewhere.
- An active internet connection to download the Ensembl and NCBI chip annotations on-demand from Broad's FTP server, unless you mirror the files locally and update the chip URIs inside the script.
- Bash 4+, `find`, `sed`, and core GNU utilities.

## Preparing Inputs

Place all inputs inside `Input_for_GSEA/` next to the script:

- One `.gct` expression matrix per dataset (named `GSE*.gct`).
- A matching `.cls` file for every dataset (the basename must start with the same `GSE` identifier).
- The gene set (`.gmt`) files the pipeline references by default:
  - `dox_downl2f1.gmt`
  - `dox_upl2f1.gmt`
  - `DOX_RESPONSIVE_GENESET_1_msigdb.gmt`
  - `Dox_Up+Down_l2f1.gmt`

> Tip: the script inspects the second line of each `.cls` file to derive phenotype labels. If your CLS formatting differs, export `CLS_SUFFIX_OVERRIDE` to supply a custom suffix (for example `export CLS_SUFFIX_OVERRIDE="#Treatment_vs_Control"`).

## Running the Pipeline

```
./run_gsea_batch.sh
```

Set `INPUT_DIR`, `OUTPUT_DIR`, or `LOG_DIR` to override the default folder layout without editing the script. The same pattern works for `GSEA_HOME`, `GSEA_CLI`, and `MAX_JOBS`.

Key behaviors:

- Validates that every required file is present before starting any work.
- Detects identifier type (Ensembl, NCBI, or gene symbols) per dataset and dynamically orders chip-collapse attempts so the most likely mapping runs first.
- Launches one background process per dataset and limits concurrency via `MAX_JOBS` (default `4`). Override with `export MAX_JOBS=8` or similar to match your hardware.
- Writes dataset-specific logs under `GSEA_outputs/logs/`. Each log captures GSEA CLI command invocations, chip attempts, and any failures.

## Demo Run

Validate your setup with the fabricated dataset in `demo/Input_for_GSEA`:

```
export INPUT_DIR="$(pwd)/demo/Input_for_GSEA"
export OUTPUT_DIR="$(pwd)/demo/GSEA_outputs_demo"
./run_gsea_batch.sh
```

The demo finishes quickly and produces reports under `demo/GSEA_outputs_demo/`, offering a safe way to confirm the CLI path, chip downloads, and parallelism on your machine.

## Output Layout

All reports are written beneath `GSEA_outputs/`:

- `GSE<id>_<analysis>.Gsea.<timestamp>/` – the GSEA report folder created per dataset and per gene set collection.
- `GSEA_outputs/logs/<GSEid>.log` – full execution trace for each dataset.

During the CU Boulder rotation this pipeline produced the directories now published in `log1/GSEA_outputs/`, covering datasets:

`GSE100132`, `GSE136920`, `GSE159778`, `GSE186207`, `GSE205721`, `GSE208379`, `GSE217580`, `GSE219008`, `GSE233140`, `GSE234395`, `GSE239857`, `GSE240722`, `GSE271430`, `GSE272779`, `GSE278335`, and `GSE34736`, each evaluated against the four gene set collections listed above.

## Customization

- **Directory overrides** – set `INPUT_DIR`, `OUTPUT_DIR`, or `LOG_DIR` to point at alternate folders (for example the synthetic demo inputs) without editing the script.
- **Chip override** – edit the `ENSEMBL_CHIP` and `NCBI_CHIP` URLs or set local file paths if you host annotation files internally.
- **Gene sets** – update the `ANALYSES` array to add/remove GMT files. The format is `Label|filename.gmt`.
- **Phenotype suffix** – use `CLS_SUFFIX_OVERRIDE` when the auto-derived `#PhenotypeB_versus_PhenotypeA` suffix does not match the columns present in your `.cls` file.

## Troubleshooting

- Inspect `GSEA_outputs/logs/<dataset>.log` for the full CLI command and error output if a dataset fails. The script will try every configured chip option in turn before giving up.
- Failures exit with a non-zero status so batch jobs can be re-run after resolving the issue; successful analyses remain untouched on subsequent runs.

By sharing this repository, collaborators can recreate the exact batch environment used in the rotation, swap in their own `Input_for_GSEA` directory, and regenerate the full set of GSEA reports end-to-end.