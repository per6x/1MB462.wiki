# 10 - Read Counting

Read counting turns mapped RNA-seq reads into counts per gene.

DESeq2 uses these counts to test which genes change under heat stress.

Results are in `analyses/13_featurecounts/`.

## Method

Tool: featureCounts.

Input:

- 6 HISAT2 BAM files
- BRAKER gene annotation with 3,412 genes

## Result

| Sample | Assigned read pairs |
|---|---:|
| Control 1 | 1,769,175 |
| Control 2 | 1,586,270 |
| Control 3 | 1,669,660 |
| Heat 1 | 1,630,578 |
| Heat 2 | 1,595,434 |
| Heat 3 | 1,776,394 |

![featureCounts assignment summary](figures/featurecounts_assignment.png)

Most unassigned reads were unmapped. This is expected because the RNA-seq data comes from the whole transcriptome, while the reference is only chr3.

So the low assigned fraction mainly comes from the small reference, not from one bad sample.

![Read count distribution](figures/read_count_distribution.png)

The histogram shows that many genes have low counts, while a smaller group has clear expression. There were 2,425 genes with at least 10 total reads across all samples; these are the genes that were useful for DESeq2 after filtering.

## Question

**22. What is the distribution of counts per gene? Are most genes expressed?**  
Most genes have low counts, while a smaller number have high counts. 713 genes had zero reads, and 2,425 genes had at least 10 total reads. Very low-count genes were filtered out before DESeq2.

## Take-home Message

The assigned counts are similar across samples.

[Back to Home](Home)
