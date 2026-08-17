# NGS Analysis in Galaxy — Teaching Project

A hands-on, dry-lab Next-Generation Sequencing (NGS) project built entirely in [Galaxy](https://usegalaxy.org), using real public sequencing data. No wet lab, no local compute — everything runs in the browser.

This repository documents a full NGS workflow across three modules:

1. **Module 1 — Data Formats, QC & Preprocessing** (16S metagenome, honeybee gut microbiome)
2. **Module 2 — Alignment & Mapping** (whole-genome sequencing, bacterial genome)
3. **Module 3 — Variant Calling** (traditional + deep-learning-based)

## Why this project

Real, published sequencing data is used throughout — not simulated or toy data — so the workflow, tools, and outputs mirror what's used in actual research and clinical labs, just scaled down to run fast in a classroom setting.

## Tools used

| Tool | Purpose |
|---|---|
| [Galaxy](https://usegalaxy.org) | Browser-based analysis platform (no install required) |
| FastQC | Sequencing read quality control |
| Trimmomatic | Adapter/quality trimming |
| Kraken2 | Taxonomic classification (metagenomics) |
| Krona | Interactive taxonomy visualization |
| BWA-MEM / minimap2 | Read alignment to a reference genome |
| IGV | Alignment visualization |
| bcftools / FreeBayes | Traditional variant calling |
| DeepVariant (optional) | Deep-learning-based variant calling |

## Repository structure

```
ngs-galaxy-project/
├── README.md                 # This file
├── docs/
│   ├── module1_qc_preprocessing.md
│   ├── module2_alignment.md
│   └── module3_variant_calling.md
├── workflows/
│   └── galaxy_workflow_export.ga   # (add after exporting from Galaxy)
└── results/
    ├── module1_kraken2_report.md
    ├── module2_alignment_summary.md
    └── module3_variants_summary.md
```

## How to reproduce this project

1. Create a free account at [usegalaxy.org](https://usegalaxy.org)
2. Follow the step-by-step instructions in each `docs/moduleX_*.md` file, in order
3. As you complete each module, export your results (screenshots, report tables, or Galaxy's own "Export History") into the matching `results/` file
4. Optionally, export your finished Galaxy workflow (**Workflow → Extract Workflow from History**) and save the `.ga` file into `workflows/` — this makes your exact pipeline re-runnable by anyone with one click

## Datasets used

| Module | Accession | Organism | Type | Size |
|---|---|---|---|---|
| 1 | SRR17676981 | Honeybee gut (16S metagenome) | Amplicon | ~30 MB |
| 2 | *(to be selected)* | *E. coli* K-12 (or similar) | WGS | *(select a small run, tens of MB)* |
| 3 | Same as Module 2 | *E. coli* K-12 | WGS | — |

## License

Educational use. Public sequencing data used under the terms of the original archive (NCBI SRA / ENA / EBI).
