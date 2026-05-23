# 04 - Assembly QC

Assembly QC checks if the assembly is long, continuous, complete, and supported by reads.

Results are in `analyses/06_quast_busco/` and `analyses/07_merqury/`.

## QUAST

QUAST gives basic assembly statistics.

| Metric | Value | Meaning |
|---|---:|---|
| Contigs | 85 | A lot for one chromosome |
| Total length | 18,290,188 bp | About 18.29 Mb |
| Largest contig | 3,796,044 bp | Longest piece is 3.8 Mb |
| N50 | 899,947 bp | Half the assembly is in contigs this size or larger |
| GC content | 42.17% | Close to the paper's 41.86% |
| Ns per 100 kbp | 0.00 | No gap characters |

![QUAST Nx plot](figures/assembly_qc/quast_nx_plot.png)

The assembly has no gaps, but it is fragmented.

In the Nx plot, the line drops as smaller contigs are added. A stronger assembly would keep the line high for longer.

## Comparison With the Paper

| Metric | Zhou et al. | Our chr3 |
|---|---:|---:|
| Assembly size | 191.61 Mb | 18.29 Mb |
| Contig N50 | 6.60 Mb | 0.90 Mb |
| Scaffold N50 | 14.23 Mb | Not scaffolded |
| BUSCO complete | about 97% | 10.1% |

![Comparison with Zhou et al.](figures/assembly_qc/paper_comparison.png)

The paper is much better because it used the whole genome and Hi-C scaffolding. We only assembled chromosome 3.

This comparison is useful, but it is not fully fair because of the scope of our project (only chr3).

## BUSCO

BUSCO searches for plant genes that should usually be present in a full genome.

| Category | Count | Percent |
|---|---:|---:|
| Complete single-copy | 36 | 8.5% |
| Complete duplicated | 7 | 1.6% |
| Complete total | 43 | 10.1% |
| Fragmented | 1 | 0.2% |
| Missing | 381 | 89.6% |

![BUSCO summary](figures/assembly_qc/busco_summary.png)

BUSCO is low because this is only chromosome 3, not the whole plant genome.

Most BUSCO genes are marked missing because they are probably on other chromosomes, not because chr3 assembly is bad.

In our case the BUSCO results are not super informative, they can only give us a rough idea of the quality of our assembly.

## Merqury

Merqury compares k-mers from Illumina reads with k-mers in the assembly. The main analysis now uses the corrected chr3-only run: trimmed chr3 Illumina reads against the Pilon-polished chr3 assembly.

| Metric | Value |
|---|---:|
| Assembly-only k-mers | 1,523,620 |
| QV | 23.84 |
| Estimated error rate | 0.00413 |
| Chr3 k-mer completeness | 84.80% |

![Merqury k-mer spectrum](figures/assembly_qc/merqury_spectra_cn_log.png)

A k-mer is a short DNA word. For example, if `k = 3`, the sequence `ATGCA` has the k-mers `ATG`, `TGC`, and `GCA`. Merqury counts these short words in the Illumina reads and in the assembly, then checks how well they match.

In the plot, the x-axis shows how many times a k-mer appears in the chr3 read data. The y-axis shows how many k-mers have that count. The gray area shows k-mers found in the reads but not in our assembly. The colored parts show k-mers that are also found in the assembly.

The 84.80% completeness is the meaningful value for this project because both the read database and the assembly represent chr3. It means that most chr3 read k-mers are recovered in the assembly, while about 15% are missing.

The QV value is 23.84. The estimated error rate is 0.00413, so about 4 bases in every 1000 may be wrong according to this k-mer estimate.

### Wrong first Merqury attempt

The first Merqury attempt used the whole-genome Illumina reads against a chr3-only assembly (`analyses/07_merqury/results/`). That run gave QV 24.78 and 9.05% completeness. The QV was still usable as a rough accuracy estimate, but the completeness value was the wrong scope: a chr3 assembly cannot contain most whole-genome k-mers. I kept the old run as the wrong/initial attempt and use `analyses/07_merqury/results_chr3/` as the main Merqury result.

## Grade 5 Merqury Questions

**28. What is a k-mer and why is it useful?**  
A k-mer is a short DNA word of length `k`. Merqury uses these words to check whether DNA words in the reads are also found in the assembly.

**29. What does the k-mer distribution look like?**  
Most chr3 read k-mers are supported by the assembly, but there is still a read-only part. That missing part explains why chr3 k-mer completeness is 84.80% rather than close to 100%.

**30. Why does Merqury use raw reads as ground truth?**  
The raw Illumina reads give us independent evidence. If Merqury used the assembly as the truth, assembly mistakes could be counted as correct. It would be like checking student's answer against his own answers - all correct.

**31. Why is choosing `k` important?**  
A small `k` gives many random matches. A large `k` is more specific, but it is more sensitive to sequencing errors and low coverage.

## Questions

**13. How does your assembly compare with the reference?**  
It is much more fragmented. The paper had 14 pseudochromosomes and a contig N50 of 6.60 Mb. We have 85 contigs and an N50 of 0.90 Mb.

**14. Is your assembly better or worse than the public one?**  
Worse for completeness and continuity. That is expected because the public assembly used more data and Hi-C. But this does not execuse the high number of contigs and their size. I believe that this is because we used 'fancy' params for assembly - reducing asm coverage and downsampling in pilon.

## Take-home Message

The assembly is 'ok' for this course project, but it is not as high-quality as we wish it was.

[Back to Home](Home)
