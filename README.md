# Dynamical Systems

A collection of MATLAB scripts exploring discrete and continuous nonlinear dynamical systems, with an emphasis on chaotic dynamics and synchronization.

The examples include iterated maps, systems of ordinary differential equations, coupled-map lattices, and cellular automata. Depending on the model, the scripts visualize trajectories, construct bifurcation diagrams, estimate Lyapunov exponents and correlation dimensions, or investigate synchronization as the coupling strength varies.

## Repository contents

| Folder | Contents |
| --- | --- |
| [Logistic Map](Logistic%20Map) | Iteration of the logistic map, bifurcation diagrams, and estimation of the Lyapunov exponent as a function of the control parameter. |
| [Henon Map](Henon%20Map) | Hénon attractor, bifurcation diagrams, Lyapunov exponents, correlation functions, and correlation-dimension estimates. |
| [Lorenz Model](Lorenz%20Model) | Numerical trajectories of the Lorenz system, correlation functions, and correlation-dimension estimates. |
| [Lotka-Volterra Model](Lotka-Volterra%20Model) | Predator–prey dynamics and visualization of the phase-space vector field. |
| [Other Dynamical Systems](Other%20Dynamical%20Systems) | Additional examples, including the Bernoulli map, standard map, Rössler system, Allee effect, and tumor-growth models. |
| [Synchronization of coupled map](Synchronization%20of%20coupled%20map) | Synchronization of two coupled maps, with examples at fixed and varying coupling strengths. |
| [Spatio-Temporal synchronization of coupled maps](Spatio-Temporal%20synchronization%20of%20coupled%20maps) | Spatially extended coupled-map simulations and examples of spatiotemporal synchronization and intermittency. |
| [Cellular Automata](Cellular%20Automata) | Deterministic and stochastic cellular automata, including Conway's Game of Life. |

## Main models

### Logistic map

A one-dimensional discrete system:

$$
x_{n+1}=r x_n(1-x_n).
$$

The scripts explore how the dynamics changes with the parameter $r$, including periodic and chaotic regimes.

### Hénon map

A two-dimensional discrete system:

$$
x_{n+1}=1+y_n-a x_n^2,
\qquad
y_{n+1}=b x_n.
$$

The analysis includes the attractor geometry, Lyapunov exponents, correlation dimension, and parameter-dependent bifurcations.

### Lotka–Volterra model

A continuous predator–prey system, written in rescaled variables as

$$
\dot{x}=K_x x(1-y),
\qquad
\dot{y}=-K_y y(1-x).
$$

The scripts illustrate population evolution and the associated phase-space flow.

### Lorenz system

A three-dimensional continuous system:

$$
\dot{x}=\sigma(y-x),
\qquad
\dot{y}=r x-y-xz,
\qquad
\dot{z}=xy-bz.
$$

The scripts explore its trajectories and attractor geometry through numerical integration and correlation-based diagnostics.

## Synchronization

The synchronization examples investigate how coupling affects the evolution of chaotic maps. For two symmetrically coupled maps, the update equations are

$$
x_{n+1}=(1-\gamma)f(x_n)+\gamma f(y_n),
$$

$$
y_{n+1}=\gamma f(x_n)+(1-\gamma)f(y_n),
$$

where $\gamma$ is the coupling strength.

Examples use Bernoulli and tent-type maps. Additional scripts investigate synchronization in spatially extended coupled-map systems.

## Getting started

The code is written in MATLAB and organized by model.

1. Download or clone the repository.
2. Open MATLAB and set the current folder to the example you want to explore.
3. Review the parameters and initial conditions defined in the selected script.
4. Run the script to generate its numerical results and figures.

Keep any helper functions in the same folder available on the MATLAB path. Model-specific README files provide additional details where available.
