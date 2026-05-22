# 03 - Genome Assembly

Genome assembly means joining many sequencing reads into longer DNA sequences (contigs).

The best result for chromosome 3 would be one long sequence. We got 85 contigs, which is a lot for one chromosome. So the assembly worked, but it is fragmented.

## Method

| Step | Tool | Simple purpose |
|---|---|---|
| Assembly | Flye | Use long Nanopore reads to build contigs |
| Polishing | Pilon | Use accurate Illumina reads to fix small errors |

Flye used `--asm-coverage 40`. This was mainly a practical choice to save time and make the run finish, not a fully optimized assembly setting.

Pilon used downsampled Illumina reads to save memory and time.

## Flye Result

| Metric | Value |
|---|---:|
| Total length | 18,272,480 bp |
| Contigs | 85 |
| Largest contig | 3,788,737 bp |
| N50 | 898,240 bp |
| Mean coverage | 538x |

![Contig size pattern](figures/assembly_qc/contig_size_bins.png)

Most contigs are much smaller than 1 Mb. Indicating that the assembly is fragmented.

The plot shows that we have a few large contigs, but many small ones. A better chromosome assembly would have fewer and longer contigs.

## Pilon Result

| Metric | Value |
|---|---:|
| Polished total length | 18,290,188 bp |
| Contigs after polishing | 85 |
| Largest contig | 3,796,044 bp |
| N50 | 899,947 bp |
| Single-base errors corrected | 107,771 |
| Small insertions corrected | 54,471 |
| Small deletions corrected | 25,041 |

Pilon fixed many small errors, which is expected because Nanopore reads are long but error-prone. Pilon did not join contigs.

So polishing improved the base accuracy, but it did not fix the main problem of fragmentation.

## Questions

**7. What information comes from assembler reports?**  
Flye gives assembly size, contig number, N50, largest contig, and coverage. These show how continuous and well-supported the assembly is.

**8. What intermediate steps are useful?**  
Useful outputs came from the Flye log, `assembly_info.txt`, BWA-MEM2 mapping, Pilon log, and QUAST.

**9. How many contigs did you expect and get?**  
Ideally one contig for chromosome 3. We expected more because we did not use Hi-C and used time-saving settings. We got 85 contigs.

**10. Would different assemblers give the same result?**  
No. Assemblers handle repeats, read errors, and overlaps differently.

**11. What are k-mers?**  
A k-mer is a DNA word of length `k`. Small k-mers are easier to match but less specific. Large k-mers are more specific but more sensitive to errors.

**12. What does read correction do?**  
It fixes sequencing mistakes before or during assembly. We did not run a separate correction tool before running Flye; Pilon polished the assembly afterwards.

## Take-home Message

The assembly is usable for the course pipeline, but it is not chromosome-level. The main limitation is fragmentation: 85 contigs is a lot for one chromosome.

[Back to Home](Home)
