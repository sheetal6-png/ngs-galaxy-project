# Module 3 — Variant Calling Methods & Deep Learning Approaches

**Input:** The aligned BAM file produced in Module 2, plus the same reference genome.

## Objective

Identify positions where the sequenced sample differs from the reference genome (SNPs, small insertions/deletions), using both a traditional statistical method and (optionally) a deep-learning-based method — and compare them.

## Steps

### 1. Traditional variant calling
- **Tools → search "bcftools"** (or FreeBayes)
- Input: BAM file from Module 2, plus the reference genome
- Run Tool → produces a VCF (Variant Call Format) file listing each variant, its position, and confidence

### 2. Inspect variants in IGV
- Load the BAM + VCF together in IGV
- Pick 1–2 called variants and manually confirm they look genuine (consistent read support, reasonable depth) rather than an alignment artifact

### 3. Deep-learning-based variant calling (optional / comparison)
- Search **"DeepVariant"** in Galaxy Tools
- If available: run it on the same BAM + reference, and compare its VCF output to the bcftools/FreeBayes result
- If not available on your Galaxy server: use this as a conceptual discussion instead — DeepVariant (Google) replaces the traditional statistical variant-calling model with a trained neural network that treats the pileup as an image classification problem, often improving accuracy in repetitive or difficult genome regions

### 4. Compare results
- How many variants did each method call?
- Do they agree on the same positions?
- Where they disagree, which looks more trustworthy when checked manually in IGV?

## Result

Record your variant counts and any comparison notes into `results/module3_variants_summary.md`.

## Key concepts covered

- VCF file format
- Statistical vs. deep-learning approaches to variant calling
- How to sanity-check a called variant manually
- Strengths/limitations of each approach
