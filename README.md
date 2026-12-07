# Randomized Linear Algebra in Julia

Scientific computing project at **N7** (ENSEEIHT, INP Toulouse), done in pairs with **Victoire Gonnet**. Two [Pluto](https://plutojl.org) notebooks on accelerating matrix and tensor decompositions with randomized linear algebra (RLA).

| Part | Notebook | Topic |
|---|---|---|
| 1 | `randomized-linear-algebra.jl` | Random matrices, QR with column pivoting, low-rank approximation of matrices |
| 2 | `tensor-low-rank-approximation.jl` | Tucker tensors, HOSVD / ST-HOSVD low-rank approximation, randomized variant |

## What it covers

- **Theory**: link between the SVD and the eigenvalues of AᵀA, complexity and memory cost of a Householder QR.
- **Random matrices**: Gaussian and Haar-distributed orthogonal matrices, built from a QR factorization with a sign correction on the diagonal of R.
- **Validation of the randomness**: eigenvalue density against the uniform density 1/2π, and nearest-neighbor spacing distribution against the Wigner surmise. A naive generator fails these checks and the corrected one passes.
- **Low-rank approximation**: my own QR with column pivoting (QRCP) built on Householder reflectors with a tolerance-based rank detection, and a benchmark of time and error on randomized and non-randomized matrices.

## Part 2: tensors

- **Tucker format**: a `TuckerTensor` type (core tensor `G` and factor matrices `U`), with the operations of the format: mode-n product, matricization, `full`, orthogonalization and addition.
- **Low-rank approximation**: `tensor_lra`, a truncated ST-HOSVD. For each mode, an SVD of the matricized core, a rank chosen from a local tolerance `tol/√order` relative to the norm of the singular values, and a projection of the core.
- **Randomized variant**: `randomized_tensor_lra` runs the SVD on a Gaussian sketch of each unfolding instead of the unfolding itself.
- **Evaluation**: reconstruction error, compression of the core and speedup of the randomized version, on tensors built with a known low rank.

The written answers are in French. The code has been written from the structure of the assignment; run the notebook in Pluto to get the figures and timings on your machine.

## Run it

```julia
using Pluto
Pluto.run(notebook="randomized-linear-algebra.jl")      # part 1
Pluto.run(notebook="tensor-low-rank-approximation.jl")  # part 2
```

Pluto installs the dependencies listed at the bottom of the notebook (Plots, StatsPlots, Distributions, Tensors, and others). The notebooks load their illustrations from `fig/`, included in this repository.

The written answers inside the notebook are in French.

## Reference

T. G. Kolda and B. W. Bader, [*Tensor Decompositions and Applications*](https://doi.org/10.1137/07070111X), SIAM Review, 51(3), 2009. Background reading on the CP and Tucker decompositions, which the tensor part of the project builds on.
