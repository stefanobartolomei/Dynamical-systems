# Spatiotemporal Synchronization and Intermittency

Numerical exploration of synchronization between two replicas of a one-dimensional coupled-map lattice, together with a separate example of spatiotemporal intermittency.

Each lattice contains $L$ sites and evolves in discrete time with periodic boundary conditions.

## Coupled replicas

Spatial coupling first forms a local average within each replica:

```math
\widetilde{x}_i^n
=(1-\varepsilon)x_i^n
+\frac{\varepsilon}{2}
\left(x_{i-1}^n+x_{i+1}^n\right),
```

with an analogous expression for $\widetilde{y}_i^n$.

The local map is then applied, followed by symmetric coupling between replicas:

```math
x_i^{n+1}
=(1-\gamma)f(\widetilde{x}_i^n)
+\gamma f(\widetilde{y}_i^n),
```

```math
y_i^{n+1}
=(1-\gamma)f(\widetilde{y}_i^n)
+\gamma f(\widetilde{x}_i^n).
```

The parameter $\varepsilon$ controls spatial coupling within each replica, while $\gamma$ controls coupling between the replicas.

## Scripts

| Script | Purpose |
| --- | --- |
| [BernoulliMap.m](BernoulliMap.m) | Simulates two coupled replicas using the Bernoulli map $f(z)=2z\bmod1$. Plots a thresholded synchronization-error field and its spatial average. |
| [Tendmap.m](Tendmap.m) | Simulates two coupled replicas using the piecewise local map defined in the file. Plots the synchronization-error field and its spatial average. |
| [CMLintermittancy.m](CMLintermittancy.m) | Simulates a single lattice with a piecewise map containing an identity branch for $z\geq1$. Plots its spatiotemporal evolution and the fraction of sites satisfying $x_i>1$. |

## Synchronization diagnostics

The local synchronization error is

$$
W_i(n)=|x_i^n-y_i^n|,
$$

and its spatial average is

$$
\rho(n)=\frac{1}{L}\sum_{i=1}^{L}W_i(n).
$$

Synchronization between replicas corresponds to $\rho(n)$ approaching zero. The synchronized replicas may retain a nonuniform spatial pattern.

## Usage

Open this folder in MATLAB and run the desired script.

Adjust `L`, `T`, `epsilon`, and, for the two-replica examples, `gamma` within the selected file. The local map is also defined within each script.

Initial conditions are random. Replace `rng shuffle` with a fixed seed, such as `rng(1)`, to reproduce a particular run.

## References

See the [main references](../README.md#references).
