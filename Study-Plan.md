# Project Plan - Paper II (*Niphotrichum japonicum*)

**Course:** 1MB462 Genome Analysis, Uppsala University 2026
**Paper:** Zhou et al. 2023, *Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses*, Frontiers in Plant Science. DOI 10.3389/fpls.2023.1271357
**Target grade:** 4–5

## 1. Aim

The goal of this project is to reproduce a small version of the analysis in Zhou et al. 2023. We assemble and annotate the genome of the moss *Niphotrichum japonicum* and look at which genes are differentially expressed under heat stress.

Because of the time we have in the course, we do **not** work on the whole genome. We only assemble chromosome 3, and for the RNA-Seq we only use 6 samples (3 control and 3 heat-treated at 42 °C for 12 h) instead of all 15 samples across 5 time points. This keeps the project doable within the course deadlines while still covering every step of the pipeline.

We aim for grade 4–5, so on top of the basic pipeline we do two extra analyses (Merqury for k-mer–based assembly quality, and a synteny comparison against *Ceratodon purpureus*) and answer the grade 4 and grade 5 questions in Studium.

## 2. Analyses and software

Each row is a tool we run, what data goes in, and what we get out.

| # | Tool | Input | Output |
|---|---|---|---|
| 1 | FastQC | raw chr3 Nanopore, chr3 Illumina, and 6 RNA-Seq FASTQ | HTML quality reports (per-base quality, adapter content, GC%, duplication) |
| 2 | Trimmomatic | raw chr3 Illumina R1/R2 FASTQ | trimmed paired Illumina FASTQ (we re-run FastQC on it to confirm) |
| 3 | Flye | chr3 Nanopore FASTQ | draft chr3 assembly (FASTA) + assembly graph + contig info file |
| 4 | BWA-MEM + Pilon | draft chr3 assembly + trimmed chr3 Illumina | sorted DNA BAM (from BWA) + polished chr3 assembly FASTA (from Pilon) |
| 5 | QUAST + BUSCO | polished chr3 assembly | QUAST report (size, N, N50, largest contig) + BUSCO completeness (Viridiplantae odb10) |
| 6 | RepeatMasker (`--softmask`) | polished chr3 assembly | softmasked chr3 FASTA (repeats in lowercase) |
| 7 | BRAKER3 (in `braker3.sif`) | softmasked chr3 assembly | GFF3 of predicted genes + predicted protein FASTA |
| 8 | eggNOG-mapper | BRAKER3 predicted proteins | TSV with GO terms, KEGG pathways, COG categories, gene names |
| 9 | hisat2 | 6 RNA-Seq FASTQ + hisat2 index built from softmasked chr3 | 6 sorted, indexed BAM files |
| 10 | featureCounts | 6 sorted RNA BAMs + BRAKER3 GFF3 | `counts.tsv` (rows = genes, columns = samples) |
| 11 | DESeq2 (R) | `counts.tsv` + sample sheet (Control / Heat_12h) | DEG table (log2FC + padj) + PCA, MA, volcano, heatmap |

Note on trimming: only the chr3 Illumina DNA reads are trimmed (step 2). The RNA-Seq reads are already trimmed so we skip them. The Nanopore reads are used untrimmed because the paper did not expressly mention tools like Filtlong or NanoFilt, and those are not yet installed on the cluster.

### Extras for grade 5

| Tool | Input | Output |
|---|---|---|
| Merqury | meryl k-mer DB built from trimmed chr3 Illumina reads + polished chr3 assembly | QV score + chr3 completeness % + spectra-cn plot |
| Synteny (jcvi / MCscan) | our BRAKER3 GFF3 + protein FASTA, plus *C. purpureus* GFF + protein FASTA from `Ceratodon_purpureus/` | dotplot + bar chart of syntenic blocks between our chr3 and *C. purpureus* |

The final Merqury run uses chr3 Illumina reads because the assembly is chr3-only. The earlier whole-genome-read Merqury run is kept as a wrong attempt: it gave a misleading 9.05% completeness because a chr3 assembly cannot contain most whole-genome k-mers.

The slowest steps are probably the Flye assembly and BRAKER3, but since we only work on one chromosome both should finish in a couple of hours. If something breaks we have the buffer days around the compulsory sessions to re-run.

## 3. Time frame and checkpoints

Following the course schedule (Appendix III), our deadlines are:

| Date | What should be done |
|---|---|
| 10/4 | Project plan finished (this document) |
| 15/4 | Start running Flye assembly |
| 16/4 | **Compulsory Genome Assembly** - draft assembly ready, start polishing |
| 21/4 | Polished assembly + QUAST/BUSCO done + Merqury extra done |
| 24/4 | Repeat masking done |
| 28/4 | **Compulsory Annotation** - BRAKER3 and eggNOG-mapper finished |
| 5/5 | Annotation wrapped up, synteny extra done |
| 8/5 | No specific Eukaryotes task in Appendix III (this day is "RNA trimming" only on the Prokaryotes track, and our RNA reads are already trimmed). Use the day for FastQC on the transcriptome reads and preparing the hisat2 mapping. |
| 11/5 | **Compulsory RNA mapping** - hisat2 done, start read counting |
| 13/5 | featureCounts done, start DESeq2 |
| 19/5 | **Compulsory DE analysis** - DEGs identified, plots made |
| 22/5 | GitHub wiki finalized, slides started |
| 25/5 | Slides uploaded to Studium by 12:00 |
| 26/5 | **Presentation** (10 min + 5 min questions) |

<!--All analyses should be finished by around mid-May so we have time to write everything up in the wiki and prepare the presentation without rushing. If a step fails we use the days between compulsory sessions to redo it.-->

## 4. Data and storage

The data is on UPPMAX under `/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/`. We access it with softlinks - we never copy raw data.

What we have:

- **Chromosome 3 subset for assembly:** Nanopore long reads, Illumina short reads (for polishing), Hi-C reads, and pre-built nanopore k-mer tables.
- **RNA-Seq reads:** 3 Control samples and 3 Heat_42°C_12h samples, paired-end Illumina.
- **Reference genome of *Ceratodon purpureus*** (FASTA + GFF + proteins) for the synteny extra.
- **BRAKER3 Singularity image** (`braker3.sif`) already provided.
- **Whole-genome Illumina reads** (CRR809859) in `reads/whole_genome_data/` - available for analyses that truly need genome-wide raw reads. They were tested for Merqury first, but that was the wrong scope for chr3 completeness, so the final Merqury run uses chr3 Illumina reads.

For storage we follow the course rules:

- Raw data stays in the course project directory, we only softlink to it.
- Our home directory has a 32 GB limit so we only keep small things there (scripts, logs, git repo).
- Everything else - Flye output, BAM files, BRAKER3 output, etc. - goes into `/proj/uppmax2026-1-61/nobackup/work/$USER/`.
- We pipe BWA → samtools sort so we never write a big intermediate SAM file.
- We check `uquota` after big steps to make sure we're not filling the home directory.

Since we only work on one chromosome, the intermediate files are much smaller than a full-genome project.

## 5. Data organization

On UPPMAX the workspace is organized as one folder per analysis step:

```
/home/per6x/1MB462
├── data/raw_data -> .../2_Zhou_2023/   (softlink)
└── analyses/
    ├── 01_fastqc_raw/
    ├── 02_trimming/
    ├── 03_fastqc_trimmed/
    ├── 04_flye/
    ├── 05_pilon/
    ├── 06_quast_busco/
    ├── 07_merqury/
    ├── 08_repeatmasker/
    ├── 09_braker3/
    ├── 10_eggnog/
    ├── 11_synteny/
    ├── 12_hisat2/
    ├── 13_featurecounts/
    └── 14_deseq2/
```

Each folder keeps the script that produced its output, the SLURM log files, and the results. The same numbering is used for the `code/` folder in the GitHub repo so every script points to where it runs.

The GitHub repo has `code/` for the SLURM and R scripts, `results/figures/` for the figures we'll use in the wiki and presentation, and the wiki itself serves as the project report. We also keep a `notes.md` where we draft answers to the grade 4 and grade 5 questions as we go, so we don't have to write everything at the end.
