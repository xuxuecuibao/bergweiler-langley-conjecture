# Bergweiler–Langley 猜想的证明

[A proof of the Bergweiler–Langley conjecture on zeros of divided differences](./Bergweiler-Langley-Conjecture.pdf)  
**Xuecuibao Xu** · 山东大学数学学院 · School of Mathematics, Shandong University

[阅读论文（PDF，14 页）](./Bergweiler-Langley-Conjecture.pdf) · [下载 PDF](./Bergweiler-Langley-Conjecture.pdf?raw=true) · [English summary](#english-summary)

固定一个非零复数 $c$。如果整函数 $f$ 的差分 $f(z+c)-f(z)$ 有无穷多个零点，那么除以 $f(z)$ 之后，还能剩下无穷多个吗？

**本文对增长级小于 1 的所有超越整函数给出了肯定回答。** 即使分子和分母在无穷多个点发生约消，结论仍然成立。

## 主定理

**定理 1（第 3 页）**　设 $f$ 是增长级 $\rho(f)<1$ 的超越整函数。对每一个固定的非零复数 $c$，亚纯函数

$$
G_c(z)=\frac{f(z+c)-f(z)}{f(z)}
$$

都有**无穷多个互异零点**。在 $f$ 的零点处，商按亚纯延拓理解。

## 猜想与本文的进展

Walter Bergweiler 和 James K. Langley 在 [2007 年发表的论文](https://doi.org/10.1017/S0305004106009777)中研究了步长 $c=1$ 的情形。他们在定理 1.3 中证明，当 $\rho(f)<\tfrac{1}{2}+\delta_0$ 时结论成立，其中 $\delta_0$ 是一个很小的正常数。紧接着，他们[提出猜想](https://arxiv.org/pdf/math/0506441#page=2)，认为只要 $\rho(f)<1$ 就足够了。

本文证明了整个 $\rho(f)<1$ 范围内的结论。与 [Langley（2011）](https://doi.org/10.1216/RMJ-2011-41-1-275) 和 [Long、Wu、Zhu（2014）](https://doi.org/10.1186/1687-1847-2014-128) 的相关结果相比，本文去掉了对下级（lower order）的附加限制，既不要求 $\mu(G_1)<1/2$，也不要求 $\mu(f)<1/2$。通过换元 $F(z)=f(cz)$，单位步长的结论就适用于任意非零复步长。

## 零点为什么会消失？

若 $f(a)=f(a+c)=0$，分子和分母就会在 $a$ 同时为零。如果 $a$ 是分子和分母的简单零点，约去公因子 $z-a$ 后，商在 $a$ 的延拓值就非零。

第 3–4 页给出了一个具体例子。作者把整函数的零点成对安排在 $a_n$ 和 $a_n+1$。取步长为 1 时，每个 $a_n$ 都是分子的零点，却都在相除时被约掉。与此同时，在每两对相邻零点之间，作者又找到了至少一个保留下来的零点。

## 证明思路

第 2–3 节用反证法把零点问题转化为两个次调和函数的增长问题。

1. **构造整函数。** 将步长化为 1。若 $G_1$ 只有有限多个零点，就能用多项式 $P$ 消去 $1/G_1$ 的全部极点，得到整函数 $H=P/G_1$。
2. **比较两个极限函数。** 沿同一列半径对 $\log^+|f|$ 和 $\log^+|H|$ 作缩放和归一化。利用 Bergweiler–Langley 的差分估计，证明所得的两个次调和极限函数 $u,v$ 几乎处处满足 $v\nabla u=0$。
3. **得到矛盾。** 记 $M(r,u)$ 和 $M(r,v)$ 为两者在半径为 $r$ 的圆盘上的上确界。由平面 Alt–Caffarelli–Friedman 单调性公式，乘积 $M(r,u)M(r,v)$ 至少按 $r^2$ 增长。但由 $\rho(f)<1$，同一乘积却是 $o(r^2)$。

## 为什么要求增长级严格小于 1？

第 13 页给出一个反例。取 $f(z)=e^z$ 和 $c=1$，则 $G_1(z)=e-1$ 是非零常数，连一个零点也没有。因此，定理不能推广到所有增长级等于 1 的超越整函数。

## English summary

For every transcendental entire function $f$ of order less than one and every fixed complex step $c\ne 0$, the meromorphic quotient $G_c(z)=(f(z+c)-f(z))/f(z)$ has infinitely many distinct zeros. The [manuscript](./Bergweiler-Langley-Conjecture.pdf) proves the conjecture stated after Theorem 1.3 of Bergweiler and Langley, *Zeros of differences of meromorphic functions* (2007). The proof combines a difference estimate with the planar Alt–Caffarelli–Friedman monotonicity formula and requires no additional lower order hypothesis.
