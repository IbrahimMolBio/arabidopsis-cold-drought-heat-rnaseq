# Transcriptome Analysis of Arabidopsis Cold, Drought, and Heat Stresses

### Reproducible RNA-seq Analysis and Calcium-Associated Stress Signalling

**Organism:** *Arabidopsis thaliana*  
**Dataset:** [GSE226105 – NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE226105)  
**Research area:** Plant Stress Biology · Transcriptomics · Bioinformatics · Systems Biology  
**Project status:** Work in Progress

## 1. Project Overview

This project investigates the transcriptomic responses of *Arabidopsis thaliana* to three major abiotic stresses: cold, drought, and heat. Using publicly available RNA-sequencing data from GEO dataset GSE226105, the study aims to identify stress-responsive genes, characterize shared and condition-specific molecular responses, and investigate candidate regulatory components associated with calcium-mediated stress signalling.

The initial experimental design comprises 12 selected samples, including three control-labelled samples and three biological replicates for each stress condition. Sample selection, experimental comparability, and the interpretation of the original control designation will be documented and validated before final statistical modelling.

## 2. Research Objectives

- Characterize transcriptional responses to cold, drought, and heat stress.
- Identify differentially expressed genes using statistically appropriate methods.
- Compare shared and stress-specific gene-expression patterns.
- Investigate calcium-associated signalling components, including CBL–CIPK modules, calcium-dependent protein kinases, calcium sensors, and responsive transcription factors.
- Prioritize candidate regulatory genes and pathways using functional and literature-based evidence.
- Establish a reproducible and transparent RNA-seq analysis workflow.

## 3. Computational Workflow

The planned workflow includes:

1. GEO/SRA metadata verification and sample mapping.
2. Raw sequencing data acquisition and FASTQ preparation.
3. Sequencing quality assessment using FastQC and MultiQC.
4. Evidence-based adapter and quality trimming, where required.
5. Reference-based alignment using STAR.
6. Gene-level quantification using featureCounts.
7. Differential expression analysis using DESeq2.
8. GO and pathway enrichment analysis.
9. Comparative analysis of stress-responsive pathways.
10. Calcium-associated regulatory network investigation.

## 4. Reproducibility

Analysis scripts, sample metadata, software versions, reference information, parameters, quality-control summaries, and generated figures will be documented and maintained under version control.

Raw FASTQ files and large intermediate files will remain in their public repositories or local research storage. Their accessions and retrieval information will be documented here.

## 5. Current Progress

- GEO dataset selected.
- Twelve candidate samples mapped to their GSM, SRX, and SRR accessions.
- Sample metadata workbook prepared.
- SRA Toolkit setup initiated.
- FASTQ preparation and initial FastQC assessment completed for SRR23615409.

Full metadata validation, remaining sample processing, gene quantification, and downstream biological analyses are ongoing or planned.

## 6. Scientific Scope and Limitations

RNA-seq measures transcript abundance. It does not directly establish calcium influx, ion-channel activation, protein phosphorylation, or causal gene function. Calcium-associated genes identified through computational analysis will therefore be treated as candidate regulatory components unless supported by independent experimental evidence.

## 7. Data Source

NCBI Gene Expression Omnibus: [GSE226105](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE226105)

All original dataset contributions will be appropriately attributed.

---

**Project maintained by:** Ibrahim MolBio  
**Status:** Ongoing computational research project.
