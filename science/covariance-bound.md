# Covariance of local Pauli measurements

[Model](model.md) · [Temperature-window proof](inverse-degree-window.md) · [Testing algorithm](testing-algorithm.md)

Each copy supplies one score for every term. Choose the local axes independently and uniformly from $`X,Y,Z`$ and set

```math
X_i=3^{w_i}\mathbf 1\{\text{every axis matches }P_i\}
\prod_{u\in\mathrm{supp}(P_i)}s_u,
```

where $`w_i`$ is the Pauli weight and $`s_u`$ the measured sign. The weight cancels the probability that the axes match, giving $`\mathbb E_hX_i=\langle P_i\rangle_h`$ as in the local Pauli estimator of [Huang, Kueng, and Preskill](https://doi.org/10.1038/s41567-020-0932-7).

## Score moments from one record

For terms with compatible axes on their overlap, let $`a_{ij}`$ count the shared sites. The basis matches both strings with probability $`3^{-w_i-w_j+a_{ij}}`$. Repeated outcomes square to one and cancel, leaving an outcome for $`P_iP_j`$. Thus

```math
\mathbb E_h[X_iX_j]=3^{a_{ij}}\langle P_iP_j\rangle_h.
```

For disjoint supports, the factor is one. For identical strings, the second moment is $`3^{w_i}`$. If the local axes conflict, the joint matching event is empty and the score product vanishes. For example, $`XX`$ and $`YY`$ commute as operators but require different local axes and their score product is always zero.

These identities also give the operator-valued moments used in the [cluster proof](inverse-degree-window.md#covariance-of-the-local-pauli-scores). When $`0\lt\beta\le c/d`$, it gives

```math
0\preceq\mathrm{Cov}_h(X)\preceq\frac32\,3^k I_M.
```

The correction to the infinite-temperature diagonal $`\mathrm{diag}(3^{w_i})`$ is at most $`3^k/2`$ in operator norm. This estimate depends only on the maximal weight. The overlap degree enters the temperature condition.

## Use in the tester

The [Duhamel covariance](thermal-geometry.md#curvature-is-duhamel-covariance) is a derivative of the log partition function. The measured covariance is controlled directly by its own expansion. For independent score vectors $`X,Y`$ from the two sources, with independent measurement axes, the covariances add:

```math
\mathrm{Cov}(X-Y)=\mathrm{Cov}_h(X)+\mathrm{Cov}_g(Y)\preceq2C_0I_M,
\qquad C_0=2\cdot3^k.
```

This operator estimate bounds the noise in every real direction and supplies the trace-square bound for the quadratic statistic. The [finite suite](../verification/README.md) checks the score moments by complete Born-outcome enumeration on noncommuting menus.
