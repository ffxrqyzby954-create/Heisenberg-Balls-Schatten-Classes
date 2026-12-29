# Heisenberg balls in the Schatten classes

**Zhouding Liu** · Research preprint · 29 December 2026 · [Read the paper (PDF, 50 pages)](./Trace_Class.pdf)

How much can noncommuting matrices improve an embedding of a Heisenberg word ball? In dimension three, allowing all trace-class operators gives the same optimal order of distortion as using diagonal matrices alone. For a ball of radius $n$, that order is $(\log n)^{1/4}$.

## The Naor–Young bound

In [*Foliated corona decompositions*](https://doi.org/10.4310/ACTA.2022.v229.n1.a2), *Acta Mathematica* **229** (2022), 55–200, Assaf Naor and Robert Young asked for a lower bound on Schatten distortion that remains effective as $p$ approaches one. [Remark 1.15, pp. 71–72](https://archive.intlpress.com/site/pub/files/_fulltext/journals/acta/2022/0229/0001/ACTA-2022-0229-0001-a002.pdf#page=17) gives the proposed bound in **(1.24)** and a weaker divergence question in **(1.25)**.

**Theorem 1.1** establishes (1.24) and the sharp trace-class endpoint. Write $B_n$ for the word ball of radius $n$ in the three-dimensional discrete Heisenberg group with the ambient word metric. Let $c_X$ denote least bi-Lipschitz distortion into $X$. For $m=\log(2n)$, $n\ge 2$ and $1\le p\le 2$,

$$
c_{S_p}(B_n)\gtrsim \max\left\lbrace m^{1/4},\ (p-1)^{1/4}\sqrt{m}\right\rbrace.
$$

The implicit constant is independent of the matrix size, $p$ and $n$. At $p=1+1/\log n$, the distortion grows on the order of $(\log n)^{1/4}$, answering (1.25). At $p=1$ the matching upper bound comes from the diagonal copy of $\ell_1$ in $S_1$. In particular, the infinite discrete Heisenberg group admits no bi-Lipschitz embedding into the Schatten trace class.

## Dimension reduction in the nuclear norm

**Corollary 1.3** concerns the doubling subsets $H_n(q)$ of $\ell_1$ constructed in Naor and Young's Theorem 1.14. These sets admit uniformly bounded distortion into $\ell_q$ for fixed $2<q\le 4$. If a finite-dimensional subspace $X$ of $S_1$ accommodates $H_n(q)$ with distortion at most $D$, then

$$
\log(2\dim X)\gtrsim D^{-4}(\log n)^{2-4/q}.
$$

For $q=4$ this improves the earlier lower bound $\exp(c\sqrt{\log n}/D^2)$ to a polynomial bound $2\dim X\ge n^{c/D^4}$. The dimension here is the dimension of the target subspace, regardless of the size of the ambient matrices.

## Higher dimensions

**Theorem 1.2** treats word balls in each fixed Heisenberg dimension $2k+1\ge 5$. The trace-class distortion lies between $\sqrt{m}/(1+\log(2m))^C$ and $\sqrt{m}$ up to constants depending on $k$.

## Proof guide

| Sections | Main argument |
| --- | --- |
| 1–2 | Passage from central frequency estimates to distortion of discrete word balls. The proof uses noncommutative uniform convexity before transferring finite matrix configurations to the trace class. |
| 3–7 | Theorem 1.4 on the three-dimensional group. Two families of contractions localize matrix directions while retaining the central frequency of the horizontal gradient at the finest angular scale. |
| 8–13 | Theorem 1.5 on the five-dimensional group. Two commutator identities recover a smoothed central derivative. Simultaneous optimization over directions controls the remainder. |
| 14–19 | Matrix Hessian estimates, square summability in a fixed direction and examples showing limitations of intermediate inequalities. |

## Related work

- Assaf Naor and Robert Young, [*Vertical perimeter versus horizontal perimeter*](https://doi.org/10.4007/annals.2018.188.1.4), *Annals of Mathematics* **188** (2018), 171–279. See the discussion following Question 13.
- Assaf Naor, Gilles Pisier and Gideon Schechtman, [*Impossibility of dimension reduction in the nuclear norm*](https://arxiv.org/abs/1710.08896), Theorem 12.
- Zhouding Liu, [*Carnot groups do not embed into noncommutative L¹*](https://github.com/ffxrqyzby954-create/Carnot-Groups-and-Noncommutative-L1) and [*Quantitative vertical inequalities for noncommutative L¹*](https://github.com/ffxrqyzby954-create/Quantitative-Trace-Class-Distortion).

## Keywords

**Metric geometry** · discrete Heisenberg group, integer Heisenberg group, Heisenberg word balls, word metric, Carnot groups, sub-Riemannian geometry, bi-Lipschitz embeddings, bilipschitz nonembeddability, metric distortion, nonlinear Banach space geometry.

**Operator theory and analysis** · Schatten classes, Schatten–von Neumann classes, Schatten p-norm, trace class S1, trace norm, nuclear norm, noncommutative L1, noncommutative Lp spaces, matrix-valued functions, vertical versus horizontal inequalities, central differences, horizontal gradients, central frequency localization, angular decomposition, uniform convexity.

**Dimension reduction** · doubling metric spaces, doubling subsets of ℓ1, finite-dimensional subspaces of S1, polynomial dimension lower bounds, Naor–Young trace class problem, Foliated corona decompositions, Remark 1.15, equations (1.24) and (1.25).

**MSC 2020** · 46B85, 46L51, 43A80, 53C17.
