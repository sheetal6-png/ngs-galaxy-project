# Module 1 — NGS Data Formats, QC & Preprocessing

**Dataset:** SRR17676981 — 16S metagenome of honeybee gut (adult worker), University of Bologna, PRJNA669646.

## Objective

Learn the FASTQ format, assess raw sequencing read quality, clean the data, and confirm the cleanup worked — the foundation every NGS pipeline is built on.

## Steps

### 1. Set up Galaxy
- Register a free account at [usegalaxy.org](https://usegalaxy.org)
- Activate the account via the confirmation email (required before running any tool)
- Create a new History, name it `Module1-QC`

### 2. Import the dataset
- Search the accession `SRR17676981` on [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra) or [ENA](https://www.ebi.ac.uk/ena/browser/home) to confirm it's valid and check file size
- In Galaxy: **Tools → search "Faster Download and Extract Reads in FASTQ"**
- Input type: `SRR accession` → paste `SRR17676981` → Run Tool
- If the SRA tool doesn't complete (e.g. account not yet activated), download the `.fastq.gz` files directly from the ENA "Read Files" section and use **Upload Data → Upload from Computer** instead

### 3. Inspect the FASTQ format
- Open the uploaded file and identify the 4-line read structure: read ID (`@...`), sequence, `+` separator, quality string (Phred scores)

### 4. Run quality control
- **Tools → FastQC** → select the raw FASTQ file → Run Tool
- Review: Per base sequence quality, Per sequence quality scores, GC content, adapter content

### 5. Trim and filter
- **Tools → Trimmomatic** → select the raw FASTQ file(s) as input → Run Tool
- This removes adapters and low-quality bases/reads

### 6. Re-run FastQC on the trimmed data
- Confirm the "Per base sequence quality" and "Per sequence quality scores" panels now pass (green)
- Note: for 16S amplicon data, "Per base sequence content" and "Per sequence GC content" commonly stay flagged (red/orange) — this is expected, not an error

## Result

Save your final FastQC report (post-trim) and a short note on what improved into `results/module1_kraken2_report.md` (see next section for the classification results built on top of this cleaned data).

## Key concepts covered

- FASTQ format and Phred quality scores
- Why QC comes before any downstream analysis
- Adapter trimming and quality filtering
- How to interpret a FastQC report
