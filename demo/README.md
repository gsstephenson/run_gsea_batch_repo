# Demo Data Set

The `Input_for_GSEA` folder in this directory contains a miniature, fully synthetic expression matrix (`GSE_DEMO.gct`), class labels (`GSE_DEMO.cls`), and the four GMT files referenced by `run_gsea_batch.sh`. The numbers are fabricated but structured to trigger the expected doxycycline response patterns, so the Broad GSEA CLI can execute end-to-end without downloading the full CU Boulder datasets.

## Files

- `GSE_DEMO.gct` – 35-gene expression matrix with six samples (three `DoxNeg`, three `DoxPos`).
- `GSE_DEMO.cls` – phenotype labels aligned with the columns in the GCT file.
- `dox_downl2f1.gmt`, `dox_upl2f1.gmt`, `DOX_RESPONSIVE_GENESET_1_msigdb.gmt`, `Dox_Up+Down_l2f1.gmt` – compact gene set collections mirroring the filenames required by the pipeline.

## Quick Start

Test your environment without touching real data by exporting the demo directory as the input location before running the batch script:

```
export INPUT_DIR="$(pwd)/demo/Input_for_GSEA"
export OUTPUT_DIR="$(pwd)/demo/GSEA_outputs_demo"
./run_gsea_batch.sh
```

The script will write reports under `demo/GSEA_outputs_demo/` while leaving your production directories untouched. When finished, inspect the logs in `demo/GSEA_outputs_demo/logs/` to confirm each analysis completed successfully.

## Cleanup

Delete the generated demo outputs once you are done validating the pipeline:

```
rm -rf demo/GSEA_outputs_demo
```

Feel free to modify the synthetic values or gene set membership to experiment with alternative behaviors, so long as the file structure matches the Broad GSEA CLI requirements.
