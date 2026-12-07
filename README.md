# Randomized Linear Algebra in Julia

Scientific computing project at **N7** (ENSEEIHT, INP Toulouse), done in pairs with **Victoire Gonnet**. A [Pluto](https://plutojl.org) notebook on accelerating matrix and tensor decompositions with randomized linear algebra (RLA). This is the first notebook, on matrices.

## What it covers

- **Theory**: link between the SVD and the eigenvalues of AᵀA, complexity and memory cost of a Householder QR.
- **Random matrices**: Gaussian and Haar-distributed orthogonal matrices, built from a QR factorization with a sign correction on the diagonal of R.
- **Validation of the randomness**: eigenvalue density against the uniform density 1/2π, and nearest-neighbor spacing distribution against the Wigner surmise. A naive generator fails these checks and the corrected one passes.
- **Low-rank approximation**: my own QR with column pivoting (QRCP) built on Householder reflectors with a tolerance-based rank detection, and a benchmark of time and error on randomized and non-randomized matrices.

## Run it

```julia
using Pluto
Pluto.run(notebook="randomized-linear-algebra.jl")
```

Pluto installs the dependencies listed at the bottom of the notebook (Plots, StatsPlots, Distributions, Tensors, and others). The notebook loads an illustration from `fig/Randomized_scheme.png`, which is not included in this repository, so that one cell will fail until the image is added.

The written answers inside the notebook are in French.
