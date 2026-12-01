# Hénon Map

Numerical exploration of the two-dimensional Hénon map:

```math
x_{n+1}=1+y_n-a x_n^2,
\qquad
y_{n+1}=b x_n.
```

The fixed-parameter examples use $a=1.4$ and $b=0.3$ to explore the Hénon attractor. Additional scripts vary $a$ while keeping $b=0.3$.

The calculations investigate trajectory geometry, sensitivity to perturbations, temporal correlations, and changes in the dynamics as the control parameter varies.

## Scripts

| Script | Purpose |
| --- | --- |
| [HenonMap.m](HenonMap.m) | Iterates the map and plots its trajectory in the $(x,y)$ plane. |
| [LyapunovExp.m](LyapunovExp.m) | Implements tangent-space estimates of the two Lyapunov exponents and reports a Kaplan–Yorke dimension estimate. |
| [LLE.m](LLE.m) | Estimates the largest Lyapunov exponent as a function of $a$, with $b$ fixed. |
| [Bifurcationdiagram.m](Bifurcationdiagram.m) | Plots late-time values of $x_n$ as a function of $a$, with $b$ fixed. |
| [CorrelationF.m](CorrelationF.m) | Computes a time-lag correlation function for $x_n$. |
| [CorrelationDimGP.m](CorrelationDimGP.m) | Estimates the correlation dimension using a Grassberger–Procaccia correlation-sum calculation. |

## Dynamical and geometric diagnostics

A positive largest Lyapunov exponent indicates exponential sensitivity to small perturbations along the sampled trajectory.

For two Lyapunov exponents satisfying $\lambda_1>0>\lambda_2$ and $\lambda_1+\lambda_2<0$, the Kaplan–Yorke dimension estimate is

```math
D_{\mathrm{KY}}=1+\frac{\lambda_1}{|\lambda_2|}.
```

The correlation dimension is estimated independently from the scaling

```math
C(\varepsilon)\propto\varepsilon^{D_2},
```

where $C(\varepsilon)$ measures the fraction of pairs of trajectory points separated by less than $\varepsilon$.

These diagnostics describe different aspects of the dynamics. In particular, $D_2$ and $D_{\mathrm{KY}}$ are distinct dimension estimates and should be identified explicitly when reporting results.

## Usage

Open this folder in MATLAB and run the desired script.

Start with `HenonMap.m` to visualize the attractor. Use `LLE.m` and `Bifurcationdiagram.m` to investigate parameter dependence, and the correlation scripts to explore temporal and geometric properties.

Parameters, initial conditions, iteration counts, and fitting ranges are defined within each file. Check convergence with trajectory length and, for the correlation dimension, the selected scaling interval before reporting quantitative estimates.

## References

See the [main references](../README.md#references).
