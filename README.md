# Case 1-scale synthetic benchmarks with ground vias

Five synthetic instances for multi-layer interposer placement and routing, used in Section V-D-1 ("Case 1 Scale Benchmarks with Dense Obstacles") of

> Y. E. Kim, S. J. Han, B.-I. Kim, D. G. Choi, H. K. Kim, and J. R. Kim, "A Two-Stage Placement and Routing Framework for HBM Interposer Design," submitted to *IEEE Trans. Comput.-Aided Design Integr. Circuits Syst.*

The original Case 1 is confidential industrial data. These instances have the same scale and group configuration (902 signals in 5 groups) and differ only in the positions of the signal blocks. Each instance also contains 15,129 fixed ground vias between L2 and L3.

The solutions reported in Table VII of the paper are in `solutions/`.

## Problem

The interposer has four routing layers, L1 to L4. Each signal starts at a fixed base bump on L1 and ends at a PKG bump on L4:

```
base bump (L1) → via1 → L2 → via2 → L3 → via3 → L4 → PKG bump
```

The task is to

1. **Placement (IPP):** assign each signal to one PKG bump candidate (each candidate takes at most one signal) and place its via1, via2 and via3.
2. **Routing (MIRP):** route each signal on L1 to L4 between its bump and vias.

PKG bump candidates left unassigned are treated as dummy bumps.

## Constraints

All values are in µm. `problem.yaml` lists the same values in machine-readable form.

**Routing grid.** Octagonal grid with a 5 µm unit that allows eight directions, including diagonals. Sharp 90° turns are prohibited.

**Sizes and clearances**

| Element | Value |
|---|---:|
| Base bump diameter | 25 |
| Via diameter | 20 |
| PKG bump diameter | 50 |
| Line width | 5 |
| Minimum element-to-element clearance | 5 |
| Line-to-line clearance | 15 |

**Center-to-center spacing**

| Pair | Minimum distance |
|---|---:|
| Via – via | 25 |
| Via – base bump | 27.5 |
| Via – PKG bump | 40 |
| Via – line | 17.5 |
| Base bump – line | 20 |
| PKG bump – line | 32.5 |
| Line – line | 20 |

Overlap is prohibited, except for vertically aligned vias of the same signal. Dummy base bumps count as base bumps, and dummy PKG bumps count as PKG bumps.

**Ground vias.** Each ground via spans L2 and L3. Signal vias (via1, via2 and via3) must stay at least 25 µm from a ground via center (via – via rule). Lines on L2 and L3 must stay at least 17.5 µm from a ground via center (via – line rule).

**Length matching.** Let TW_i be the total wirelength of signal i over all layers. Within each group g, TW_i ≤ σ_g · TW_i' for all signals i and i' in the group. Equivalently, Dev = (max TW − min TW) / min TW ≤ σ_g − 1.

| Group | Signals | σ_g | Max. Dev |
|---|---:|---:|---:|
| group1 | 172 | 1.05 | 5% |
| group2 | 682 | 1.05 | 5% |
| group3 | 5 | 1.05 | 5% |
| group4 | 41 | 1.10 | 10% |
| group5 | 2 | 1.10 | 10% |

**L1 and L3 routing limit.** L1 and L3 serve mainly as power/ground reference planes. The routing length of each signal on each of these layers is limited to 300 µm.

**Evaluation.** Solutions are compared by completion (share of signals fully routed), Dev of each group, total wirelength (WL) and total number of bends.

## Files

```
problem.yaml                      shared parameters (sizes, spacing, groups, limits)
instances/instance_case1_{1..5}/
    base_bump.csv                 base bumps on L1
    pkg_bump_candidate.csv        PKG bump candidates on L4
    ground_via.csv                ground vias between L2 and L3
    layout.png                    plot of the three files
solutions/instance_case1_{1..5}/
    placement.csv                 PKG bump assignment and via locations of each signal
    routing.csv                   routing path of each signal on L1 to L4
```

Coordinates are centers in µm. The layout spans −6,250 to 6,250 µm in x and y, with the origin at its center.

| File | Columns |
|---|---|
| `base_bump.csv` | `signal`, `group`, `x`, `y`. `group` is `group1`–`group5` for signals and `dummy` for dummy bumps (whose `signal` is empty). |
| `pkg_bump_candidate.csv` | `pkg_id`, `x`, `y` |
| `ground_via.csv` | `gv_id`, `x`, `y`, `diameter`, `layer_from`, `layer_to` |

| | Instances 1–5 |
|---|---|
| Signals | 902 (172 / 682 / 5 / 41 / 2) |
| Dummy base bumps | 42,779 |
| Base bump pitch | 60 |
| PKG bump candidates | 4,356 (66 × 66) |
| PKG bump pitch | 190 |
| Ground vias | 15,129 (123 × 123), pitch 100, diameter 20 |

The five instances share the same PKG bump candidates and ground vias. Only the base bump positions differ.

### Solutions

Solutions use the same coordinates and signal names as the instances.

| File | Columns |
|---|---|
| `placement.csv` | `signal`, `group`, `base_x`, `base_y`, `via1_x`, `via1_y`, `via2_x`, `via2_y`, `via3_x`, `via3_y`, `pkg_x`, `pkg_y` |
| `routing.csv` | `signal`, `group`, `layer`, `point`, `x`, `y` |

`routing.csv` lists the grid points of each path in order (`point` = 0, 1, …) per layer:

| Layer | From | To |
|---|---|---|
| L1 | base bump | via1 |
| L2 | via1 | via2 |
| L3 | via2 | via3 |
| L4 | via3 | PKG bump |

## Results in the paper (Table VII)

| Instance | Completion | Total WL (µm) | Total bends |
|---|---:|---:|---:|
| 1 | 902 / 902 | 622,078 | 5,745 |
| 2 | 902 / 902 | 583,250 | 5,372 |
| 3 | 902 / 902 | 711,470 | 6,202 |
| 4 | 902 / 902 | 631,721 | 5,680 |
| 5 | 902 / 902 | 612,931 | 7,083 |

All groups satisfy the length matching limit, and no spacing violation with respect to the ground vias occurs. The wirelength of each signal is measured from the edge of its base bump to the edge of its PKG bump, so it is 37.5 µm (base bump radius 12.5 + PKG bump radius 25) shorter than the length of the path in `routing.csv`.
