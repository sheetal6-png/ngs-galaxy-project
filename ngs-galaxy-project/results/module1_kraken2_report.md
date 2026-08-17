# Module 1 Results — Taxonomic Classification (Honeybee Gut, SRR17676981)

## Pipeline followed
Raw FASTQ → FastQC → Trimmomatic → FastQC (confirm) → Kraken2 (SILVA 138 16S database) → Report → Krona visualization

## Why Kraken2 + SILVA instead of alignment/variant calling
This dataset is a **16S rRNA amplicon** sample (a mixed bacterial community, not one organism's genome), so the correct downstream step is taxonomic classification, not reference alignment or variant calling.

## Classification results (Kraken2, SILVA 138 16S database)

| % of reads | Rank | Taxon |
|---|---|---|
| 70.13% | Phylum | Firmicutes |
| 58.82% | Class | Bacilli |
| 49.49% | Order | Lactobacillales |
| 48.22% | Family | Lactobacillaceae |
| 35.06% | Genus | **Lactobacillus** |
| 0.11% | Genus | Pediococcus |
| 0.23% | Family | Streptococcaceae |
| 0.21% | Genus | Streptococcus |
| 0.01% | Genus | Lactococcus |
| 0.15% | Family | Enterococcaceae |

*(Add the unclassified/root % from the top rows of your own report, and any additional genus-level rows you find further down the table.)*

## Interpretation

**Lactobacillus dominance (35.06%) is a biologically meaningful, expected result** — Lactobacillus is one of the core, well-documented genera in the honeybee gut microbiome. This confirms the pipeline worked correctly and the classification is trustworthy, not noise.

The original study (Impact of antibiotics and natural feed additives on the microbial community of the honeybee, University of Bologna) investigated how these dominant, beneficial genera shift under antibiotic or feed-additive exposure — a good discussion point for students: *what would you expect this table to look like in an antibiotic-treated sample instead?*

## Files to attach here
- [ ] FastQC report (raw) — screenshot or exported HTML
- [ ] FastQC report (post-trim) — screenshot or exported HTML
- [ ] Kraken2 Report file (tabular) — export from Galaxy
- [ ] Krona chart — screenshot or exported HTML
