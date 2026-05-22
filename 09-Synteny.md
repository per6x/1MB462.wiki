# 09 - Synteny

Synteny asks whether genes occur in a similar order in another genome.

We compared our *N. japonicum* chr3 assembly with provided *Ceratodon purpureus*.

Results are in `analyses/11_synteny/` and `analyses/11_synteny_mcscanx/`.

## Method

We used two approaches:

| Tool | What it compares |
|---|---|
| MUMmer | DNA sequence similarity |
| MCScanX | Conserved order of similar genes |

MCScanX is especially useful because synteny is about gene order, not just sequence similarity.

## MUMmer Result

| Metric | Value |
|---|---:|
| Filtered alignments | 2,616 |
| Total aligned sequence | 1,225,483 bp |
| Weighted average identity | 86.53% |
| Main matching *C. purpureus* scaffold | CM026424.1 |
| Share of aligned sequence on CM026424.1 | 85.8% |

![Focused synteny plot](figures/synteny_main_scaffold_focused.png)

Most aligned sequence matched one *C. purpureus* scaffold, `CM026424.1`.

In this plot, the matches show DNA pieces that are similar between the two moss genomes. The result suggests our chr3 contigs mostly match one main region in the other moss genome, but because our assembly is highly fragmented it is hard to tell.

## MCScanX Result

| Metric | Value |
|---|---:|
| *N. japonicum* proteins | 3,616 |
| *C. purpureus* proteins | 40,806 |
| Inter-species BLASTP hits | 11,113 |
| MCScanX collinear alignments | 81 |
| Strongest pair | CM026424.1 vs contig_53_pilon |
| Syntenic gene pairs in strongest pair | 291 |
| Blocks in strongest pair | 20 |

![MCScanX gene-level synteny dotplot](figures/mcscanx_dotplot_labeled.png)

Each dot is a syntenic gene pair. Short diagonal groups mean genes are in a similar order in both moss genomes.

The pattern is local and fragmented, not one perfect diagonal. That is expected because our assembly has many contigs.

## Grade 5 Questions

**If two regions share many homologous genes but in different orders, are they syntenic?**  
Not really. Similar genes matter, but synteny also needs conserved order.

**Why is gene order important?**  
Gene order indicates shared evolutionary history. Sequence similarity alone can come from conserved genes.

**What does conserved synteny between distant organisms imply?**  
It suggests that the region was preserved through the evolution and probably contains important genes or structure.

**What syntenic blocks did we find?**  
The strongest result was between *C. purpureus* `CM026424.1` and our `contig_53_pilon`, with 291 syntenic gene pairs in 20 blocks.

## Take-home Message

Our chr3 assembly shows real synteny with *C. purpureus*, especially on scaffold `CM026424.1`. The signal is fragmented, which follows our assembly quality.

[Back to Home](Home)
