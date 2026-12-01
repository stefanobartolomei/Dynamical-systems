# Lorenz Model

Numerical exploration of the Lorenz system:

$$
\dot{x}=\sigma(y-x),
\qquad
\dot{y}=rx-y-xz,
\qquad
\dot{z}=xy-bz.
$$

The examples use the parameters $\sigma=10$, $r=28$, and $b=8/3$ to explore chaotic trajectories and the geometry of the Lorenz attractor.

## Scripts

| Script | Purpose |
| --- | --- |
| [Lorenz.m](Lorenz.m) | Integrates the equations using MATLAB's `ode23` solver and plots the trajectory in three-dimensional phase space. |
| [CorrelationF.m](CorrelationF.m) | Generates a trajectory using an explicit midpoint scheme and computes a time-lag correlation function for $x$. |
| [CorrelationDimGP.m](CorrelationDimGP.m) | Generates a trajectory and estimates its correlation dimension using a Grassberger–Procaccia correlation-sum calculation. |

## Correlation dimension

The correlation-dimension calculation examines the scaling

$$
C(\varepsilon)\propto\varepsilon^{D_2},
$$

where $C(\varepsilon)$ measures the fraction of pairs of sampled trajectory points separated by less than $\varepsilon$.

The slope of a fitted scaling interval provides a numerical estimate of $D_2$. The estimate depends on the integration scheme, sampling, trajectory length, and fitting interval.

## Usage

Open this folder in MATLAB and run the desired script.

Start with `Lorenz.m` to visualize the attractor. Use the other scripts to explore temporal correlations and attractor geometry.

Parameters, initial conditions, integration settings, and fitting ranges are defined within each file. The scripts use different integration schemes, so review their settings when comparing results.

## References

See the [main references](../README.md#references).
