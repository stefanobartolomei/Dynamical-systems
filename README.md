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

## Getting started

The code is written in MATLAB (tested release **R2024b**) and organized by model.

1. Download or clone the repository.
2. Open MATLAB and set the current folder to the example you want to explore.
3. Review the parameters and initial conditions defined in the selected script.
4. Run the script to generate its numerical results and figures.

Keep any helper functions in the same folder available on the MATLAB path. Model-specific README files provide additional details where available.

## References

- S. H. Strogatz,
  *Nonlinear Dynamics and Chaos: With Applications to Physics, Biology, Chemistry, and Engineering*,
  3rd edition, Chapman & Hall/CRC (2024).
  [Publisher](https://www.routledge.com/Nonlinear-Dynamics-and-Chaos/Strogatz/p/book/9780367026509)

- M. Cencini, F. Cecconi, and A. Vulpiani,
  *Chaos: From Simple Models to Complex Systems*,
  World Scientific (2010).
  [DOI](https://doi.org/10.1142/7351)

### Software

- The MathWorks, Inc., *MATLAB*, Release R2024b,
  Natick, Massachusetts (2024).
  [Website](https://www.mathworks.com/products/matlab.html).

## Citation

If you use the code, notebooks, or results provided in this repository
in your research, please cite this work as follows:

> S. Bartolomei, *Numerical Studies of Nonlinear Dynamical Systems and Chaos*,
> GitHub repository (2026).
> https://github.com/stefanobartolomei/Dynamical-systems

### BibTeX

```bibtex
@misc{Bartolomei2026DynamicalSystems,
  author       = {Bartolomei, Stefano},
  title        = {Numerical Studies of Nonlinear Dynamical Systems and Chaos},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/stefanobartolomei/Dynamical-systems}
}
```
