# Implied Redistributive Preferences in Canada

This repository contains the data analysis and LaTeX source for my master's
thesis, "Implied Redistributive Preferences in Canada," supervised by Spencer Bastani at Uppsala University.
I use an inverse optimal-tax framework to recover marginal
social welfare weights from observed tax policy, income distributions, and
elasticity estimates.

The primary result is that the welfare weights implied by Canadian federal
comprehensive-income taxation show broadly utilitarian preferences in the
middle of the distribution, some Rawlsian features at the bottom, and negative
weights near the top. The analysis distinguishes taxable capital gains from
labour income and examines whether the two income sources imply different
redistributive preferences.

## Thesis summary

The research combines three empirical components:

1. **Income-distribution data** — Canadian Survey of Consumer Finances (CIS)
   public-use microdata for 2012–2019, supplemented with tax-rate and inequality
   data.
2. **Marginal tax policy** — federal marginal tax rates and thresholds, derived
   from OECD tax-rate tables and local Canadian tax-rate data.
3. **Behavioral elasticities** — estimates of the elasticity of taxable income
   (ETI), including a 2016 tax-reform difference-in-differences design and
   pooled, staggered, structural, and reduced-form specifications.

These inputs are used to invert optimal-income-tax formulas and calculate
social welfare weights. The full exposition is in
[`Rewrite-Master Thesis/main.tex`](Rewrite-Master%20Thesis/main.tex).

## Repository layout

```text
.
├── data/
│   ├── 1-cleaning.ipynb          # Clean and combine CIS microdata
│   ├── 2-KDE_prep.ipynb         # Estimate income distributions and densities
│   ├── 3-elasticities.ipynb      # Estimate taxable-income elasticities
│   ├── 4-welfare_weights.ipynb   # Invert tax formulas and calculate weights
│   ├── codes.txt                 # CIS variable code reference
│   ├── readme.md                 # Original data-source notes
│   ├── tax_rates/                # OECD and Canadian tax-rate source data
│   ├── tables/                   # Generated LaTeX tables
│   └── figures/                  # Generated EPS figures
├── Rewrite-Master Thesis/
│   ├── main.tex                  # Current thesis manuscript
│   ├── sections/                 # Thesis chapters
│   └── attachments/              # Figures and tables used by the manuscript
├── Master Thesis/
│   ├── main.tex                  # Earlier thesis version
│   ├── sections/                 # Earlier chapter files
│   └── attachments/              # Earlier figures and tables
├── literature/                   # Research papers grouped by topic
├── notes/                        # Research memos and notes
├── seminars/                     # Seminar drafts, slides, and comments
└── Rewrite_Master_Thesis.pdf     # Rendered thesis
```

## Analysis pipeline

Run the notebooks from the `data/` directory. They use relative paths and write
the intermediate and final artifacts back into `data/`.

### 1. Data cleaning

`1-cleaning.ipynb` searches for annual `CIS2012.dta` through `CIS2019.dta`
files, lowercases column names, combines years, and writes a consolidated
`cis.feather` file. It also uses `codes.txt` for variable selection.

The CIS PUMF `.dta` files are not included in this repository. Obtain them
through the appropriate Statistics Canada/PUMF licensing and access process,
then place the annual files in the location expected by your local working
directory setup. The notebook currently contains a Windows-origin relative path;
review and adapt it if running on Linux or macOS.

### 2. Distribution preparation

`2-KDE_prep.ipynb` loads `cis.feather` and the Canadian tax schedule. It
calculates income-distribution statistics, kernel-density estimates, marginal
tax rates, income quantiles, and local elasticities. It writes annual
`hYYYY.feather` files and a combined `dfh.feather` file, plus generated figures
as needed.

### 3. Elasticity estimation

`3-elasticities.ipynb` combines the prepared microdata and tax schedule to
estimate the elasticity of taxable income. It produces pooled and staggered
tax-reform estimates, structural estimates, reduced-form estimates, Wald
estimates, LaTeX tables, and EPS plots.

### 4. Welfare-weight calculation

`4-welfare_weights.ipynb` applies the optimal-tax and inverse-optimal-tax
formulas to the income distributions and elasticity estimates. It calculates
and plots marginal social welfare weights for comprehensive income and for
separate capital-gain and earnings components.

## Data sources

The included tax-rate and secondary data files come from:

- **OECD Tax Database / TABLE_I1**: central and marginal personal income tax
  rates and thresholds.
- **World Inequality Database (WID)**: income-distribution and inequality data.
- **Statistics Canada CIS PUMF**: individual Canadian income and tax variables
  for the microdata analysis.
- **Canadian provincial and federal tax publications**: historical tax-rate
  reference material included in `data/tax_rates/ca_tax_rates/`.

Additional source links and notes are in [`data/readme.md`](data/readme.md).
Because CIS PUMF data is subject to access restrictions and a data-sharing
agreement, do not redistribute `.dta` or `.feather` files unless permitted.

## Environment setup

The notebooks use Python, Jupyter, and standard scientific Python packages.
An example environment is:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyter pandas numpy scipy matplotlib statsmodels sympy pyarrow
python -m jupyter notebook
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\activate
```

Key package purposes:

| Package | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, joins, and reshaping |
| `numpy` | Numerical arrays and transformations |
| `scipy` | KDE, numerical integration, and statistics |
| `matplotlib` | Figures and EPS exports |
| `statsmodels` | Formula-based regression estimates |
| `sympy` | Symbolic welfare-weight calculations |
| `pyarrow` | Reading and writing `.feather` files |

Python package versions are not pinned, so regression and plotting output may
vary slightly across environments.

## Running the analysis

1. Install Jupyter and the packages listed above.
2. Obtain and place the CIS PUMF `.dta` files for 2012–2019.
3. Start Jupyter from the repository root.
4. Update local paths in the notebooks if they use the original Windows paths.
5. Run the notebooks in this order:
   `1-cleaning.ipynb`, `2-KDE_prep.ipynb`, `3-elasticities.ipynb`,
   `4-welfare_weights.ipynb`.

```bash
cd data
jupyter notebook
```

The notebooks can take substantial time and memory because they process large
panel datasets and re-estimate several specifications. Generated files are
written alongside the notebooks or under `data/tables/` and `data/figures/`.
These directories may contain stale outputs from earlier runs, so rerun the
full pipeline to verify a fresh reproduction.

## Compiling the thesis

The rewritten thesis is the primary manuscript:

```bash
cd "Rewrite-Master Thesis"
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

Run `pdflatex` and `biber` from the thesis directory because `main.tex` uses
relative paths for sections, attachments, and `sources.bib`. A full LaTeX
distribution and the packages loaded in `main.tex` are required.

The earlier manuscript is compiled the same way from `Master Thesis/main.tex`.
The repository also includes Beamer seminar slides and internal memos.

## Reproducibility notes

- Most notebooks retain printed tables and embedded figures in their saved
  Jupyter output, even though intermediate datasets are ignored by Git.
- `.feather`, `.zip`, temporary notebooks, and `.ipynb_checkpoints` are
  excluded by `.gitignore`.
- Notebooks contain several hard-coded and machine-specific paths from the
  original authoring environment. Inspect paths in notebooks before rerunning
  on a new machine.
- Tax and welfare-weight estimates depend on the selected year range,
  specification, income grouping, polynomial order, and elasticity calibrations.
- LaTeX tables under `data/tables/` are generated outputs; the final manuscript
  copies or links the relevant versions under `Rewrite-Master Thesis/attachments/`
  and `Master Thesis/attachments/`.

## Main findings

The thesis explores:

- Inverted marginal social welfare weights under comprehensive income taxation.
- Differences between capital gains and labour-income redistributive preferences.
- Utilitarian, Rawlsian, and Pareto-efficiency interpretations of implied
  welfare weights.
- Sensitivity to elasticities, income-density estimates, tax schedules, and
  empirical specification.

The abstract and conclusion in
[`Rewrite-Master Thesis/main.tex`](Rewrite-Master%20Thesis/main.tex) and
[`Rewrite-Master Thesis/sections/7-conclusion.tex`](Rewrite-Master%20Thesis/sections/7-conclusion.tex)
provide the final interpretation.

## License and data use

No license is currently declared for the thesis source or analysis code.
Exercise appropriate caution before reuse or redistribution. External literature
is included as reference material and remains subject to the rights held by
its publishers and authors. CIS PUMF and other restricted data must follow their
original access terms.
