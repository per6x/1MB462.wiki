# Question Answers

This page collects the answers that were written across the wiki pages.

Source question list: `Project/questions_to_answer_grade5.md` in the local project folder.

## Grade 4 Questions

### Reads Quality Control

Source: [01 - Quality Control](01-Quality-Control)

**1. How is the quality of the data?**  
The Illumina DNA reads are good. The RNA-seq reads are also good enough and no sample looks like a clear outlier. Nanopore reads are noisier, but that is normal.

**2. What can cause FastQC fails? Can they cause problems later?**  
Fails can come from low quality, adapters, unusual GC content, uneven base content, or many duplicated reads. RNA-seq duplication is also common because highly expressed genes produce many reads.

### Reads Preprocessing

Source: [02 - Read Trimming](02-Read-Trimming)

**3. How many reads were discarded?**  
6,777 read pairs were fully dropped. In total, 249,696 individual reads were removed.

**4. How can this affect later analyses?**  
Very little data was lost, we should not loose any coverage. Now Pilon gets cleaner Illumina reads.

**5. How is the quality after trimming?**  
Still good. FastQC quality stayed in the green area.

**6. What quality threshold did you choose, and why?**  
We used `LEADING:3`, `TRAILING:3`, and `SLIDINGWINDOW:4:15`. These remove weak bases without removing too much data.

### Genome and Metagenome Assembly

Source: [03 - Genome Assembly](03-Genome-Assembly)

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

### Assembly Evaluation

Source: [04 - Assembly QC](04-Assembly-QC)

**13. How does your assembly compare with the reference?**  
It is much more fragmented. The paper had 14 pseudochromosomes and a contig N50 of 6.60 Mb. We have 85 contigs and an N50 of 0.90 Mb.

**14. Is your assembly better or worse than the public one?**  
Worse for completeness and continuity. That is expected because the public assembly used more data and Hi-C. But this does not execuse the high number of contigs and their size. I believe that this is because we used 'fancy' params for assembly - reducing asm coverage and downsampling in pilon.

### Annotation

Source: [07 - Gene Prediction](07-Gene-Prediction)

**15. What features are detected?**  
BRAKER predicts genes, transcripts, exons, introns, coding sequences, start codons, and stop codons.

Source: [08 - Functional Annotation](08-Functional-Annotation)

**16. How can you evaluate annotation quality?**  
Check how many proteins got names, GO terms, KEGG IDs, or COG categories. We can also check whether we see some expected biology, like heat-shock proteins.

Source: [07 - Gene Prediction](07-Gene-Prediction)

**17. How many features were detected?**  
The final result is 3,412 genes and 3,616 predicted proteins.

Source: [08 - Functional Annotation](08-Functional-Annotation)

**18. Why are some proteins hypothetical or unknown?**  
Many moss genes are not well studied. So not many of the proteins are only partial or not correctly predicted.

### Mapping

Source: [06 - RNA Mapping](06-RNA-Mapping)

**19. What percentage of reads map back to your contigs?**  
About 8.45-9.39% of RNA-seq read pairs mapped.

**20. What do read coverage differences mean?**  
Coverage depends on which genes are expressed. Highly expressed genes get more reads.

**21. Do you see big differences between replicates?**  
No. The alignment rates are similar across all six samples.

### Read Counting

Source: [10 - Read Counting](10-Read-Counting)

**22. What is the distribution of counts per gene? Are most genes expressed?**  
Most genes have low counts, while a smaller number have high counts. 713 genes had zero reads, and 2,425 genes had at least 10 total reads. Very low-count genes were filtered out before DESeq2.

### Expression Analyses

Source: [11 - Differential Expression Analysis](11-DE-Analysis)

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

## Grade 5 Extra Questions

### Assembly Evaluation With Merqury

Source: [04 - Assembly QC](04-Assembly-QC)

**28. What is a k-mer and why is it useful?**  
A k-mer is a short DNA word of length `k`. Merqury uses these words to check whether DNA words in the reads are also found in the assembly.

**29. What does the k-mer distribution look like?**  
Most chr3 read k-mers are supported by the assembly, but some remain read-only. That missing part explains why the corrected chr3 completeness is 84.80% rather than close to 100%.

**30. Why does Merqury use raw reads as ground truth?**  
The raw Illumina reads give us independent evidence. If Merqury used the assembly as the truth, assembly mistakes could be counted as correct. It would be like checking student's answer against his own answers - all correct.

**31. Why is choosing `k` important?**  
A small `k` gives many random matches. A large `k` is more specific, but it is more sensitive to sequencing errors and low coverage.

### Plotting Synteny With a Related Genome

Source: [09 - Synteny](09-Synteny)

**32. If two regions share many homologous genes but in different orders, are they syntenic?**  
Not really. Similar genes matter, but synteny also needs conserved order.

**33. Why is gene order important?**  
Gene order indicates shared evolutionary history. Sequence similarity alone can come from conserved genes.

**34. What does conserved synteny between distant organisms imply?**  
It suggests that the region was preserved through the evolution and probably contains important genes or structure.

**35. What syntenic blocks did we find?**  
The strongest result was between *C. purpureus* `CM026424.1` and our `contig_53_pilon`, with 291 syntenic gene pairs in 20 blocks.

[Back to Home](Home)
