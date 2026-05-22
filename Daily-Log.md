# Daily Log

Short record of the work.

The work moved from checking read quality, to building the chr3 assembly, to testing gene expression under heat stress.

## 2026-04-10

- Project plan written.
- Analysis folders and raw-data links prepared on UPPMAX.

## 2026-04-13 to 2026-04-14

- FastQC was run on Nanopore, Illumina DNA, and RNA-seq reads.
- Trimmomatic was run only on Illumina DNA reads.
- 98.84% of DNA read pairs survived trimming.
- FastQC after trimming still looked good.

## 2026-04-16 to 2026-04-17

- Flye assembly finished after using `--asm-coverage 40` to save time.
- Pilon polished the assembly using downsampled Illumina reads.
- QUAST, BUSCO, and Merqury were run.
- RepeatModeler and RepeatMasker were run.
- HISAT2 mapped the 6 RNA-seq samples.
- BRAKER predicted genes.

## 2026-04-17 to 2026-05-05

- eggNOG-mapper annotated predicted proteins.
- Synteny comparison with *C. purpureus* was completed.
- featureCounts made the gene count table.
- DESeq2 found 622 significant heat-response genes.
- Wiki pages were rewritten with final results.

[Back to Home](Home)
