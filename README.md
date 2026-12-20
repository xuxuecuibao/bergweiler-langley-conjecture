# A proof of the Bergweiler–Langley conjecture on zeros of divided differences

**Xuecuibao Xu**  
School of Mathematics, Shandong University, Jinan, China

[Read the manuscript (PDF, 14 pages)](./Bergweiler-Langley-Conjecture.pdf) · [Download PDF](./Bergweiler-Langley-Conjecture.pdf?raw=true) · [Original conjecture](https://arxiv.org/pdf/math/0506441#page=2)

Can division by an entire function cancel all but finitely many zeros of its first difference? This manuscript proves the Bergweiler–Langley conjecture. For a transcendental entire function of order less than one, **infinitely many zeros survive** for every nonzero step.

[Main theorem](#main-theorem) · [Origins](#origins-of-the-conjecture) · [Earlier results](#earlier-results) · [What changes](#what-the-new-theorem-adds) · [Proof](#proof-outline) · [Order one](#the-boundary-at-order-one)

## Main theorem

**Theorem 1 (manuscript, p. 3).** Let $f$ be a transcendental entire function of order $\rho(f)<1$. For every fixed nonzero $c\in\mathbb{C}$, the meromorphic function

$$
G_c(z)=\frac{\Delta_c f(z)}{f(z)}
      =\frac{f(z+c)-f(z)}{f(z)}
$$

has **infinitely many distinct zeros**. At zeros of $f$, the quotient is understood by meromorphic continuation.

Bergweiler and Langley formulated the conjecture for $c=1$. The general step follows by taking $F(z)=f(cz)$, which preserves the order and gives $\Delta_1 F(z)/F(z)=G_c(cz)$. Theorem 1 covers the full range $\rho(f)<1$. It imposes no further bound on the lower order of either $f$ or $G_1$ and no restriction on the spacing of the zeros of $f$.

One consequence concerns linear difference equations. If $f(z+c)=a(z)f(z)$ admits such a solution and $a$ is meromorphic, then $a$ takes the value $1$ infinitely often, since $a-1=G_c$.

## Origins of the conjecture

### From the logarithmic derivative to a fixed step

The continuous analogue is the logarithmic derivative $f'/f$. Its zeros are the equilibrium points of the logarithmic potential $\log|f|$ away from the zeros of $f$. Write $M(r,f)$ for the maximum modulus and $T(r,f)$ for the Nevanlinna characteristic.

- **1993.** [Clunie, Eremenko and Rossi, Theorem 2.2](https://doi.org/10.1112/jlms/s2-47.2.309) proved that $f'/f$ has infinitely many zeros for transcendental entire $f$ satisfying $\log M(r,f)=o(r)$.
- **1994.** [Eremenko, Langley and Rossi, Corollary 1.8](https://doi.org/10.1007/BF02835958) obtained the stronger conclusion $\delta(0,f'/f)<1$ for $\rho(f)<1$ under a uniform bound on the multiplicities of the zeros of $f$. Here $\delta$ denotes Nevanlinna deficiency.
- **2003.** As [Bergweiler and Langley explain in §1](https://arxiv.org/pdf/math/0506441#page=2), [Hinchliffe's theorem](https://doi.org/10.1007/BF03322728) implies that $f'/f$ has infinitely many zeros for transcendental entire $f$ whenever $\liminf_{r\to\infty} T(r,f)/r=0$.

The logarithmic derivative arises as a locally uniform limit away from the zeros of $f$.

$$
\frac{G_c(z)}{c}\longrightarrow\frac{f'(z)}{f(z)}
\qquad (c\to 0).
$$

Choose any finite collection of distinct zeros of $f'/f$. Rouché's theorem gives a zero of $G_c$ near each of them for sufficiently small nonzero $c$. The permitted size of $c$ depends on the collection. The conjecture asks for infinitely many zeros **with one step held fixed**.

### The 2005 preprint and the 2007 paper

Walter Bergweiler and James K. Langley posted [*Zeros of differences of meromorphic functions*](https://arxiv.org/abs/math/0506441) in June 2005. The paper appeared in [*Mathematical Proceedings of the Cambridge Philosophical Society* **142** (2007), 133–147](https://doi.org/10.1017/S0305004106009777).

For the first divided difference, their **Theorem 1.2** gives infinitely many zeros when $\rho(f)<1/2$. Its proof uses the classical $\cos(\pi\rho)$ minimum modulus theorem, whose estimate loses its force at $1/2$. In **Theorem 1.3** they used an angular estimate of Miles and Rossi for $f'/f$ to reach

$$
\rho(f)<\tfrac{1}{2}+\delta_0
$$

for a small absolute constant $0<\delta_0<1/2$. [Immediately after Theorem 1.3](https://arxiv.org/pdf/math/0506441#page=2), they conjectured that the conclusion holds throughout $\rho(f)<1$.

## Earlier results

The results below are stated for the case of a transcendental entire function $f$ of order less than one. For a meromorphic function $g$, its order $\rho(g)$ and lower order $\mu(g)$ are respectively the limsup and liminf of $\log T(r,g)/\log r$ as $r\to\infty$.

### Restrictions on the zeros and the target value

**[Chen and Shon (2008), Theorem 2](https://doi.org/10.1016/j.jmaa.2008.02.048).** If only finitely many pairs of zeros of $f$ differ by $c$, then $G_c$ has infinitely many zeros and infinitely many fixed points. This covers, for example, functions whose distinct zeros can be enumerated so that $|z_{j+1}/z_j|\to\ell>1$. For any given $f$, the differences of pairs of zeros form a countable set. The conjecture also covers the exceptional steps that occur infinitely often.

**[Liu and Yi (2011), Theorem 1.1](https://doi.org/10.4064/ap100-2-6).** Under the same finiteness condition, their result for $k=1$ also determines the exponent of convergence of the zeros of $G_c$, counted with multiplicity. It equals $\rho(G_c)=\rho(f)$.

**[Chen and Shon (2011), Theorem 3 and Corollary 2](https://doi.org/10.1007/s10587-011-0008-z).** Without a spacing condition, they proved that $G_c-p$ has infinitely many zeros for every **nonconstant** polynomial $p$. Taking $p(z)=z$ settles the fixed point question. The conjecture requires the excluded constant target $p\equiv 0$.

### Restrictions on lower order

**[Langley (2011), Theorem 1.4(i)](https://doi.org/10.1216/RMJ-2011-41-1-275).** In the entire case, the first divided difference satisfies

$$
\mu(G_1)<\alpha<\tfrac{1}{2}
\quad\Longrightarrow\quad
\delta(0,G_1)\le 1-\cos(\pi\alpha)<1.
$$

Indeed, $\delta(\infty,f)=1$ excludes the other alternative in Langley's theorem. Since $G_1$ is transcendental, finitely many zeros would give $\delta(0,G_1)=1$.

**[Long, Wu and Zhu (2014), Corollary 1](https://doi.org/10.1186/1687-1847-2014-128).** Specializing their result to the first difference gives infinitely many zeros of $G_1$ under $\mu(f)<1/2$. This condition can be checked on $f$ itself. For the first difference, the estimate $T(r,G_1)\le 4T(4r,f)+O(1)$ gives $\mu(G_1)\le\mu(f)$, as detailed on p. 2 of the manuscript.

[Chen and Shon (2015), p. 1404](https://doi.org/10.11650/tjm.19.2015.5547) recorded the conjecture for the full range $\rho(f)<1$ as open at the time.

## What the new theorem adds

For transcendental entire $f$ of order less than one, the numerator $\Delta_c f$ is itself transcendental entire of order less than one. Hadamard factorization therefore gives infinitely many zeros of $\Delta_c f$. How many survive division depends on the local identity

$$
\operatorname{ord}_a G_c
=\operatorname{ord}_a(\Delta_c f)-\operatorname{ord}_a f,
$$

where poles have negative order. A zero can be lost only when $f(a)=f(a+c)=0$. If both $\Delta_c f$ and $f$ have a simple zero at $a$, the continued quotient is nonzero there.

**Theorem 1 allows infinitely many cancellations even when both lower orders are arbitrarily close to one.** The result is qualitative. It establishes infinitude of the zero set without asserting a uniform deficiency bound or a formula for the exponent of convergence.

### An example beyond the earlier criteria

The example on pp. 3–4 illustrates why the extra hypotheses matter. Choose $\tfrac{1}{2}+\delta_0<\sigma<1$, put $a_n=n^{1/\sigma}$ and take $n_0$ large enough that $a_{n+1}-a_n>2$ for $n\ge n_0$. Consider

$$
F(z)=\prod_{n=n_0}^{\infty}
\left(1-\frac{z}{a_n}\right)
\left(1-\frac{z}{a_n+1}\right),
\qquad G=\frac{\Delta_1 F}{F}.
$$

Each pair $a_n,a_n+1$ produces a cancellation at $a_n$. In fact, $G(a_n)<-1$ after continuation. Yet $\Delta_1 F$ changes sign between $a_n+1$ and $a_{n+1}-1$, and $F$ is positive in the intervening open interval. Thus at least one zero of $G$ survives in every gap. The growth calculation gives

$$
\mu(F)=\rho(F)=\mu(G)=\rho(G)=\sigma.
$$

The real zeros of this product make a sign argument possible. For a general entire function the zeros may lie anywhere in the plane.

## Proof outline

The proof turns a hypothetical finite zero set into two incompatible growth estimates for a pair of subharmonic functions. The order of $f$ forces their maxima to have a subquadratic product. A monotonicity formula from the theory of free boundary problems forces the same product to grow at least quadratically.

### 1. Assume that only finitely many zeros survive

Reduce to $c=1$ and write $G=G_1$. If $G$ has finitely many zeros, choose a polynomial $P$ with precisely these zeros and their multiplicities. Then

$$
H=\frac{P}{G}=\frac{Pf}{\Delta_1 f}
$$

is entire. Bergweiler and Langley's Lemma 2.1 gives the transcendence of $G$, so $H$ is transcendental as well. For $\rho(f)<\tau<1$, both $\log M(r,f)$ and $\log M(r,H)$ are $o(r^\tau)$.

### 2. Rescale both functions along the same radii

Section 3 chooses a single sequence of radii by controlling the product of two quantities. Set

$$
A(r)=\log\frac{M(2r,f)}{M(r,f)},\qquad
B(r)=\log M(r,H).
$$

Maximizing $A(r)B(r)/r^{2\tau}$ over $r\ge j$ for each sufficiently large integer $j$ gives radii $R=R_j\to\infty$ along which $A(sR)B(sR)\le s^{2\tau}A(R)B(R)$ for all $s\ge 1$. The normalized functions

$$
u_R(z)=\frac{\log^+(|f(Rz)|/M(R,f))}{A(R)},\qquad
v_R(z)=\frac{\log^+|H(Rz)|}{B(R)}
$$

have a subsequence converging weakly in $H^1_{\mathrm{loc}}$ and strongly in $L^2_{\mathrm{loc}}$ to nonnegative subharmonic functions $u,v$. The normalization ensures that $u$ is nonconstant and $v\not\equiv 0$. For these limits let $M(s,w)$ denote the essential supremum of $w$ on $|z|<s$. For $s\ge 2$, equation (14) gives

$$
M(s,u)M(s,v)\le \lceil\log_2 s\rceil\,s^{2\tau}=o(s^2).
$$

### 3. Use the difference estimate

[Bergweiler and Langley's Lemma 4.2](https://arxiv.org/pdf/math/0506441#page=10) gives $\Delta_1 f(w)\sim f'(w)$ outside an $\varepsilon$-set. Almost every ray eventually avoids this set. On a further subsequence, $v_R\to v$ almost everywhere. Since $B(R)/\log R\to\infty$, the modulus $|H(Rz)|$ grows faster than any power of $R$ at almost every point where $v>0$. The identity $\Delta_1 f/f=P/H$ then forces $\nabla u_R$ to tend to zero there. Passing to the weak limit yields

$$
v\nabla u=0\quad\text{almost everywhere in }\mathbb C.
$$

### 4. Obtain a quadratic lower bound

In a related setting, [Eremenko, Langley and Rossi (§3, Lemma 3.1)](https://doi.org/10.1007/BF02835958) showed that one limit is constant on a component of a sublevel set of the other. Here **Lemma 2 (pp. 6–7)** uses the gradient identity to construct two nonnegative subharmonic functions whose positivity sets are disjoint up to a null set. For a suitable level $a$, the pair is

$$
p=(u-a)^+,\qquad q=(a-u)^+v.
$$

The identity $v\nabla u=0$ eliminates the cross term in the weak formulation and shows that $q$ is subharmonic. The planar [Alt–Caffarelli–Friedman monotonicity formula](https://doi.org/10.1090/S0002-9947-1984-0732100-6) in [Velichkov's Sobolev formulation (Theorem 1.3)](https://doi.org/10.4171/RLM/673) then gives

$$
\liminf_{s\to\infty}\frac{M(s,u)M(s,v)}{s^2}>0.
$$

This contradicts the upper bound in step 2. The exponent is sharp for the growth lemma, as the complementary half-plane functions $u(x+iy)=x^+$ and $v(x+iy)=(-x)^+$ give exactly $M(s,u)M(s,v)=s^2$.

## The boundary at order one

The strict inequality $\rho(f)<1$ is essential for a theorem covering every transcendental entire function. For $f(z)=e^z$ and $c=1$, the quotient is the nonzero constant $e-1$. Section 4 also shows that the following function of order one satisfies the conclusion for **every** nonzero step.

$$
f(z)=e^z+e^{iz}+e^{(1+i)z}.
$$

For this function the numerator has infinitely many zeros and at most one can be lost to cancellation.

---

**Guide to the [manuscript](./Bergweiler-Langley-Conjecture.pdf).** Theorem 1 and the canonical product (pp. 3–4) · Growth lemma (§2, pp. 4–7) · Proof of Theorem 1 (§3, pp. 8–13) · Examples at order one (§4, p. 13) · References (p. 14).
