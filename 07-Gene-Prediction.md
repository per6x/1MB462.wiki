# 07 - Gene Prediction

Gene prediction finds likely protein-coding genes in our assembly.

Results are in `analyses/09_braker3/`.

## Method

Tool: BRAKER3.

Input:

- softmasked chr3 assembly
- *Ceratodon purpureus* proteins as evidence

BRAKER was run in protein-only mode, so the predictions depend strongly on protein evidence and assembly quality.

## Result

| Metric | Value |
|---|---:|
| Predicted genes | 3,412 |
| Predicted proteins | 3,616 |
| Genes with more than one isoform | 204 |

![Gene prediction comparison](figures/gene_prediction_comparison.png)

The figure compares our gene count with simple expectations from the paper. Our value is higher than expected for one chromosome.

## Interpretation

The gene count is probably too high.

Zhou et al. reported 26,898 genes in the whole genome. If genes were spread evenly across the 14 pseudochromosomes in the paper, the average would be about 1,921 genes per chromosome. If we scale relative to assembly size, our 18.29 Mb chr3 assembly would be about 2,568 genes. BRAKER predicted 3,412, so our gene count still looks high.

Likely reasons for this are:

- the assembly is fragmented
- some regions may be duplicated across contigs

## Questions

**15. What features are detected?**  
BRAKER predicts genes, transcripts, exons, introns, coding sequences, start codons, and stop codons.

**17. How many features were detected?**  
The final result is 3,412 genes and 3,616 predicted proteins.

[Back to Home](Home)
