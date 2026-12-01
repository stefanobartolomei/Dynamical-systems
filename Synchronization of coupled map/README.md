# Synchronization of Coupled Maps

Numerical exploration of synchronization between two identical, symmetrically coupled maps:

$$
x_{n+1}=(1-\gamma)f(x_n)+\gamma f(y_n),
$$

$$
y_{n+1}=\gamma f(x_n)+(1-\gamma)f(y_n),
$$

where $\gamma$ is the coupling strength.

Complete synchronization corresponds to trajectories approaching the invariant diagonal $x_n=y_n$.

## Maps

### Bernoulli map

The examples use the doubling map

$$
f(x)=2x\bmod 1.
$$

### Skew tent map

The skew tent map is defined by

```math
f(x)=
\begin{cases}
\dfrac{x}{p}, & 0\leq x<p,\\
\dfrac{1-x}{1-p}, & p\leq x\leq 1.
\end{cases}
\qquad 0<p<1.
```

The parameter $p$ determines the position of the peak. The symmetric tent map is recovered for $p=1/2$.

## Scripts

| Script | Purpose |
| --- | --- |
| [BernoulliMap.m](BernoulliMap.m) | Simulates two coupled Bernoulli maps at a fixed coupling strength. |
| [BernoulliMap2.m](BernoulliMap2.m) | Compares synchronization errors for several coupling strengths. |
| [SkewTendMap.m](SkewTendMap.m) | Simulates two coupled skew tent maps at a fixed coupling strength. |
| [SkewTendMap2.m](SkewTendMap2.m) | Compares synchronization errors for several coupling strengths in the skew tent model. |

## Diagnostics

Synchronization is examined using the joint trajectory in the $(x,y)$ plane and the evolution of the difference between the two states.

The fixed-coupling scripts plot

$$
v_n=\frac{x_n-y_n}{2}
$$

and $\ln|v_n|$. The coupling-comparison scripts plot the absolute synchronization error $|x_n-y_n|$.

The scripts also print a theoretical coupling threshold derived from linear transverse stability.

## Usage

Open this folder in MATLAB and run the desired script. Adjust the coupling strength, iteration count, and map parameters within the file.

The scripts generate random initial conditions. To reproduce a particular run, replace `rng shuffle` with a fixed seed, such as `rng(1)`.
