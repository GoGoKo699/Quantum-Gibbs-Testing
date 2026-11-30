# An inverse-degree temperature window

[Model](model.md) · [Thermal geometry](thermal-geometry.md) · [Measurement covariance](covariance-bound.md)

Let $`P_1,\ldots,P_M`$ be the distinct nonidentity Pauli words of the [model](model.md), with maximum weight $`k`$ and closed support-overlap degree at most $`d=\Delta+1`$. Write $`H_h=\sum_j h_jP_j`$, $`|h_j|\le1`$, and $`\mathrm{tr}_0=2^{-n}\mathrm{Tr}`$. Set

```math
c=\frac{1}{2e(4e^2+1)},\qquad \beta_*=\frac{c}{d}.
```

For $`0\lt\beta\le\beta_*`$, the normalized log-partition Hessian and the covariance of the local Pauli score vector $`X`$ satisfy

```math
\begin{aligned}
\left\|\beta^{-2}\nabla_h^2\log Z_h-I_M\right\|_{\mathrm{op}}&\le\frac12,\\
\left\|\mathrm{Cov}_h(X)-\mathrm{diag}(3^{w_1},\ldots,3^{w_M})\right\|_{\mathrm{op}}
&\le\frac{3^k}{2}.
\end{aligned}
```

Here $`w_j`$ is the weight of $`P_j`$. The Hessian supplies the moment separation. The score covariance controls the noise of the actual readout and gives a copy bound with a prefactor depending only on $`k`$.

The proof adds a Pauli trace constraint to a cluster bound. The spanning-tree estimate is inherited from Wild and Alhambra, [PRX Quantum **4**, 020340 (2023), Eq. (B32), Lemma 21 and Appendix C](https://doi.org/10.1103/PRXQuantum.4.020340). Haah, Kothari, and Tang proved the earlier uniform Hessian estimate at the sufficient scale $`d^{-8}`$. [Related work](../references/RELATED_WORK.md) compares these results.

## Connected cumulants of labelled occurrences

Use $`r`$ distinct slots, each labelled by one menu index. Labels may repeat. Join two slots if their Pauli supports intersect. For a subset $`B`$ of slots, let $`m(B)`$ denote the mixed derivative at zero of a normalized moment generating function, with $`m(\varnothing)=1`$. In the cases below, $`|m(B)|\le1`$ after any explicit rescaling, and moments factor across support-disconnected components.

Expanding the logarithm gives the mixed derivative, or cumulant,

```math
\kappa=\sum_{\Pi}(-1)^{|\Pi|-1}(|\Pi|-1)!\prod_{B\in\Pi}m(B),
```

where $`\Pi`$ runs over set partitions. Factorization gives zero for disconnected occurrence graphs. If the occurrence graph $`G`$ is connected and $`t(G)`$ counts its spanning trees, then

```math
|\kappa|\le 2^{r-1}t(G).
```

For this bound, refine every moment block into its connected components. The original blocks can then be recovered by grouping connected blocks into independent sets of the quotient graph. For a specified connected-block partition, its coefficient is therefore the linear coefficient of the quotient graph's chromatic polynomial. A proper partition into $`\ell`$ color classes contributes a falling factorial with linear coefficient $`(-1)^{\ell-1}(\ell-1)!`$. By the chromatic–Tutte identity and the nonnegative coefficients of the Tutte polynomial, the magnitude of the linear coefficient is at most the number of spanning trees of the quotient multigraph, with parallel edges counted separately. Extend each quotient tree to a tree of $`G`$ by choosing internal trees in its blocks. Color the quotient edges red and the internal edges blue. Deleting red edges recovers the blocks, so distinct partitions and quotient trees correspond to disjoint sets of colored trees. Each tree of $`G`$ has $`2^{r-1}`$ colorings. The proof uses only factorization and bounded moments.

Represent Pauli label $`i`$ by its binary vector $`\ell_i\in\mathbb F_2^{2n}`$, ignoring the overall phase. A trace of a product of Pauli words vanishes unless the sum of the labels is zero. In the two applications, each block moment is built from traces of products of exactly the words in that block, possibly with scalar factors. A nonzero cumulant thus requires

```math
\ell_{i_1}+\cdots+\ell_{i_r}=0.
```

## A rooted count for one matrix row

Fix slot 1 at the row index. Slot 2 ranges over column indices and slots 3 through $`r`$ range over interaction indices. Root each labelled tree at slot 1 and choose a nonroot leaf by a fixed rule. Delete the leaf. As the remaining tree is traversed away from the root, there are at most $`d`$ options for each of its $`r-2`$ nonroot labels, using the closed overlap neighborhood. The Pauli sum constraint determines the deleted label, which has at most one matching menu index. Ignoring its required overlap with its parent only enlarges the count. Since there are $`r^{r-2}`$ labelled trees,

```math
\sum_{i_2,\ldots,i_r}|\kappa(i_1,\ldots,i_r)|
\le 2^{r-1}r^{r-2}d^{r-2}.
```

This applies also when the deleted leaf is the column slot, which draws labels from the same menu.

The two matrix entries below are second derivatives in source variables. At order $`p`$ in the remaining Taylor expansion in $`\beta`$, there are $`p+2`$ slots, with a factor $`-h_i`$ for each interaction slot and denominator $`p!`$. The absolute row sum of the correction to the infinite-temperature matrix is thus bounded by

```math
\sum_{p=1}^\infty
\frac{2^{p+1}(p+2)^p}{p!}(\beta d)^p
\le 2e^2\frac{x}{1-x},\qquad x=2e\beta d.
```

The inequality uses $`(p+2)^p/p!\le e^{p+2}`$. The stated $`c`$ makes the last bound at most one half. The power series agree locally with the finite-dimensional generating functions, which are analytic and have normalized value one at zero. The bound proves convergence for $`|\beta|\lt(2ed)^{-1}`$. The differentiated logarithms are real analytic on this real interval because the zero-source partition function is positive. Equality extends by uniqueness of real-analytic continuation. The matrices are real symmetric, so the absolute row-sum bounds control their operator norms.

## Log-partition curvature

Use $`\log\mathrm{tr}_0 e^{-\beta H_h+sP_i+tP_j}`$. The mixed derivative in $`s,t`$ at zero is the $`(i,j)`$ entry of $`\beta^{-2}\nabla_h^2\log Z_h`$ when $`\beta\ne0`$. The block moments are normalized, symmetrized Pauli product traces. They have modulus at most one and factor across disjoint supports. At $`\beta=0`$ the continuous extension is $`\mathrm{tr}_0(P_iP_j)=\delta_{ij}`$. The rooted count proves the Hessian bound.

## Covariance of the local Pauli scores

The operator moment generating function of a record with axes and outcomes $`\omega`$ is

```math
F_{ij}(s,t)=\mathbb E_{\rm axes}\sum_{\rm outcomes}
\Pi_\omega\exp\!\bigl(sX_i(\omega)+tX_j(\omega)\bigr),
```

where $`\Pi_\omega`$ is the product-basis outcome projector. The mixed derivative of $`\log\mathrm{tr}_0[e^{-\beta H_h}F_{ij}(s,t)]`$ at $`s=t=0`$ is the score covariance. Normalizing by the partition function changes the logarithm by a source-independent term. The two first derivatives of $`F_{ij}`$ at zero are $`P_i`$ and $`P_j`$. Its mixed derivative is zero for conflicting local axes and $`3^{a_{ij}}P_iP_j`$ otherwise, where $`a_{ij}`$ is the overlap size. This includes coincident indices, for which it is $`3^{w_i}I`$. The [measurement proof](covariance-bound.md) derives the factors.

In a block moment containing source slots, the appropriate derivative of $`F_{ij}`$ follows the symmetrized interaction product under the trace. Moments factor across disconnected supports because both the trace and the local measurement record factor there. Even when a Pauli product has smaller support than the original words, the graph on the original supports remains valid. The source factors are Pauli products up to scalars, so the same sum constraint applies. Rescale each source variable by $`3^{-k/2}`$. A block with both slots now has modulus at most one since $`a_{ij}\le k`$. Blocks with one or no source slots also have modulus at most one.

At $`\beta=0`$ the score means vanish and the unscaled covariance is $`\mathrm{diag}(3^{w_i})`$. Apply the rooted count and restore the factor $`3^k`$ from source rescaling. This proves the score covariance estimate and supplies the integer majorant $`C_0=2\cdot3^k`$ for the tester.

## Why the degree scale matters

Use the commuting two-local menu consisting of all $`Z_i`$ and $`Z_iZ_j`$ on $`n\ge2`$ qubits. Take pair coefficients equal to $`-1`$ and site coefficients equal to zero. Its closed overlap degree is $`d=2n-1`$. At $`\beta=4/n`$ the weight of a spin configuration with magnetization $`S=\sum_i z_i`$ is proportional to

```math
\exp\!\left[\frac{2(S^2-n)}{n}\right].
```

The probability of $`|S|\le n/2`$ is at most $`\frac12\exp[(\log 2-3/2)n]`$ by comparing all central configurations to the two fully aligned ones. Spin-flip symmetry gives $`\mathbb ES=0`$. The normalized Hessian in the unit vector with site coefficients $`1/\sqrt n`$ and all pair coefficients zero is therefore

```math
\mathrm{Var}\!\left(\frac{S}{\sqrt n}\right)
\ge \frac n4\left(1-\frac12e^{(\log 2-3/2)n}\right).
```

In the same direction the score covariance variance is larger by two: the random single-site axis adds two on each diagonal and leaves the cross-site moments unchanged. A degree-uniform upper bound on either matrix over every menu therefore fails for a window whose maximum inverse temperature grows asymptotically faster than $`1/d`$. This example bounds the domain of these uniform estimates and leaves open testing protocols that use other statistics beyond the proved window.
