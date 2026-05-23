# *Niphotrichum japonicum* chr3 genome analysis

This wiki explains a small version of Zhou et al. 2023. We assembled chromosome 3 of the moss *Niphotrichum japonicum*, predicted genes, annotated them, and tested which genes changed after heat stress.

We did not rebuild the full genome. We used one chromosome and 6 RNA-seq samples: 3 control and 3 heat-treated samples at 42 C for 12 h.

## Main Result

The pipeline worked, but the assembly is fragmented.

| Step | Key result |
|---|---|
| Assembly | 18.29 Mb in 85 contigs, N50 about 900 kb |
| Assembly QC | Gap-free, but much less complete than the published genome |
| Merqury | QV 23.84; 84.80% chr3 k-mer completeness |
| Repeats | 23.78% masked with a custom repeat library |
| Gene prediction | 3,412 genes and 3,616 proteins |
| Annotation | 1,798 proteins annotated by eggNOG |
| RNA mapping | 8.45-9.39% mapped, expected for chr3-only reference |
| DESeq2 | 622 significant heat-response genes |

The clearest biological signal was heat-shock response. Several chaperone genes went up in heat, including HSP70, HSP60, HSP20, HSP40/DnaJ, HSP10/GroES, and BAG6.

![DESeq2 volcano plot](figures/deseq2_volcano.png)

This volcano plot is the main summary of the expression result. The strongest heat-response genes are the ones that changed a lot and also had good statistical support.

## Wiki Pages

| Page | What it covers |
|---|---|
| [Project plan](Project-Plan) | Workflow and project scope |
| [Validation](Validation) | Comparison with Zhou et al. 2023 |
| [Question answers](Question-Answers) | All grade 4 and grade 5 question answers in one page |
| [01 Quality control](01-Quality-Control) | Raw read quality |
| [02 Read trimming](02-Read-Trimming) | Trimmomatic and after-trimming FastQC |
| [03 Genome assembly](03-Genome-Assembly) | Flye and Pilon |
| [04 Assembly QC](04-Assembly-QC) | QUAST, BUSCO, and Merqury |
| [05 Repeat masking](05-Repeat-Masking) | RepeatModeler and RepeatMasker |
| [06 RNA mapping](06-RNA-Mapping) | HISAT2 mapping |
| [07 Gene prediction](07-Gene-Prediction) | BRAKER gene prediction |
| [08 Functional annotation](08-Functional-Annotation) | eggNOG annotation |
| [09 Synteny](09-Synteny) | Comparison with *Ceratodon purpureus* |
| [10 Read counting](10-Read-Counting) | featureCounts |
| [11 DE analysis](11-DE-Analysis) | DESeq2 heat-stress genes |

## Source Paper

Zhou, W., Wu, J., Zhang, J. et al. 2023. **Chromosome-level genome assembly of *Niphotrichum japonicum* provides new insights into heat stress responses in mosses.** *Frontiers in Plant Science.* DOI: [10.3389/fpls.2023.1271357](https://doi.org/10.3389/fpls.2023.1271357)
