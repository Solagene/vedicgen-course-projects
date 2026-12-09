# NGS Data Analysis: WGS & WES: project brief

> Capstone project of the Vedicgen course **[NGS Data Analysis: WGS & WES](https://solagene.com/vedicgen/courses/ngs-data-analysis/)** (Intermediate level).

## Find and defend a candidate variant

Run a full workflow on a public exome dataset, prioritize variants, and defend the final candidate with evidence from read-level review and population and clinical databases.

## Public data used

| Dataset | Source | Used for |
|---|---|---|
| Genome in a Bottle HG001 (NA12878) | NIST Genome in a Bottle, exome and chromosome subsets | Variant calling against a known truth set |
| GRCh38 reference genome | Genome Reference Consortium, via Ensembl or NCBI | Alignment and annotation |
| ClinVar and gnomAD | NCBI ClinVar; gnomAD | Clinical significance and population frequency of candidates |

## Tools

FastQC, MultiQC, fastp, BWA, SAMtools, GATK, bcftools, VEP, IGV

## Skills you practice

- Read QC
- Short-read alignment
- BAM processing
- GATK variant calling
- Variant annotation
- Benchmarking against truth sets
- IGV review

## By the end you can

- Assess and clean raw reads with FastQC, MultiQC and fastp
- Align reads with BWA-MEM and process BAM files with SAMtools
- Call variants following GATK best practices, and with bcftools
- Filter and annotate variants with VEP and population databases
- Measure precision and recall against a truth set and explain coverage metrics to a reviewer

## Take the course

Syllabus, cohort dates, fees and the certificate: **https://solagene.com/vedicgen/courses/ngs-data-analysis/**
