---
layout: page
title: "流式加权方差：从平方和到稳定合并"
permalink: /streaming-weighted-variance-zh/
lang: zh-CN
---

[English version](/streaming-weighted-variance-en/)

数据分批到达，旧样本又不能保留。怎样只靠每批的统计量，算出合并后的加权总体方差？下面只看一列；多列时各自独立计算。

### 1. 原始平方和可以合并，但不一定算得准

记总权重为 $$W=\sum_i w_i$$，且 $$W>0$$，加权均值为 $$\mu=\sum_i w_i x_i/W$$。展开方差的定义可得：

$$
\mathrm{Var}=\frac{\sum_i w_i(x_i-\mu)^2}{W}
=\frac{\sum_i w_i x_i^2}{W}-\mu^2.
$$

这给出了一个直接的方案：记录 $$\sum_i w_i$$、$$\sum_i w_i x_i$$ 和 $$\sum_i w_i x_i^2$$，合并时逐项相加。代数没错，但当均值很大、方差很小时，两个大数会在相减前就被舍入。例如等权的 $$10^9$$ 和 $$10^9+1$$，真实方差是 $$0.25$$，用上式在 float64 中却会得到零。把数据除以 $$10^9$$ 也不能解决相消：相减的两项现在都接近 1，而真实差值只有 $$2.5\times 10^{-19}$$。

### 2. 合并时，把旧的中心换成新的中心

对每批保留三个数：总权重 $$W$$、均值 $$\mu$$ 和**未归一化的中心平方和** $$M_2=\sum_i w_i(x_i-\mu)^2$$。两批 $$A,B$$ 的合并均值为

$$
\mu=\frac{W_A\mu_A+W_B\mu_B}{W_A+W_B}.
$$

难点是：没有 $$A$$ 的原始点，怎么计算它们相对新均值的平方和？把每个偏差写成「离旧均值的距离」加「均值的移动量」：

$$
\begin{aligned}
\sum_{i\in A}w_i(x_i-\mu)^2
&=\sum_{i\in A} w_i\big[(x_i-\mu_A)+(\mu_A-\mu)\big]^2\\
&=M_{2,A}
+2(\mu_A-\mu)\underbrace{\sum_{i\in A} w_i(x_i-\mu_A)}_{0}
+W_A(\mu_A-\mu)^2.
\end{aligned}
$$

交叉项为零，因为偏差是围绕加权均值算的。对 $$B$$ 做同样的展开。令 $$\delta=\mu_B-\mu_A$$，代入合并均值并整理：

$$
M_2=M_{2,A}+M_{2,B}+\frac{W_AW_B}{W_A+W_B}\delta^2,
\qquad
\mathrm{Var}=\frac{M_2}{W_A+W_B}.
$$

最后一项是**两批均值不同**带来的额外变异。还是上面的两个数，若各自单独成批，两批内部的平方和都是零，但 $$\delta=1$$，合并后的方差就是 $$0.25$$。

### 3. 有新样本的更新，与只有统计量的合并

- **Update：** 算出合并均值 $$\mu$$ 后，历史批贡献 $$M_{2,A}+W_A(\mu_A-\mu)^2$$；新批的点仍在手里，可以直接累加 $$\sum_{i\in B}w_i(x_i-\mu)^2$$。最后除以合并总权重。
- **Merge：** 两边都只有统计量，就用上面的合并公式。每列只保留三个数；缺失值及零权重不计入该列。若只有一批的有效权重大于零，直接保留那一批的状态；两批都无有效权重时，方差未定义。

<script type="text/x-mathjax-config">
MathJax.Hub.Config({tex2jax: {inlineMath: [['\\(', '\\)']]}});
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@2.7.9/MathJax.js?config=TeX-AMS_CHTML"></script>
