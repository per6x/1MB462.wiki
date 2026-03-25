# Project Plan: Paper II - Zhou et al. 2023

## Chromosome-level genome assembly of *Niphotrichum japonicum*

### Aim

Reproduce and evaluate the genome assembly and transcriptomic analyses of the moss *Niphotrichum japonicum* from Zhou et al. 2023. Specifically:

- Assemble a chromosome-level genome of *N. japonicum* using long reads (Nanopore), polished with short reads (Illumina)
- Evaluate the quality of the assembly
- Annotate the genome (structural + functional)
- Perform differential gene expression analysis under heat stress conditions using RNA-Seq data

### Data

| Data type | Sequencing | Source | Use |
|---|---|---|---|
| Genomic DNA | Oxford Nanopore | NCBI SRA | De novo genome assembly |
| Genomic DNA | Illumina | NCBI SRA | Assembly polishing and QC |
| RNA-Seq | Illumina | NCBI SRA | Differential expression under heat stress |
| Hi-C | Illumina | NCBI SRA | Scaffolding (extra analysis) |

All raw data will be accessed from `/proj/uppmax2026-1-61/Genome_Analysis/` on UPPMAX via softlinks. Metadata will be downloaded from SRA and stored as a `.csv` file.

### Workflow

```
Nanopore reads
  |
  +--> QC (FastQC)
  |
  +--> Genome Assembly (Flye)
  |       |
  |       v
  |   Draft assembly
  |       |
  |       v
  |   Polish with Illumina reads (Pilon)
  |       |
  |       v
  |   Polished assembly
  |       |
  |       +--> Assembly evaluation (QUAST + BUSCO)
  |       |
  |       +--> Repeat masking (RepeatMasker)
  |       |       |
  |       |       v
  |       |   Masked genome
  |       |       |
  |       |       v
  |       |   Structural annotation (BRAKER3)
  |       |       |
  |       |       v
  |       |   Functional annotation (eggNOGmapper)
  |       |
  |       +--> (Extra) Scaffold with Hi-C (Yahs)
  |
RNA-Seq reads (heat stress + control, multiple time points)
  |
  +--> QC (FastQC)
  |
  +--> Trimming (Trimmomatic)
  |
  +--> QC after trimming (FastQC)
  |
  +--> Map to assembled genome (STAR or hisat2)
  |
  +--> Read counting (HTSeq or featureCounts)
  |
  +--> Differential expression analysis (DESeq2 in R)
```

### Time Plan

| Date | Session | Task | Status |
|---|---|---|---|
| 27/3 | Compulsory seminar | Attend seminar | |
| 08/4 | GitHub/Biology | Set up GitHub repo, read paper, understand biology | |
| 10/4 | Project plan | Finalize project plan, download metadata, set up directory | |
| 15/4 | Genome assembly | Start Nanopore assembly with Flye (~5h, 16 cores) | |
| 16/4 | Compulsory - Genome assembly | Assembly should be done; start polishing with Pilon (~12h) | |
| 21/4 | Assembly evaluation | Run QUAST + BUSCO on polished assembly | |
| 24/4 | Genome masking | Run RepeatMasker (~1h40m, 4 cores) | |
| 28/4 | Compulsory - Annotation | Start BRAKER3 (~3h, 16 cores) + eggNOGmapper (~2h) | |
| 5/5 | Annotation / Comparative genomics | Finalize annotation, start extras if time allows | |
| 8/5 | RNA trimming | Trim RNA-Seq reads (Trimmomatic), run FastQC before/after | |
| 11/5 | Compulsory - RNA mapping | Map RNA-Seq reads to genome (STAR ~15min or hisat2 ~20min) | |
| 13/5 | Read counting | Run featureCounts (~12h for 6 samples) | |
| 19/5 | Compulsory - DE analysis | Run DESeq2 in R, generate plots and results | |
| 22/5 | Wiki | Finalize GitHub wiki, upload all code and documentation | |
| 26/5 | Presentations | 10 min presentation + 5 min discussion | |

### Long-running steps to plan around

| Step | Software | Estimated time |
|---|---|---|
| Genome assembly | Flye | ~5h (16 cores) |
| Assembly polishing | Pilon | ~12h (2 cores) |
| Repeat masking | RepeatMasker | ~1h40min (4 cores) |
| Structural annotation | BRAKER3 | ~3h (16 cores) |
| RNA mapping + counting | STAR/featureCounts | ~12h total (1 core) |

Submit these as batch jobs to run overnight when possible.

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
|   |-- 05_pilon_polishing.sh
|   |-- 06_quast_busco.sh
|   |-- 07_repeatmasker.sh
|   |-- 08_braker3.sh
|   |-- 09_eggnog.sh
|   |-- 10_rna_mapping.sh
|   |-- 11_featurecounts.sh
|   |-- 12_deseq2.R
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
- All output files compressed where possible
- Monitor disk usage with `uquota -u <username>`

### Extra Analyses (for higher grade)

- Scaffold assembly with Hi-C data (Yahs, ~1h)
- Assemble chloroplast genome (GetOrganelle, ~2h)
- Assembly evaluation with Merqury
- Gene enrichment analysis (rrvgo)
- Synteny plot with a related genome
- Identify duplicated genes
