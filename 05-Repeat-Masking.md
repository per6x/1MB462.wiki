# 05 - Repeat Masking

Repeat masking marks repeated DNA. This is important because gene predictors can mistake repeats for real genes.

Results are in `analyses/08_repeatmasker/`.

## Method

1. RepeatModeler built a custom repeat library from our chr3 assembly.
2. RepeatMasker used that library to softmask repeats.
3. We also ran RepeatMasker with the default Viridiplantae/Dfam library for comparison.

## Result

RepeatModeler found 176 repeat families. Most were unknown, which is common for non-model organisms.

![Repeat masking comparison](figures/repeat_masking_comparison.png)

| Library | Total masked | Interspersed repeats | Simple repeats |
|---|---:|---:|---:|
| Custom chr3 library | 23.78% | 22.88% | 0.89% |
| Default library | 1.09% | 0.00% | 1.09% |

The custom library found about 22 times more masked DNA than the default library.

The plot shows the same pattern visually: the custom library detects many more repeats, especially interspersed repeats.

## Interpretation

The custom repeat library worked much better because it was built from this moss assembly.

Our repeat value, 23.78%, is lower than the paper's whole-genome value, 34.74%. This makes sense because we only used chr3, so repeats found on other chromosomes may be missing.

## Take-home Message

Using a custom repeat library was important. The masked assembly was then ready for gene prediction.

[Back to Home](Home)
