# Project Plan: Paper II - Zhou et al. 2023

## Chromosome-level genome assembly of *Niphotrichum japonicum*

Published: Frontiers in Plant Science, 18 October 2023
DOI: 10.3389/fpls.2023.1271357

### Aim

Reproduce and evaluate the genome assembly and transcriptomic analyses of the moss *Niphotrichum japonicum* from Zhou et al. 2023. Specifically:

- Assemble the *N. japonicum* genome using Nanopore long reads, polished with Illumina short reads
- Evaluate assembly quality and compare against the published assembly (191.6 Mb, contig N50 6.6 Mb, 97% BUSCO)
- Annotate the genome (structural + functional) and compare gene count to the paper's 26,898 protein-coding genes
- Perform differential gene expression analysis of heat stress (42C) vs control (20C) across 4 time points using 15 RNA-Seq samples

### Experimental design (from the paper)

- Organism: *Niphotrichum japonicum*, collected from Qianshan, Anhui Province, China
- Control (H0): cultured at 20C
- Heat stress at 42C for 4 durations: H1 (1h), H3 (3h), H6 (6h), H12 (12h)
- Samples pre-acclimated at 35C for 1h before heat treatment
- 3 biological replicates per condition = 15 RNA-Seq samples total
- Estimated genome size: 184.22 Mb (K-mer based)

### Data

| Data type | Sequencing | Amount | Source |
|---|---|---|---|
| Genomic DNA (long reads) | Nanopore PromethION | 79.16 Gb | NGDC BioProject PRJCA017860 |
| Genomic DNA (short reads) | Illumina NovaSeq 6000 150bp PE | 120.08 Gb | NGDC BioProject PRJCA017860 |
| RNA-Seq (15 samples) | Illumina NovaSeq 6000 150bp PE | - | NGDC BioProject PRJCA017860 |
| Hi-C | Illumina NovaSeq 6000 150bp PE | 116.88 Gb | NGDC BioProject PRJCA017860 |

Raw data on UPPMAX: `/proj/uppmax2026-1-61/Genome_Analysis/` (access via softlinks only).

### Methods: paper vs our approach

| Step | Paper used | We will use | Notes |
|---|---|---|---|
| Trimming | Trimmomatic v0.39 | Trimmomatic | Same |
| Genome assembly | Nextdenovo v2.5.0 | Flye | Different assembler, expect different N50 |
| Polishing (long reads) | NextPolish v1.3.1 (3 rounds) | - | We skip this step |
| Polishing (short reads) | Pilon v1.23 (3 rounds) | Pilon | Same tool, we may do fewer rounds |
| Scaffolding | Juicer + 3D-DNA + Juicebox | Yahs (extra) | Extra analysis |
| Assembly QC | BUSCO v3.1.0 (Viridiplantae odb10) | BUSCO + QUAST | Same BUSCO lineage |
| Repeat masking | RepeatMasker + de novo libraries | RepeatMasker | Simpler approach |
| Structural annotation | BRAKER2 v2.1.5 + protein evidence from 7 species | BRAKER3 | Similar pipeline |
| Functional annotation | eggNOG-mapper v2, InterProScan, DIAMOND, PANNZER2 | eggNOGmapper | Subset of their tools |
| RNA mapping | HISAT2 v2.2.0 | STAR or hisat2 | Both are splice-aware |
| Read counting | StringTie v2.2.1 (TPM) | HTSeq or featureCounts | Different counting method |
| DE analysis | DESeq2 (FC>2, p<0.05) | DESeq2 | Same tool and thresholds |

### Workflow

```
Nanopore reads (79.16 Gb)
  |
  +--> QC (FastQC)
  |
  +--> Genome Assembly (Flye, ~5h 16 cores)
  |       |
  |       v
  |   Draft assembly
  |       |
  |       v
  |   Align Illumina reads (BWA) --> Polish (Pilon, ~12h 2 cores)
  |       |
  |       v
  |   Polished assembly
  |       |
  |       +--> Assembly evaluation (QUAST + BUSCO)
  |       |       Compare to paper: 191.6 Mb, N50 6.6 Mb, 97% BUSCO
  |       |
  |       +--> Repeat masking (RepeatMasker, ~1h40m 4 cores)
  |       |       Paper reports 34.74% repeats
  |       |       |
  |       |       v
  |       |   Softmasked genome
  |       |       |
  |       |       v
  |       |   Structural annotation (BRAKER3, ~3h 16 cores)
  |       |       Paper found 26,898 genes
  |       |       |
  |       |       v
  |       |   Functional annotation (eggNOGmapper, ~2h)
  |       |       Paper: 82.27% of genes annotated
  |       |
  |       +--> (Extra) Scaffold with Hi-C (Yahs, ~1h 4 cores)
  |
Illumina DNA reads (120.08 Gb)
  |
  +--> QC (FastQC)
  |
  +--> Trimming (Trimmomatic)
  |
  +--> Used for Pilon polishing (above)
  |
RNA-Seq reads (15 samples: H0x3, H1x3, H3x3, H6x3, H12x3)
  |
  +--> QC (FastQC)
  |
  +--> Trimming (Trimmomatic)
  |
  +--> QC after trimming (FastQC)
  |
  +--> Map to assembled genome (hisat2 or STAR)
  |
  +--> Read counting (HTSeq or featureCounts)
  |
  +--> Differential expression (DESeq2 in R)
          Comparisons: H1 vs H0, H3 vs H0, H6 vs H0, H12 vs H0
          Thresholds: |log2FC| > 1 and p < 0.05
          Paper found 10,070 DEGs total
```

### Time Plan

| Date | Session | Task | Status |
|---|---|---|---|
| 27/3 | Compulsory seminar | Attend seminar | |
| 08/4 | GitHub/Biology | Set up GitHub repo, read paper, understand biology | |
| 10/4 | Project plan | Finalize project plan, download metadata, set up directory structure | |
| 15/4 | Genome assembly | Start Nanopore assembly with Flye (~5h, 16 cores). Submit as batch job. | |
| 16/4 | Compulsory - Genome assembly | Assembly should be done. Align Illumina reads (BWA), start Pilon polishing (~12h). Submit overnight. | |
| 21/4 | Assembly evaluation | Run QUAST + BUSCO on polished assembly. Compare to paper Table 1. | |
| 24/4 | Genome masking | Run RepeatMasker with softmasking (~1h40m, 4 cores) | |
| 28/4 | Compulsory - Annotation | Set up BRAKER3 (copy AUGUSTUS config + GeneMark key). Run BRAKER3 (~3h, 16 cores). Start eggNOGmapper (~2h). | |
| 5/5 | Annotation / Comparative genomics | Finalize annotation. Start extras if time allows. | |
| 8/5 | RNA trimming | Trim all 15 RNA-Seq samples (Trimmomatic). Run FastQC before/after. | |
| 11/5 | Compulsory - RNA mapping | Map all 15 samples to genome (hisat2 ~20min 16 cores, or STAR ~15min 8 cores). Convert to sorted BAM. | |
| 13/5 | Read counting | Run featureCounts on all 15 BAM files (~12h, 1 core). Submit as batch job. | |
| 19/5 | Compulsory - DE analysis | Run DESeq2 in R: H1/H3/H6/H12 vs H0. Generate MA plots, volcano plots, PCA, heatmaps. | |
| 22/5 | Wiki | Finalize GitHub wiki with all results, methods, and biological interpretation | |
| 26/5 | Presentations | 10 min presentation + 5 min discussion | |

### Long-running steps to plan around

| Step | Software | Estimated time | Submit as |
|---|---|---|---|
| Genome assembly | Flye | ~5h (16 cores) | Batch job |
| Illumina alignment for polishing | BWA + samtools | ~1h (2 cores) | Batch job |
| Assembly polishing | Pilon | ~12h (2 cores) | Batch job (overnight) |
| Repeat masking | RepeatMasker | ~1h40min (4 cores) | Batch job |
| Structural annotation | BRAKER3 | ~3h (16 cores) | Batch job |
| RNA mapping (15 samples) | hisat2 + samtools | ~20min (16 cores) | Batch job |
| Read counting (15 samples) | featureCounts | ~12h (1 core) | Batch job (overnight) |

### Directory Structure

```
genome_analysis/
|-- analyses/
|   |-- 01_QC_raw/
|   |-- 02_trimming/
|   |-- 03_QC_trimmed/
|   |-- 04_genome_assembly/
|   |-- 05_assembly_polishing/
|   |-- 06_assembly_evaluation/
|   |-- 07_repeat_masking/
|   |-- 08_structural_annotation/
|   |-- 09_functional_annotation/
|   |-- 10_rna_mapping/
|   |-- 11_read_counting/
|   |-- 12_differential_expression/
|-- code/
|   |-- 00_setup.sh
|   |-- 01_fastqc_raw.sh
|   |-- 02_trimming.sh
|   |-- 03_fastqc_trimmed.sh
|   |-- 04_flye_assembly.sh
|   |-- 05_bwa_align.sh
|   |-- 06_pilon_polishing.sh
|   |-- 07_quast_busco.sh
|   |-- 08_repeatmasker.sh
|   |-- 09_braker3.sh
|   |-- 10_eggnog.sh
|   |-- 11_rna_mapping.sh
|   |-- 12_featurecounts.sh
|   |-- 13_deseq2.R
|-- data/
|   |-- metadata/
|   |   |-- SraRunTable.csv
|   |-- raw_data -> /proj/uppmax2026-1-61/Genome_Analysis/...
|-- results/
    |-- figures/
```

### Data Management

- Raw data accessed via softlinks (never copy)
- All intermediate files stored in home directory on UPPMAX (`/home/<username>/`)
- Large files (BAM) stored in project directory (`/proj/uppmax2026-1-61/nobackup/work/`)
- All output files compressed where possible (gzip FASTQ, BAM instead of SAM)
- Monitor disk usage with `uquota -u <username>`
- Expected GC content: ~42% (use as sanity check in FastQC)

### Reference values from the paper (for comparison)

| Metric | Paper's result |
|---|---|
| Genome size | 191.6 Mb |
| Contig N50 | 6.60 Mb |
| Scaffold N50 | 14.23 Mb |
| Chromosomes | 14 |
| GC ratio | 41.86% |
| Protein-coding genes | 26,898 |
| Gene density | 14.39 genes/100 kb |
| Repeats | 34.74% |
| BUSCO completeness | ~97% (Viridiplantae odb10) |
| Total DEGs | 10,070 (37.44% of genes) |
| Upregulated DEGs | 3,819 |
| Downregulated DEGs | 6,253 |

### Extra Analyses (for higher grade)

- Scaffold assembly with Hi-C data (Yahs, ~1h) - paper used Juicer + 3D-DNA
- Assemble chloroplast genome (GetOrganelle, ~2h) - paper used GetOrganelle v1.7.5.0 + NOVOPlasty v3.5
- Assembly evaluation with Merqury
- Gene enrichment analysis (rrvgo) - paper found enrichment in "response to osmotic stress", "response to karrikin"
- Synteny plot with a related genome - paper compared to *C. purpureus* GG1 and other mosses using jcvi
- Identify duplicated genes - paper found 7,835 duplicated genes (29.13%)
- WGCNA co-expression network analysis - paper identified 9 modules and 122 hub genes
- Identify gene islands (physical clusters of upregulated genes)
