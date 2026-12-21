---
layout: page
title: "Streaming Weighted Variance: From Raw Sums to a Stable Merge"
permalink: /streaming-weighted-variance-en/
lang: en
---

[中文版](/streaming-weighted-variance-zh/)

Data arrives in batches, and old samples cannot be retained. How can we compute the combined weighted population variance using only batch statistics? Work with one feature at a time; each column follows the same derivation.

### 1. Raw sums merge cleanly, but can lose precision

Let $$W=\sum_i w_i>0$$ and let $$\mu=\sum_i w_i x_i/W$$ be the weighted mean. Expanding the definition gives

$$
\mathrm{Var}=\frac{\sum_i w_i(x_i-\mu)^2}{W}
=\frac{\sum_i w_i x_i^2}{W}-\mu^2.
$$

A direct approach is to store $$\sum_i w_i$$, $$\sum_i w_i x_i$$, and $$\sum_i w_i x_i^2$$, then add those quantities across batches. The algebra is correct, but when the mean is large and the variance is small, the two large terms can round to the same value before subtraction. For equally weighted $$10^9$$ and $$10^9+1$$, the true variance is $$0.25$$, but the formula above returns zero in float64. Dividing the inputs by $$10^9$$ does not solve cancellation: the terms are now near 1, while their true difference is only $$2.5\times 10^{-19}$$.

### 2. Shift from each batch mean to the combined mean

Keep three quantities per batch: total weight $$W$$, mean $$\mu$$, and the **unnormalized centered sum of squares** $$M_2=\sum_i w_i(x_i-\mu)^2$$. For two batches $$A,B$$, the combined mean is

$$
\mu=\frac{W_A\mu_A+W_B\mu_B}{W_A+W_B}.
$$

The key question is how to recenter batch $$A$$ without its original samples. Write each deviation as the deviation from the old mean plus the shift in the mean:

$$
\begin{aligned}
\sum_{i\in A}w_i(x_i-\mu)^2
&=\sum_{i\in A} w_i\big[(x_i-\mu_A)+(\mu_A-\mu)\big]^2\\
&=M_{2,A}
+2(\mu_A-\mu)\underbrace{\sum_{i\in A} w_i(x_i-\mu_A)}_{0}
+W_A(\mu_A-\mu)^2.
\end{aligned}
$$

The cross term vanishes because the deviations are centered at the weighted mean. Expand the contribution from $$B$$ in the same way. With $$\delta=\mu_B-\mu_A$$, substituting the combined mean and simplifying gives

$$
M_2=M_{2,A}+M_{2,B}+\frac{W_AW_B}{W_A+W_B}\delta^2,
\qquad
\mathrm{Var}=\frac{M_2}{W_A+W_B}.
$$

The correction captures variation **between the two batch means**. Returning to the two numbers above, if each is its own batch, both within-batch sums of squares are zero. But $$\delta=1$$, so the merged variance is $$0.25$$.

### 3. Updating with raw samples versus merging summaries

- **Update:** Once the combined mean $$\mu$$ is known, recover the historical contribution as $$M_{2,A}+W_A(\mu_A-\mu)^2$$. The new batch is still available, so compute $$\sum_{i\in B}w_i(x_i-\mu)^2$$ directly. Divide the sum of both contributions by the combined weight.
- **Merge:** If only summaries are available, use the merge formula above. Each feature needs just three stored numbers. Missing values and zero weights do not contribute. If only one batch has positive effective weight, keep that batch's state; if neither does, the variance is undefined.

<script type="text/x-mathjax-config">
MathJax.Hub.Config({tex2jax: {inlineMath: [['\\(', '\\)']]}});
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@2.7.9/MathJax.js?config=TeX-AMS_CHTML"></script>
