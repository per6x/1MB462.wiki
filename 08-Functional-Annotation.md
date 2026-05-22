# 08 - Functional Annotation

Functional annotation tries to explain what predicted proteins might do.

Without this step, DESeq2 would only give gene IDs.

Results are in `analyses/10_eggnog/`.

## Method

Tool: eggNOG-mapper with DIAMOND.

Input: 3,616 predicted proteins from BRAKER.

## Result

| Metric | Value |
|---|---:|
| Proteins tested | 3,616 |
| Proteins annotated | 1,798 |
| Annotation rate | 49.7% |
| Proteins with gene name | 152 |
| Proteins with GO terms | 865 |
| Proteins with KEGG KO | 947 |

![Top eggNOG COG categories](figures/eggnog_cog_top.png)

The plot shows the most common functional groups among annotated proteins.

The biggest category was `S` - unknown function. That is common for non-model organisms, which this moss is.

The `O` category includes chaperones and protein-folding genes, which matter for heat stress response.

## Questions

**16. How can you evaluate annotation quality?**  
Check how many proteins got names, GO terms, KEGG IDs, or COG categories. We can also check whether we see some expected biology, like heat-shock proteins.

**18. Why are some proteins hypothetical or unknown?**  
Many moss genes are not well studied. So not many of the proteins are only partial or not correctly predicted.

## Take-home Message

About half of the predicted proteins got an annotation. This is enough to interpret many DESeq2 hits. We got lower number of predicted proteins than the paper because the paper used several annotation databases.

[Back to Home](Home)
