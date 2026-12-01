# Logistic Map

Numerical exploration of the logistic map:

$$
x_{n+1}=r x_n(1-x_n).
$$

For $0\leq r\leq4$, the interval $[0,1]$ is invariant. Varying $r$ produces fixed points, periodic orbits, period-doubling bifurcations, and chaotic regimes.

## Scripts

| Script | Purpose |
| --- | --- |
| [LogisticMap.m](LogisticMap.m) | Plots cobweb diagrams and time series for selected values of $r$. |
| [LyapunovExp.m](LyapunovExp.m) | Estimates the Lyapunov exponent as a function of $r$, discarding an initial transient. |
| [Bifurcationdiagram.m](Bifurcationdiagram.m) | Plots the final iterate of a trajectory for each sampled value of $r$, providing a numerical visualization of the bifurcation structure. |

The control parameter is denoted by $r$ here; some scripts use the variable name `a` for the same parameter.

## Lyapunov exponent

For a trajectory of the map, the Lyapunov exponent is estimated from

$$
\lambda(r)\simeq
\frac{1}{M}\sum_{n=n_0}^{n_0+M-1}
\ln\left|r(1-2x_n)\right|,
$$

where $n_0$ specifies the discarded transient and $M$ is the number of retained iterations.

A positive exponent indicates exponential sensitivity to small perturbations along the sampled trajectory.

## Usage

Open this folder in MATLAB and run the desired script. Parameters, initial conditions, and iteration counts are defined within each file.

Start with `LogisticMap.m` to visualize individual trajectories, then use the other scripts to explore parameter dependence.
