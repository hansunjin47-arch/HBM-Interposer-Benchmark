# Case 1 instances

Five synthetic placement and routing instances built to the industrial Case 1 conditions: 902 nets in 5 groups, 4 routing layers, 12,500 × 12,500 µm layout, 5 µm grid. The instances share the same parameters and differ only in the random seed (1–5), which changes the micro bump locations.

## Files

Each `instance_case1_{1..5}/` folder contains:

| File | Content |
|---|---|
| `input_case1_N.yaml` | Problem parameters: layout, component sizes, spacing rules, groups and constraints |
| `micro_bump.csv` | Fixed micro bumps: `group`, `micro_id`, `micro_x`, `micro_y`. Rows with `group = dummy` are dummy bumps (obstacles); the other 902 rows are the nets, named `<group>_<micro_id>` (e.g. `G1_0001`) |
| `C4_candidate.csv` | Candidate C4 bump positions: `candidate_id`, `C4_x`, `C4_y` |
| `micro_bump.png`, `C4_candidate.png` | Plots of the two csv files |

Coordinates are bump centers in µm. Layers are numbered from the C4 side: M1 is the bottom (C4) layer and M4 is the top (micro bump) layer.

## Groups

| Group | Nets | Max. length skew, (max − min) / min |
|---|---:|---:|
| G1 | 172 | 10% |
| G2 | 682 | 10% |
| G3 | 5 | 5% |
| G4 | 41 | 15% |
| G5 | 2 | 10% |

On M2 and M4, the routing length may not exceed 20% of the total routing length.
