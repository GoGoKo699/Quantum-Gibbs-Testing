# Thermal geometry and the observable separation

[Project overview](../README.md) · [Model and main result](model.md) · [Measurement covariance](covariance-bound.md)

The equality tester measures only the specified Hamiltonian terms. This page shows why those observables detect a global trace-norm separation between two states in the promised high-temperature Gibbs family. The [Pauli cluster estimate](inverse-degree-window.md) supplies uniform curvature throughout the inverse-degree window. The argument below turns that estimate into a separation guarantee.

## Family and conventions

Let $`P_1,\ldots,P_M\in\{I,X,Y,Z\}^{\otimes n}`$ be distinct nonidentity Pauli strings, with $`M\ge1`$ and weight at most $`k\ge1`$. For $`h\in[-1,1]^M`$, define

**(1)**

```math
H_h=\sum_{a=1}^M h_aP_a,
\qquad Z_h=\mathrm{Tr}e^{-\beta H_h},
\qquad \rho_h=\frac{e^{-\beta H_h}}{Z_h},
\qquad L(h)=\log Z_h.
```

All logarithms in this page are natural. The norm $`\|\rho-\sigma\|_1`$ is the **unhalved** trace norm. The convention sometimes called trace distance is half this quantity.

Join distinct menu terms when their supports intersect. Let $`\Delta`$ be a supplied upper bound on the maximum degree of this graph and write $`d=\Delta+1`$. Throughout, assume

**(2)**

```math
0\lt \beta\le\beta_0,
\qquad
\beta_0=\frac{1}{2e(4e^2+1)(\Delta+1)}.
```

The observable vector is

**(3)**

```math
\mu(h)_a=\mathrm{Tr}(\rho_hP_a).
```

Neither the coefficients nor the partition function need to be computed by the tester. They specify the statistical promise used in the proof.

## Uniform Hessian bound

The interaction moment vector in (3) is the gradient of the log partition function up to its temperature factor.

**(4)**

```math
\nabla_h L(h)=-\beta\mu(h),\qquad
J(h)=\nabla_h\mu(h),\qquad
\nabla_h^2L(h)=-\beta J(h).
```

The [Pauli cluster estimate](inverse-degree-window.md#log-partition-curvature) gives

**(5)**

```math
\frac{\beta^2}{2}I_M
\preceq \nabla_h^2L(h)
\preceq \frac{3\beta^2}{2}I_M
```

throughout the coefficient cube and the temperature window (2). It improves the sufficient inverse-degree dependence of the earlier Haah–Kothari–Tang estimate. For disjoint supports the partition function factors as $`Z_h=2^n\prod_a\cosh(\beta h_a)`$, so the diagonal entries are $`\beta^2\mathrm{sech}^2(\beta h_a)`$. The general cluster estimate also covers that case.

## Curvature is Duhamel covariance

To identify the matrix controlled by (5), take a real vector $`v`$, let

```math
A_v=\sum_a v_aP_a,
\qquad
\bar A_v=A_v-\mathrm{Tr}(\rho_hA_v)I.
```

The derivative of the matrix exponential in direction $`A_v`$ is

**(6)**

```math
\left.\frac{d}{dt}e^{-\beta(H_h+tA_v)}\right|_{t=0}
=-\beta\int_0^1 e^{-(1-s)\beta H_h}A_v e^{-s\beta H_h}\,ds.
```

Taking its trace yields the first identity in (4). Differentiating once more, including the derivative of the normalizing partition function, yields

**(7)**

```math
v^{\mathsf T}\nabla_h^2L(h)v
=\beta^2\int_0^1
\mathrm{Tr}\!\left(\rho_h^{1-s}\bar A_v\rho_h^s\bar A_v\right)\,ds.
```

The integral is the centered Duhamel covariance. Equation (5) therefore bounds it between $`\|v\|_2^2/2`$ and $`3\|v\|_2^2/2`$. The [measurement covariance proof](covariance-bound.md) controls the actual score noise by a separate moment expansion.

## A uniform bound along the coefficient segment

Take any two admissible coefficient vectors $`h,g\in[-1,1]^M`$. Set

**(8)**

```math
v=h-g,
\qquad \delta=\mu(h)-\mu(g),
\qquad
K=\int_0^1\nabla^2L(g+tv)\,dt.
```

The cube is convex, so $`g+tv\in[-1,1]^M`$ at every $`t\in[0,1]`$. The same menu, overlap degree, coefficient bound, and temperature condition therefore apply throughout this integral. The fundamental theorem of calculus and (4) give the exact matrix identity

**(9)**

```math
-\beta\delta=Kv.
```

Integrating (5) preserves the semidefinite bounds:

**(10)**

```math
\frac{\beta^2}{2}I_M\preceq K\preceq\frac{3\beta^2}{2}I_M.
```

In particular, $`K`$ is invertible, and

**(11)**

```math
\frac{\beta}{2}\|h-g\|_2
\le\|\mu(h)-\mu(g)\|_2
\le\frac{3\beta}{2}\|h-g\|_2.
```

The integral in (8) is essential to the statement: all coordinates are controlled by one symmetric positive matrix. No assertion that different coordinatewise mean-value points coincide is required.

## Relative entropy converts moments to global trace norm

For full-rank states define

```math
D(\rho\|\sigma)=\mathrm{Tr}\bigl[\rho(\log\rho-\log\sigma)\bigr],
\qquad
D_{\mathrm{sym}}(\rho,\sigma)=D(\rho\|\sigma)+D(\sigma\|\rho).
```

Finite-temperature Gibbs states are full rank. Substituting $`\log\rho_h=-\beta H_h-L(h)I`$ gives

**(12)**

```math
\begin{aligned}
D(\rho_h\|\rho_g)
&=-\beta(h-g)\cdot\mu(h)+L(g)-L(h),\\
D_{\mathrm{sym}}(\rho_h,\rho_g)
&=-\beta(h-g)\cdot\bigl(\mu(h)-\mu(g)\bigr).
\end{aligned}
```

These are exact exponential-family identities and hold also for noncommuting Hamiltonian terms. Using (9)–(10),

**(13)**

```math
\begin{aligned}
D_{\mathrm{sym}}(\rho_h,\rho_g)
&=v^{\mathsf T}Kv\\
&=\beta^2\delta^{\mathsf T}K^{-1}\delta\\
&\le2\|\delta\|_2^2.
\end{aligned}
```

Quantum Pinsker's inequality with natural logarithms reads

**(14)**

```math
D(\rho\|\sigma)\ge\frac12\|\rho-\sigma\|_1^2.
```

One way to check this normalization is to measure the projector onto the positive part of $`\rho-\sigma`$. The difference of the resulting binary success probabilities is $`\|\rho-\sigma\|_1/2`$. Relative entropy cannot increase under this measurement, by [Lindblad's data-processing theorem](https://doi.org/10.1007/BF01609396). Binary relative entropy satisfies $`D_{\mathrm{bin}}(p\|q)\ge2(p-q)^2`$: its second derivative with respect to $`p`$ is $`1/[p(1-p)]\ge4`$, and its value and first derivative vanish at $`p=q`$. This proves (14); boundary probabilities follow by continuity.

Apply (14) in both orders and then (13):

**(15)**

```math
\boxed{
\|\rho_h-\rho_g\|_1^2
\le D_{\mathrm{sym}}(\rho_h,\rho_g)
\le2\|\mu(h)-\mu(g)\|_2^2.
}
```

Equivalently,

**(16)**

```math
\|\rho_h-\rho_g\|_1\le\sqrt2\,\|\mu(h)-\mu(g)\|_2.
```

Thus a trace-norm separation of at least $`\epsilon`$ forces squared observable separation at least $`\epsilon^2/2`$. Exact equality gives zero observable separation. These are precisely the two implications used by the [testing algorithm](testing-algorithm.md).

## Scope of the implication

Both states in (15) must belong to the stated family. For an arbitrary state outside that family, equality of the selected local moments need not imply equality to a Gibbs state. The result therefore compares two promised Gibbs sources; it does not test the thermal promise itself.

The estimate controls trace norm from observable separation. It does not give a dimension-independent converse of the form $`\|\mu(h)-\mu(g)\|_2\le C\|\rho_h-\rho_g\|_1`$, and the tester does not assert constant-gap tolerant testing in trace norm. The elementary coordinatewise converse only yields $`\|\mu(h)-\mu(g)\|_2\le\sqrt M\|\rho_h-\rho_g\|_1`$.

The identity term has been excluded to remove the scalar ambiguity in the Hamiltonian. Indeed, if $`\rho_h=\rho_g`$, their logarithms show $`H_h-H_g`$ is scalar; tracelessness and Pauli orthogonality force $`h=g`$. The proof does not assume that the Hamiltonians commute, have a spatial lattice, or possess a spectral gap.

## Source attribution

- Jeongwan Haah, Robin Kothari, and Ewin Tang, *Optimal learning of quantum Hamiltonians from high-temperature Gibbs states*, [arXiv:2108.04842v3](https://arxiv.org/pdf/2108.04842v3): the earlier uniform high-temperature Hessian theorem.
- Göran Lindblad, *Completely positive maps and entropy inequalities*, *Communications in Mathematical Physics* **40**, 147–151 (1975), [doi:10.1007/BF01609396](https://doi.org/10.1007/BF01609396): quantum relative-entropy data processing, used in the standard Pinsker argument.

The Gibbs relative-entropy identities and Pinsker inequality are inherited tools. The [inverse-degree proof](inverse-degree-window.md) credits the spanning-tree estimate used to strengthen the earlier sufficient curvature window.
