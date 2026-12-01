# Cellular Automata

MATLAB examples exploring binary cellular automata in one and two spatial dimensions.

The examples include deterministic and probabilistic update rules on a one-dimensional lattice, together with a two-dimensional implementation of Conway's Game of Life.

## Files

| File | Purpose |
| --- | --- |
| [CA.m](CA.m) | Runs a one-dimensional deterministic cellular-automaton experiment and plots its spatiotemporal evolution. The default rule parameter is `r = 110`. |
| [CAfunc.m](CAfunc.m) | Helper function used by `CA.m` to update the lattice from a numerical rule parameter. |
| [CAStocastic.m](CAStocastic.m) | Runs a one-dimensional probabilistic cellular-automaton experiment and plots its spatiotemporal evolution. |
| [CAstocasticfunc.m](CAstocasticfunc.m) | Helper function used by `CAStocastic.m` to apply probabilistic updates. |
| [GameofLife.m](GameofLife.m) | Displays successive generations of a two-dimensional Game of Life simulation. |

## One-dimensional examples

Each cell has a binary state, either 0 or 1. Local updates depend on the cell and its two nearest neighbors.

The scripts use periodic boundary conditions: the first and last cells are neighbors.

In `CA.m`, the parameter `r` specifies the intended deterministic rule. In `CAStocastic.m`, `r` is an eight-entry probability vector, generated randomly by default.

Both scripts allow adjustment of:

- `N`: number of cells.
- `T`: number of generations stored.
- `init_density`: probability that a cell is initially in state 1.
- `r`: deterministic rule parameter or probability vector.

The resulting plots display position along the horizontal axis and generation along the vertical axis.

## Conway's Game of Life

`GameofLife.m` starts from a random binary grid and applies the following rules:

- A living cell survives if it has two or three living neighbors.
- A dead cell becomes alive if it has exactly three living neighbors.
- All other cells are dead in the next generation.

The neighborhood contains the eight surrounding cells. At the grid boundaries, the current implementation uses replicated edge indices.

The default example uses a 50-by-50 grid, an initial living-cell probability of 0.5, and 100 displayed generations.

## Usage

Open this folder in MATLAB and run `CA.m`, `CAStocastic.m`, or `GameofLife.m`.

Keep the helper functions in the same folder or on the MATLAB path.

For reproducible one-dimensional experiments, replace `rng shuffle` with a fixed seed, such as `rng(1)`. For Game of Life, place the seed before the initial grid is generated.

## Implementation note

The one-dimensional update helpers require revision to reproduce standard elementary cellular automata faithfully. The neighborhood encoding must distinguish all eight ordered binary triples, and every update must be computed from an unchanged copy of the previous generation.

Until these changes are made, the default deterministic output should not be interpreted as a verified implementation of Rule 110.

## References

See the [main references](../README.md#references).
