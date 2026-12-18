# Source data for “Provably Efficient Learning of Fermionic Correlations under Particle-Number Symmetry”

Yuki Koizumi, Kaito Wada, Toshinori P. Takama, and Nobuyuki Yoshioka

[Paper on arXiv](https://arxiv.org/abs/2606.30601) · [Data files](CSV/) · [Citation](CITATION.cff) · [MIT license](LICENSE)

## Data availability

The [CSV directory](CSV/) contains the numerical data for Figures 1–8 and Table II. The figure numbers follow the December 2026 manuscript and may differ from earlier preprints. Each notebook reads the corresponding CSV files and redraws the figures independently. The files contain summary statistics, analytical values and plotting coordinates. Individual measurement records and the simulations that generated the estimates are outside the scope of this repository.

| Results | Source data | Plotting notebook |
| --- | --- | --- |
| Query complexity for estimating the one-body reduced density matrix | [Figure 1](CSV/Fig1.csv) · [Figure 4](CSV/Fig4.csv) | [Figures 1 and 4](Figures_1_4.ipynb) |
| Fermi–Hubbard energy density and spin structure factor | [Figure 2](CSV/Fig2.csv) · [Figure 5](CSV/Fig5.csv) | [Figures 2 and 5](Figures_2_5.ipynb) |
| Energy derivatives of Cr₂ and [Fe₂S₂]²⁻ | [Figure 3](CSV/Fig3.csv) · [Figure 6](CSV/Fig6.csv) · [Figure 7](CSV/Fig7.csv) | [Figures 3, 6 and 7](Figures_3_6_7.ipynb) |
| Analytical and sample covariance matrices | [Figure 8](CSV/Fig8.csv) | [Figure 8](Figure_8.ipynb) |
| Ground-state and Slater-determinant variances | [Table II](CSV/Table2.csv) | Tabulated values only |

The companion repository [reprod_ORshadow_covariances](https://github.com/koizumiyuki/reprod_ORshadow_covariances) provides code for symbolic calculations of covariance coefficients.

## Reproduce the plots

Download and extract the repository, or clone it with Git. From the repository root, run the following commands on macOS or Linux.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open a notebook from the table and choose **Run All**. The plots appear inline. To export PDF and PNG files, set `SAVE_FIGURES = True` in the first code cell and run the notebook again. Exports go to a `plots` directory beside the repository. Fonts and final layout can differ from the typeset figures.

The notebooks were tested with Python 3.11.7 and the package versions in [requirements.txt](requirements.txt).

## Reading the data

Throughout the files, `N` counts fermionic modes, `eta` counts particles, and `epsilon` denotes the target error. Columns ending in `_se` report one standard error. Blank entries represent unavailable or inapplicable values.

- **Figures 1 and 4.** The two CSVs contain the same analytical reconstruction of query counts. Each row specifies the method and the number of calls to the state-preparation oracle.
- **Figures 2 and 5.** The two layouts use the same numerical data. Filter `kind` to `analytic` or `MC` for predictions or Monte Carlo estimates. The `display_PCHIP` rows interpolate curves for display. They should be excluded from statistical analyses. The `plotted` flag identifies the series visible in each panel. Preserve the seed columns as strings when importing these files.
- **Figures 3, 6 and 7.** Figure 3 combines the orbital-rotation and fermionic Gaussian-unitary results for both molecules. Figures 6 and 7 include the Pauli benchmarks. The total variance is `V1 + V2 + two_cov`. Relative contributions use `V1 + V2` as the denominator.
- **Figure 8.** Each system has 43 × 43 entries indexed from zero. The error is the magnitude of the difference between complex covariance entries. The notebook checks the stored errors and reports the maximum and root-mean-square discrepancies.
- **Table II.** The CSV preserves the precision of the source values. An `unresolved` relative difference means the calculation cannot distinguish the difference from numerical rounding error.

## Citation

Please cite the [paper](https://arxiv.org/abs/2606.30601) and identify the dataset revision you used. A link to a specific commit records the exact CSV files and notebooks. The [citation metadata](CITATION.cff) includes the paper as a related work.

## License and contact

The [MIT License](LICENSE) covers the CSV data and the notebooks. Please open an issue for questions about the data or plotting code.

OpenAI Codex assisted with organizing the data, preparing the plotting notebooks and writing the documentation.
