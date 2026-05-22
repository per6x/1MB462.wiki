# 01 - Quality Control

FastQC checks if sequencing reads look good enough to use.

Reports are in `analyses/01_fastqc_raw/`.

## What We Checked

| Data | Why it matters |
|---|---|
| Nanopore DNA reads | Used by Flye for assembly |
| Illumina DNA reads | Later trimmed and used by Pilon |
| RNA-seq reads | Later mapped for expression analysis |

## Main Result

Illumina DNA and RNA-seq reads looked good enough to use.

Nanopore looked worse in FastQC, but FastQC is mainly made for short Illumina reads, not Nanopore long reads. So we should not judge Nanopore quality too strongly from FastQC alone.

## Key Plots

In the FastQC quality plots, higher scores mean better base calls. Green is good quality, yellow is okay, and red is poor.

Raw Illumina DNA reads stayed in the green quality area.

| R1 | R2 |
|---|---|
| ![Raw Illumina R1 quality](figures/fastqc/raw_R1_per_base_quality.png) | ![Raw Illumina R2 quality](figures/fastqc/raw_R2_per_base_quality.png) |

The RNA-seq samples had similar quality. Here are one control and one heat-treated example.

| Control example | Heat example |
|---|---|
| ![Control RNA-seq quality](figures/fastqc/rna/Control_1_f1_per_base_quality.png) | ![Heat RNA-seq quality](figures/fastqc/rna/Heat_treated_42_12h_1_f1_per_base_quality.png) |

FastQC is not made for Nanopore long reads, so the results do not represent the actual quality. We need to use other tools to properly access the quality.

![Nanopore quality](figures/fastqc/nanopore/nanopore_per_base_quality.png)

## Questions

**1. How is the quality of the data?**  
The Illumina DNA reads are good. The RNA-seq reads are also good enough and no sample looks like a clear outlier. Nanopore reads are noisier, but that is normal.

**2. What can cause FastQC fails? Can they cause problems later?**  
Fails can come from low quality, adapters, unusual GC content, uneven base content, or many duplicated reads. RNA-seq duplication is also common because highly expressed genes produce many reads.

## Take-home Message

The raw data was good enough to continue. Only the Illumina DNA reads were trimmed in the next step.

[Back to Home](Home)
