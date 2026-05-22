# 06 - RNA Mapping

RNA mapping places RNA-seq reads onto the chr3 assembly.

This tells us which predicted genes have RNA evidence.

This tells us which of the predicted genes are actually being used by the organisms.

Results are in `analyses/12_hisat2/`.

## Method

Tool: HISAT2.

Input:

- 3 control RNA-seq samples
- 3 heat-treated samples at 42 C for 12 h
- softmasked chr3 assembly

## Result

| Sample | Read pairs | Overall alignment |
|---|---:|---:|
| Control 1 | 21,684,383 | 9.39% |
| Control 2 | 21,983,448 | 8.45% |
| Control 3 | 22,921,737 | 8.55% |
| Heat 1 | 22,254,075 | 8.85% |
| Heat 2 | 21,629,229 | 8.71% |
| Heat 3 | 22,229,513 | 9.39% |

![HISAT2 alignment rates](figures/hisat2_alignment_rates.png)

The bars are close to each other, so no sample stands out as much worse than the others.

## Interpretation

The mapping rate is low, but that is expected. The RNA-seq reads come from the whole transcriptome, while our assembly is only chr 3.

The important point is that all samples have similar mapping rates. That means that we dont have any bad samples or sample specific mapping problems.

## Questions

**19. What percentage of reads map back to your contigs?**  
About 8.45-9.39% of RNA-seq read pairs mapped.

**20. What do read coverage differences mean?**  
Coverage depends on which genes are expressed. Highly expressed genes get more reads.

**21. Do you see big differences between replicates?**  
No. The alignment rates are similar across all six samples.

## Take-home Message

Low mapping is expected because this is a chr3-only against full genome.

[Back to Home](Home)
