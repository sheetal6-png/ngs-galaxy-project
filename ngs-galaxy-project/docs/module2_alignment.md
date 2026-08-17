# Module 2 — Alignment Algorithms & Mapping Tools

**Dataset:** Whole-genome sequencing (WGS) run, small bacterial genome (e.g. *E. coli* K-12) — select via NCBI SRA/ENA, filtering for `Strategy: WGS` and a small file size (tens of MB).

## Objective

Learn how raw sequencing reads are mapped back onto a known reference genome, and how to inspect that alignment.

## Steps

### 1. Select a WGS dataset
- Search [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra) for `Escherichia coli K-12 whole genome sequencing`
- Filter for `Library Strategy: WGS` (not AMPLICON/RNA-Seq)
- Pick a run with a small file size for classroom speed
- Record the accession number here: `______________`

### 2. Get the reference genome
- The standard *E. coli* K-12 MG1655 reference genome accession is `NC_000913.3`
- In Galaxy: **Tools → search "NCBI Datasets"** (or download the FASTA from NCBI directly and use Upload Data → Upload from Computer)

### 3. Repeat QC + trimming (reuse Module 1 skills)
- FastQC → Trimmomatic → FastQC on the new WGS reads

### 4. Align reads to the reference
- **Tools → search "BWA-MEM"** (or minimap2)
- Input: trimmed reads
- Reference: your uploaded/fetched genome FASTA
- Run Tool → produces a BAM/SAM alignment file

### 5. Visualize the alignment
- Use Galaxy's built-in IGV integration, or export the BAM and load into desktop IGV
- Observe read pileups against genome coordinates

## Result

Record alignment statistics (e.g. % reads mapped, mean coverage) into `results/module2_alignment_summary.md`.

## Key concepts covered

- Reference-based alignment vs. classification (contrast with Module 1)
- SAM/BAM file format basics
- Mapping quality and coverage
- Using IGV to visually confirm alignment
