# Longest paths in odd-sized T-shaped grid graphs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25333996.svg)](https://doi.org/10.5281/zenodo.25333996)

Code and data for the M.Sc. thesis "Longest Path in T-Shaped Rectangular Grid Graphs of Odd Size"
(Amirkabir University of Technology, supervisor Prof. Alireza Bagheri).

A T-shaped grid graph is a horizontal bar of W x H1 cells with a vertical stem of w x H2 cells under it,
with `left` bar columns to the left of the stem. "Odd size" means the number of vertices W*H1 + w*H2 is odd.

## What is here

| Part | Files |
|---|---|
| Exact dataset for three variants (s and t free; s given; s and t given) | `dataset/` (CSV, JSONL and `dataset.xlsx`), see `dataset/README.md` |
| Exact search used to build the dataset | `tgraph.py`, `exact.py`, `build_case1.py`, `build_case2.py`, `build_case3.py` |
| Checks of the exact search against plain exhaustive search | `verify_case1.py`, `verify_case2.py`, `verify_case3.py` |
| Linear-time algorithm for the free-ends case | `construct.py`, `verify_construct.py`, `CASE1_ALGORITHM.md` |
| Figures | `plot.py`, `plot_construct.py`, `figures/` |
| Illustrated write-ups (open in a browser) | `docs/longest_path_T.html`, `docs/case1_proof.html` |

## Main result (s and t free)

For an odd-sized T with n vertices and r = W - w - left:

| Condition | Longest path |
|---|---|
| H1 = 1 and w = 1 | n - min(left, r, H2) |
| H1 = 1, w >= 2, W even | n - 1 |
| w = 1, H1 >= 3, and H1, W, left all odd | n - 1 |
| otherwise | n (Hamiltonian path) |

`construct.py` builds such a path in O(n) time.

## Quick start

```
pip install -r requirements.txt
python3 construct.py 9 3 4 4 2       # build a longest path of T(9,3,4,4,2)
python3 verify_construct.py          # check the algorithm against the dataset and 44,985 more graphs
python3 verify_case1.py              # check the exact search against plain exhaustive search
```

The commands that rebuild the dataset are listed in `dataset/README.md`.

## Licence

Code: MIT (`LICENSE`). Dataset in `dataset/`: CC BY 4.0 (`dataset/LICENSE`).
If you use the code or data, please cite it as given in `CITATION.cff`
(archived on Zenodo: https://doi.org/10.5281/zenodo.25333996).
