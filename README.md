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

## Reading the data

Throughout the files, `N` counts fermionic modes, `eta` counts particles, and `epsilon` denotes the target error. Columns ending in `_se` report one standard error. Blank entries represent unavailable or inapplicable values.

- **Figures 1 and 4.** The two CSVs contain the same analytical reconstruction of query counts. Each row specifies the method and the number of calls to the state-preparation oracle.
- **Figures 2 and 5.** The two layouts use the same numerical data. Filter `kind` to `analytic` or `MC` for predictions or Monte Carlo estimates. The `display_PCHIP` rows interpolate curves for display. They should be excluded from statistical analyses. The `plotted` flag identifies the series visible in each panel. Preserve the seed columns as strings when importing these files.
- **Figures 3, 6 and 7.** Figure 3 combines the orbital-rotation and fermionic Gaussian-unitary results for both molecules. Figures 6 and 7 include the Pauli benchmarks. The total variance is `V1 + V2 + two_cov`. Relative contributions use `V1 + V2` as the denominator.
- **Figure 8.** Each system has 43 × 43 entries indexed from zero. The error is the magnitude of the difference between complex covariance entries. The notebook checks the stored errors and reports the maximum and root-mean-square discrepancies.
- **Table II.** The CSV preserves the precision of the source values. An `unresolved` relative difference means the calculation cannot distinguish the difference from numerical rounding error.

## Dependencies

| Package | Tested version |
| ------- | -------------- |
| Python | 3.11.7 |
| NumPy | 1.26.4 |
| pandas | 2.2.2 |
| Matplotlib | 3.8.4 |
| IPython | 8.20.0 |
| ipykernel | 6.28.0 |
| JupyterLab | 4.0.11 |

The Python package versions are pinned in [requirements.txt](requirements.txt).

## Citation

If you use these data or plotting notebooks, please cite both the paper and this repository.

```bibtex
@article{koizumi2026provably,
  title={Provably Efficient Learning of Fermionic Correlations under Particle-Number Symmetry},
  author={Koizumi, Yuki and Wada, Kaito and Takama, Toshinori P and Yoshioka, Nobuyuki},
  journal={arXiv preprint arXiv:2606.30601},
  year={2026}
}
```

For the repository citation, see [CITATION.cff](CITATION.cff) and include the commit identifier of the revision you used.

## License

MIT. See [LICENSE](LICENSE).

## AI-assisted development

OpenAI Codex was used to organize the CSV files and to generate and revise the
plotting code and documentation in this repository. All four notebooks were
run independently, and the eight plots were compared with the original
plotting notebook's output. These checks verify that the figures can be
redrawn from the supplied data. They do not independently validate the
underlying calculations or simulations. The authors are responsible for the
scientific interpretation of the results.

## Contact

For questions, please open an issue or reach out to **Yuki Koizumi** (<koizumi-yuki903@g.ecc.u-tokyo.ac.jp>).
