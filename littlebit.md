***LittleBit: language models below one bit per weight***

[Back to the portfolio](/)

This is a reproduction of the LittleBit method from Samsung Labs on Qwen3 models, on one
24 GB GPU at home. The method factorizes each weight matrix, makes the factors binary, and
trains the result with distillation from the full-precision model.

I wanted to know one thing: how far can a compressed small model go on narrow domain work?

### Results

Perplexity, lower is better.

| Model, data | Full precision | 1.0 bit | 0.5 bit | 0.3 bit |
|---|---|---|---|---|
| Qwen3-0.6B, wikitext2 | 20.9 | 152 | 283 | 340 |
| Qwen3-1.7B, wikitext2 | 16.7 | 53 (48.4 with the full recipe) | 188.9 | 284.5 |
| Qwen3-1.7B, utility construction specs | 5.71 | 7.26 | 38.7 | 75.8 |

<img src="images/littlebit_perplexity.png?raw=true" alt="Bar chart: perplexity of Qwen3-1.7B at full precision, 1.0 bit, 0.5 bit, and 0.3 bit, for general text and for a narrow domain."/>

### What I found

- **General text:** at 1.7B parameters and below, a 1-bit model stays far from full precision
  (about 2.9 times the perplexity).
- **Narrow domain:** on a corpus of utility construction specifications, the 1-bit model is
  only 1.27 times full precision. Distillation on domain text is the main factor.
- **The cost:** the domain model forgets general English. Its wikitext2 perplexity rises to 274.6.
- **Size helps:** a larger model compresses better at each bit level.
- **Memory limits on 24 GB:** Qwen3-0.6B trains with AdamW. Qwen3-1.7B needs Adafactor.

### Next

Qwen3-8B does not fit on a 24 GB card. A first check on a 128 GB unified-memory machine shows
that the full method fits (peak GPU memory 99.0 GB), at an estimated 12.5 hours for one run.
The full run is the next experiment.
