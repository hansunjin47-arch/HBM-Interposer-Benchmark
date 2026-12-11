# Case 1 instances

Five synthetic interposer placement and routing instances built to the Case 1 conditions: 902 signals in 5 groups, 4 routing layers, 5 µm grid, 12,500 × 12,500 µm layout. The instances share the same parameters and differ only in the random seed (1–5), which changes the base bump locations.

## Problem

Each signal starts at a fixed base bump on L1 and ends at a PKG bump on L4. Via1 connects L1 to L2, via2 connects L2 to L3, and via3 connects L3 to L4. The task is to assign each signal to a PKG bump, place its vias (IPP), and route it through the layers (MIRP).

## Files

Each `instance_case1_{1..5}/` folder contains:

| File | Content |
|---|---|
| `case1_N.yaml` | Layout, dimensions, spacing rules, groups and constraints |
| `base_bump.csv` | Base bumps on L1: `group`, `base_id`, `base_x`, `base_y`. `G1`–`G5` are the signals (groups 1–5); `dummy` rows are dummy bumps |
| `pkg_bump_candidate.csv` | Candidate PKG bumps on L4: `pkg_id`, `pkg_x`, `pkg_y`. Candidates left unassigned become dummy bumps |
| `base_bump.png`, `pkg_bump_candidate.png` | Plots of the two csv files |

Coordinates are bump centers in µm.

## Constraints per group

| Group | Signals | Max. Dev |
|---|---:|---:|
| G1 | 172 | 10% |
| G2 | 682 | 10% |
| G3 | 5 | 5% |
| G4 | 41 | 15% |
| G5 | 2 | 10% |

Dev = (max − min) / min of the signal wirelengths in a group. L1 and L3 are power/ground reference planes; each may carry at most 20% of the total wirelength.
