# Project Plan

The aim was to repeat the main ideas of Zhou et al. 2023 on a smaller dataset.

Instead of the full moss genome, we worked only on chromosome 3. For RNA-seq, we used 3 control samples and 3 heat-treated samples at 42 C for 12 h.

## Workflow

| Step | Tool | Main purpose |
|---|---|---|
| Read QC | FastQC | Check raw read quality |
| Read trimming | Trimmomatic | Clean Illumina DNA reads |
| Assembly | Flye | Build contigs from Nanopore reads |
| Polishing | Pilon | Fix small errors with Illumina reads |
| Assembly QC | QUAST, BUSCO, Merqury | Check assembly size, completeness, and k-mer support |
| Repeat masking | RepeatModeler, RepeatMasker | Mark repeated DNA before gene prediction |
| Gene prediction | BRAKER | Predict protein-coding genes |
| Annotation | eggNOG-mapper | Add possible gene functions |
| Synteny | MUMmer, MCScanX | Compare with *Ceratodon purpureus* |
| RNA mapping | HISAT2 | Map RNA-seq reads to chr3 |
| Read counting | featureCounts | Count reads per gene |
| DE analysis | DESeq2 | Find heat-response genes |

The order matters because each step uses output from the previous step. For example, DESeq2 needs the count table, and the count table needs mapped RNA-seq reads.

## Scope Choices

These choices made the project realistic for the course:

- We assembled only chromosome 3.
- We did not use Hi-C, so the assembly stayed as contigs.
- RNA-seq used one heat condition, not all time points from the paper.
- Annotation used eggNOG-mapper only.
- Merqury and synteny were the two grade 5 extra analyses.

These choices explain most differences between our results and the paper.

[Back to Home](Home)
