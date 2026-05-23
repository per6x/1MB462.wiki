# Validation

This page compares our chr3-only project with Zhou et al. 2023.

The paper studied the whole genome, so many differences are expected.

## Assembly

| Metric | Zhou et al. | Our project | Simple interpretation |
|---|---:|---:|---|
| Assembly size | 191.61 Mb | 18.29 Mb | We assembled only chr3 |
| Contig/scaffold structure | 14 pseudochromosomes | 85 contigs | The paper used Hi-C; we did not |
| Contig N50 | 6.60 Mb | 0.90 Mb | Our assembly is more fragmented |
| BUSCO complete | about 97% | 10.1% | BUSCO expects a whole genome |
| Merqury QV | not reported | 23.84 | Corrected chr3-read Merqury run |
| Merqury chr3 k-mer completeness | not reported | 84.80% | Old whole-genome-read run was the wrong scope and gave 9.05% |

![Assembly comparison](figures/assembly_qc/paper_comparison.png)

The figure shows that our assembly is much smaller and more fragmented. This is expected because we worked on chr3 only.

## Repeats

| Metric | Zhou et al. | Our chr3 |
|---|---:|---:|
| Total repeats | 34.74% | 23.78% |
| Transposable elements | 32.34% | 22.88% |

Our repeat value is lower mainly because the custom repeat library was built from chr3 only.

## Genes and Annotation

| Metric | Zhou et al. | Our chr3 |
|---|---:|---:|
| Predicted genes | 26,898 | 3,412 |
| Annotation rate | 82.27% | 49.7% |

Our gene count is probably too high because the assembly is fragmented and BRAKER used protein-only evidence. Our annotation rate is lower because we used eggNOG-mapper only.

![Top eggNOG COG categories](figures/eggnog_cog_top.png)

The annotation plot shows that many proteins still have unknown or broad functions, so not every predicted gene can be explained clearly.

## Differential Expression

| Metric | Zhou et al. | Our chr3 |
|---|---:|---:|
| Total DEGs | 10,070 across all treatments | 622 at 42 C / 12 h |
| Upregulated HSP genes | 40 | 6 clear chaperone/HSP genes |

![DESeq2 volcano plot](figures/deseq2_volcano.png)

The scale is smaller, but the same main biological idea appears: heat treatment activates chaperone and stress-response genes.

## Take-home Message

Our project does not reproduce the paper at full quality. It is smaller and more fragmented.

But the results are internally consistent, and the RNA-seq analysis still recovers the expected heat-shock signal.

[Back to Home](Home)
