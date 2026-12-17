# Do typical distances concentrate in a growing network?

WI4465 Advanced Topics in Probability (TU Delft, 2026), Project 7B: *idemetricity, PUMP expansion and degree-preserving rewiring in MathOverflow*.

Authors: Diogo Luís and Boris Malipaard.

This repository contains the code and the report.

## Repository map

| Location | Contents |
|---|---|
| `report/` | Final report (PDF) |
| `code/idemetric_mathoverflow.ipynb` | The full analysis notebook: data loading, snapshots, distances, PUMP scores, null model, bottleneck analysis, figures |
| `code/requirements.txt` | Python packages used |

## Data

The notebook downloads the data itself from the Stanford Network Analysis Project (SNAP):
[sx-mathoverflow](https://snap.stanford.edu/data/sx-mathoverflow.html), file `sx-mathoverflow.txt.gz` (Paranjape, Benson and Leskovec, 2017). The user identifiers in this file are anonymised; we do not attempt to link them to real accounts. No data files are stored here.

## How to run

The notebook was written for Google Colab, but it runs in any Jupyter environment with the packages in `code/requirements.txt`:

```bash
pip install -r code/requirements.txt
jupyter notebook code/idemetric_mathoverflow.ipynb
```

Run the cells from top to bottom. Typical running times:

- Steps 1–4 (snapshots, 100-root BFS, PUMP scores): a few minutes in total. One 100-root BFS pass takes 0.6–11 s per snapshot.
- Step 5 (null model, 5 shuffles × 3 snapshots at 3M attempted swaps): about 1–2 hours. One shuffle of Snapshot 9 takes about 8 minutes. The notebook keeps the outputs of our full run; the shuffled graphs were saved separately and are not included.
- Step 7.1 (exact all-roots check): about 20 minutes.

Random seeds are fixed in the notebook, so the root samples and shuffles can be reproduced.

## Where the report's results come from

| Report | Notebook |
|---|---|
| Section 3.1, Table 1 (snapshot sizes, average degree, LCC fraction) | Step 1 |
| Section 3.2, Proposition 1 (BFS validation on path, cycle, barbell; root-sampling checks) | Step 2 |
| Section 4.1, Table 1 (distance quantiles, relative width) | Steps 2.8 and 3 |
| Section 3.3, Section 4.1 (finite PUMP scores, jump fractions) | Step 4 |
| Section 3.4, Section 4.2, Table 2 (degree-preserving shuffles, swap budgets) | Step 5 |
| Section 4.3, Table 3 (lowest-scoring balls in Snapshot 7) | Step 6.5 |
| Exact all-roots check, Figures 2–5 | Step 7 (code written with Claude) |
| Figure 1 (construction at three early cutoffs) | Cell after Step 6.4 (written with ChatGPT, completed with Claude) |
