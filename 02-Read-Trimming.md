# 02 - Read Trimming

Trimming removes bad read ends, adapter sequence, and reads that become too short.

We only trimmed the Illumina DNA reads. Nanopore reads were not trimmed with Trimmomatic, and RNA-seq reads were already good quality so we decided not to trim them.

Results are in `analyses/02_trimming/` and `analyses/03_fastqc_trimmed/`.

## Settings

```text
ILLUMINACLIP:TruSeq3-PE-2.fa:2:30:10
LEADING:3 TRAILING:3
SLIDINGWINDOW:4:15
MINLEN:36
```

These settings are 'gentle'. That was suitable because the reads were already good.

## Result

| Outcome | Read pairs | Percent |
|---|---:|---:|
| Input | 20,979,851 | 100.00% |
| Both reads kept | 20,736,932 | 98.84% |
| Only forward kept | 148,104 | 0.71% |
| Only reverse kept | 88,038 | 0.42% |
| Both dropped | 6,777 | 0.03% |

At the single-read level, 249,696 reads were removed. That is about 0.60% of all reads.

This means trimming was not really harsh and almost all read pairs were still kept.

## Before and After

The quality stayed good after trimming.

| Before trimming | After trimming |
|---|---|
| ![Raw R1 quality](figures/fastqc/raw_R1_per_base_quality.png) | ![Trimmed R1 quality](figures/fastqc/trimmed_R1_per_base_quality.png) |

The shortest kept reads changed from 30 bp to 36 bp because of `MINLEN:36`.

| Before trimming | After trimming |
|---|---|
| ![Raw R1 length](figures/fastqc/raw_R1_sequence_length.png) | ![Trimmed R1 length](figures/fastqc/trimmed_R1_sequence_length.png) |

The length plot changed because very short reads were removed. 

## Questions

**3. How many reads were discarded?**  
6,777 read pairs were fully dropped. In total, 249,696 individual reads were removed.

**4. How can this affect later analyses?**  
Very little data was lost, we should not loose any coverage. Now Pilon gets cleaner Illumina reads.

**5. How is the quality after trimming?**  
Still good. FastQC quality stayed in the green area.

**6. What quality threshold did you choose, and why?**  
We used `LEADING:3`, `TRAILING:3`, and `SLIDINGWINDOW:4:15`. These remove weak bases without removing too much data.

## Take-home Message

Trimming removed only a tiny part of the Illumina DNA data. The reads were good before trimming and still good after trimming.

[Back to Home](Home)
