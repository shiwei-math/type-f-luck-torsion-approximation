# Torsion approximation for groups of type F and closed nonaspherical manifolds

**Shiwei Chen** | Nanjing Tech University, Nanjing 211816, China

[zabc@njtech.edu.cn](mailto:zabc@njtech.edu.cn) | [ORCID 0009-0001-2523-700X](https://orcid.org/0009-0001-2523-700X)

[Read the paper](main.pdf) | [TeX source](main.tex) | [Citation](CITATION.cff) | [DOI 10.5281/zenodo.25780094](https://doi.org/10.5281/zenodo.25780094) | [GitHub](https://github.com/shiwei-math/type-f-luck-torsion-approximation)

## Overview

This repository contains the standalone LaTeX source and compiled 37-page PDF for *Torsion approximation for groups of type F and closed nonaspherical manifolds* (December 30, 2026). The proofs use the cited literature and require no numerical computation or finite-search certificate.

Let $`G`$ be a residually finite group with a finite classifying space $`Z = BG`$, and write $`a = \log 2`$. For a finite-index normal subgroup $`N \lhd G`$ of index $`I_N = [G:N]`$ (and $`I_i = [G:N_i]`$ along a chain), put $`\tau_j(N) = \log|\operatorname{Tor} H_j(N;\mathbb Z)|`$, and define the normalized signed integral homology log-torsion and normalized cellular log-torsion on the lifted CW structure of $`Z_N = N \backslash \widetilde Z`$:

```math
T(N) = \frac{1}{I_N}\sum_j (-1)^j \tau_j(N),
\qquad
C_Z(N) = -\frac{1}{I_N}\sum_j (-1)^j \log\det\nolimits^{+} d_j(Z_N;\mathbb R).
```

## Main results

- **Theorem A (Concentration in degree three):** There exists a residually 3 group $`G_1 \le \mathrm{GL}_n(\mathbb Z)`$ with a finite classifying space $`Z_1`$ whose universal cover is det-L²-acyclic with $`\rho^{(2)}(G_1) = -a`$, together with a pro-3 cofinal normal residual chain $`(N_i)`$ of 3-power index such that $`\tau_j(N_i)/I_i = \mathbf 1_{\{j=3\}} c_i a + o(1)`$ and $`C_{Z_1}(N_i) = -c_i a + o(1)`$, where $`c_i = 1/4`$ for odd $`i`$ and $`c_i = 3/4`$ for even $`i`$. Both parity subchains converge to distinct limits $`(-a/4, -a/4)`$ and $`(-3a/4, -3a/4)`$, refuting both the limit and degreewise-limsup formulations.

- **Theorem B (A uniform gap):** There exists a residually finite group $`G_U`$ of type F, det-L²-acyclic with $`\rho^{(2)}(G_U) = -a`$, such that **every** descending normal residual chain $`(N_i)`$ satisfies

  ```math
  -\frac{a}{4} \le \liminf_i T(N_i) \le \limsup_i T(N_i) \le 0
  ```

  with $`\tau_j(N_i)/I_i \to 0`$ for all $`j \ne 3`$, keeping every integral accumulation value at least $`3a/4`$ away from $`\rho^{(2)}(G_U)`$. Moreover, a profinitely cofinal normal residual chain attains $`(T, C_{Z_U}) \to (-a/4, -a/4)`$.

- **Theorem C (Joint cluster sets):** There exists a fixed residually finite group $`G_K`$ of type F, det-L²-acyclic with $`\rho^{(2)}(G_K) = -a`$, such that for **every** finite-index normal subgroup $`M_0 \lhd G_K`$ and **every** nonempty closed subset $`E \subseteq [-a, 0]^2`$, there is a profinitely cofinal normal residual chain with $`N_1 \le M_0`$ and

  ```math
  \operatorname{Clust}\big(T(N_i), C_{Z_K}(N_i)\big) = E.
  ```

  In particular, the off-diagonal corners $`\{(0, -a)\}`$ and $`\{(-a, 0)\}`$ decouple signed integral torsion and cellular torsion on the exact same covers of one finite classifying space.

- **Theorem D (Integral representations and exclusions):** Explicit $`\mathrm{GL}_n(\mathbb Z)`$ reflection embeddings cover $`G_1`$ and a fixed six-factor type F group realizing every nonempty closed $`E \subseteq [-a, 0]^2`$ along normal residual chains (missing a quotient of order two). By contrast, $`G_U`$ and $`G_K`$ are nonlinear over every field, and none of these examples containing the integral Heisenberg group embeds in a CAT(0), hyperbolic, or virtually compact special group.

- **Corollary E (Closed smooth manifolds):** Taking the odd-dimensional boundary of an even-dimensional smooth thickening yields a closed connected oriented smooth nonaspherical manifold $`M`$ with $`\pi_1 M = G_K`$ and analytic L²-torsion $`-2a`$ such that, for every $`M_0, E`$ as in Theorem C and every fixed Riemannian metric on $`M`$ lifted to the covers, the chains of Theorem C realize the doubled joint cluster set $`2E \subseteq [-2a, 0]^2`$ for $`(\rho^{\mathbb Z}(M_{N_i})/I_i, \log T_{\mathrm{an}}(M_{N_i})/I_i)`$. It also yields a closed smooth nonaspherical manifold with fundamental group $`G_U`$ whose normalized signed integral accumulation values lie in $`[-a/2, 0]`$ along every normal residual chain.

## Scope and related work

- The closed aspherical manifold conjectures of Lück (Conjecture 1.12), Kirstein–Kremer–Lück (Conjectures 6.8 and 6.11), and Hughes–Lück (Conjecture 1.1) remain open here.
- Section 14 gives detailed primary-source comparisons with prior and concurrent work, including D'Ambrosio (Nth Research Collective, Hexagon 2612.11950v1 / Zenodo 25776948, compact special and integral linear cofinal normal degree-two homological torsion cluster sets and a closely overlapping cyclic-product comparison), requirebuzz (joint finite-quotient normalized log pseudodeterminants in finitely generated residually finite large groups), Requirebuzz (diagonal manifold triples and graph-wreath Novikov–Shubin realizations), Kammeyer, He–Jian, Yifeng Li, and Ganz.

## Build and integrity

Compile the self-contained TeX source (inline bibliography, 54 references; portable across pdfLaTeX and Tectonic) with either engine:

```sh
pdflatex main.tex
# or
tectonic main.tex
```

The disclosure of generative AI assistance appears before the references on page 35.

[SHA256SUMS.txt](SHA256SUMS.txt) records the SHA-256 digests of all tracked files except the manifest itself:

```sh
sha256sum -c SHA256SUMS.txt
```

Check the manifest before rebuilding (using LF line endings, e.g. `core.autocrlf=false`). A local rebuild can change PDF metadata and hence the PDF digest.

## License

[MIT](LICENSE) | Copyright (c) 2026 Shiwei Chen.
