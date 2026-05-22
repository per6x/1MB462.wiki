# 11 - Differential Expression Analysis

Differential expression asks which genes have different RNA levels in control and heat-treated samples.

Results are in `analyses/14_deseq2/`.

## Method

Tool: DESeq2.

Comparison:

- 3 control samples
- 3 heat-treated samples at 42 C for 12 h

Significant genes:

- adjusted p-value below 0.05
- absolute log2 fold change above 1

## Result

| Metric | Value |
|---|---:|
| Genes tested after filtering | 2,425 |
| Significant genes | 622 |
| Higher in heat | 290 |
| Lower in heat | 332 |
| Significant genes with eggNOG hit | 428 |

![DEG counts](figures/deseq2_deg_counts.png)

This plot shows that the number of genes going down in heat was slightly higher than the number going up.

![DESeq2 PCA plot](figures/deseq2_pca.png)

The PCA plot shows that the heat-treated samples cluster away from the control samples. This means the treatment signal is clear across the RNA-seq samples.

![DESeq2 volcano plot](figures/deseq2_volcano.png)

In the volcano plot, genes farther from the middle changed more between control and heat. Genes higher up have stronger statistical support. Selected strong genes are labeled with readable gene names.

![DESeq2 heatmap](figures/deseq2_heatmap.png)

The heatmap shows 35 top significant genes. Red means higher expression than that gene's average. Blue means lower expression than that gene's average.

The heat samples group together and the control samples group together. This supports our theory that heat treatment changed gene expression.

## Interesting Genes

Several heat-shock/chaperone genes were higher in heat.

| Readable gene label | log2FC | Direction |
|---|---:|---|
| HSP70 family | 4.34 | Higher in heat |
| BAG6 chaperone regulator | 3.62 | Higher in heat |
| HSP60 / chaperonin | 3.58 | Higher in heat |
| Small heat-shock protein HSP20 | 2.79 | Higher in heat |
| GroES / HSP10 | 2.21 | Higher in heat |
| DnaJ / HSP40-like chaperone | 1.44 | Higher in heat |

This is expected. Heat stress can cause proteins to unfold or misfold, and chaperones help protect them.

## Questions

**23. Why might our results differ from the paper?**  
We used only chr3 and one heat time point. The paper used the full genome and more samples/time points.

**24. How do samples cluster?**  
The heat samples group together and the control samples group together. This means the treatment signal is clear.

**25. How did you sort DE results?**  
By adjusted p-value and log2 fold change, because this highlights genes that are both statistically strong and biologically large.

**26. Do we need normalization?**  
Yes. DESeq2 normalizes for library size, so samples can be compared.

**27. How could statistical power increase?**  
More biological replicates, more time points, and the full genome.

## Take-home Message

The main biological result is clear: chromosome 3 shows a heat-shock response, especially through chaperone genes.

[Back to Home](Home)
