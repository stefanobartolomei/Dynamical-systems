# Lotka–Volterra Model

Numerical exploration of predator–prey dynamics using the Lotka–Volterra equations in rescaled population variables:

$$
\dot{x}=K_1x(1-y),
\qquad
\dot{y}=-K_2y(1-x).
$$

Here, $x$ and $y$ represent the rescaled prey and predator populations. The positive parameters $K_1$ and $K_2$ determine the prey growth rate and predator decay rate in the absence of their interaction partners.

The examples use $K_1=0.2$ and $K_2=0.3$. In the positive quadrant, the coexistence equilibrium $(1,1)$ is surrounded by closed orbits representing population oscillations.

## Files

| File | Purpose |
| --- | --- |
| [LotkaVolterra.m](LotkaVolterra.m) | Integrates several trajectories using a fourth-order Runge–Kutta method, plots them over the phase-space vector field, and displays population time series for the final trajectory. |
| [campo_LotkaVolterra.m](campo_LotkaVolterra.m) | Helper function that plots the vector field and marks the equilibria $(0,0)$ and $(1,1)$. |

## Usage

Keep both files in the same folder and run `LotkaVolterra.m` from MATLAB. The script calls `campo_LotkaVolterra(K1,K2)` automatically.

Adjust the rates, time step, number of integration steps, and number of trajectories within the script.

Initial populations are selected randomly. To reproduce a particular run, replace `rng shuffle` with a fixed seed, such as `rng(1)`.

## References

See the [main references](../README.md#references).
