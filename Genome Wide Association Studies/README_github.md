# Bayesian fine-mapping of LDL-cholesterol GWAS signals

A from-scratch Python implementation of two summary-statistics fine-mapping methods, tested by simulation and applied to
real LDL-cholesterol loci with two different LD references.

- **Method 1:** single-causal-variant approximate Bayes factors (Wakefield, 2009).
- **Method 2:** a simplified Sum of Single Effects (SuSiE) model for several signals per region, fitted by iterative Bayesian stepwise selection.
- **Question:** how reliably can fine-mapping find causal variants, and how does the answer depend on signal strength and on the quality of the LD reference?

Author: Sarwan Zada, BS Artificial Intelligence, IBADAT International University, Islamabad (December 2026).

> *Developed as a learning project, with AI assistance for parts of the code and write-up.*

## Main findings

| Setting | Result |
|---|---|
| Simulation, exact LD | Right number of signals; credible-set coverage 0.95 to 1.00, up to z = 40 |
| Simulation, LD from 503 people (bootstrap) | Coverage falls and false sets appear between lead z = 15 and 25 |
| Real data, 8 weak and moderate loci (lead abs z 5.7 to 12.0) | 1 or 2 stable credible sets; top variant of the first set equals the GWAS lead variant in all 8 |
| Real data, 4 strong loci (lead abs z 21 to 46) | 6 to 10 sets with 503-person LD, 3 to 7 with UK Biobank LD; number of signals still uncertain |
| Real data, 3 stress loci (APOE, LDLR, PCSK9; abs z 80 to 197) | All 10 components used with either LD source; no signal count is reported |

Details, figures and limitations are in the report (`report/`).

## Data (all public, GRCh37)

| Dataset | Used for | Link |
|---|---|---|
| GLGC 2021 LDL-C summary statistics, European ancestry (Graham et al., Nature 2021) | z-scores | https://csg.sph.umich.edu/willer/public/glgc-lipids2021/ |
| 1000 Genomes Project Phase 3, release 20130502 (503 European samples) | LD from 503 people | https://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ |
| UK Biobank LD matrices, AWS Open Data (CC BY 4.0) | Accurate LD | https://registry.opendata.aws/ukbb-ld |

**The data are not included in this repository** (the GLGC file alone is about 2.2 GB). The scripts download everything.
Data-use terms for the Michigan-hosted GLGC files were not found; the files are public and must be cited.

## Repository layout

```
.
├── README.md
├── requirements.txt
├── scripts/      01_get_data.py ... 10_make_figures.py
├── results/      summary tables (CSV / TSV)
├── figures/      PNG figures used in the report
└── report/       PDF report
```

## Setup

```bash
pip install -r requirements.txt
export FM_DATA_DIR=/path/to/data        # on Google Colab: /content/drive/MyDrive/finemap/data
```

`pysam` does not install on native Windows. Use Google Colab or WSL.
In Colab, run each script with `!python scripts/<name>.py ...` in its own cell (not pasted into a cell).

## Run order

| Step | Command | What it does |
|---|---|---|
| 1 | `python scripts/01_get_data.py peek`, then `download`, `filter`, `loci`, `panel` | Verify the file header, download, QC summary, define 474 independent loci, get the 1000 Genomes panel |
| 2 | `python scripts/05_select_loci.py` | Seeded, banded selection of loci (seed 2026); add `--extract` to pull and harmonise each locus |
| 3 | `python scripts/06_run_susie_all.py` | SuSiE on all selected loci with the 1000 Genomes LD |
| 4 | `python scripts/08_ukb_ld.py --all` | Build UK Biobank LD versions (about 10 to 20 GB of downloads in total, one window at a time) |
| 5 | `python scripts/06_run_susie_all.py --suffix _ukb` and `--suffix _1kgsub` | Compare the two LD sources on identical variants |
| 6 | `python scripts/07_simulate.py --tags <tag> <tag>` | Simulation with known causal variants |
| 7 | `python scripts/09_stress_loci.py` | APOE, LDLR and PCSK9 end to end |
| 8 | `python scripts/10_make_figures.py` | Figures and tables for the report |

Single-purpose scripts: `02_harmonize_qc.py` (harmonise one locus), `03_abf_finemap.py` (single-variant model),
`04_susie.py` (SuSiE, imported by scripts 06, 07 and 09).
Every download is logged in `MANIFEST.json` with URL, time, size and checksum.

## Key choices

SNPs only; reference MAF at least 1%; allele-frequency discordance above 0.10 dropped; sample size standardised to the
locus maximum (a change made after seeing the data); LD regularised as (1 - lambda) R + lambda I with lambda in
{0.001, 0.01, 0.05, 0.1} (primary 0.01); UK Biobank matrices corrected to be positive semi-definite; a credible set is
reported only if its log Bayes factor is at least 2 and its purity is at least 0.5.

## Known limits

- Only common variants (MAF at least 1%) present in both datasets are analysed; rare variants and indels cannot be found.
- The code was checked by tests and simulation, but **not compared with susieR or FINEMAP**, and it is a simplified variant of
  published SuSiE-RSS (no inconsistency diagnostics or refinement step).
- The simulation used 20 replicates per point, so its proportions are accurate to roughly 0.1, and it covers sampling noise in the LD only.
- The cause of over-calling at the very strong loci is unresolved.

## References

1. Graham SE, et al. The power of genetic diversity in genome-wide association studies of lipids. *Nature* 600, 675-679 (2021). https://doi.org/10.1038/s41586-021-04064-3
2. The 1000 Genomes Project Consortium. A global reference for human genetic variation. *Nature* 526, 68-74 (2015). https://doi.org/10.1038/nature15393
3. Wakefield J. Bayes factors for genome-wide association studies: comparison with P-values. *Genet Epidemiol* 33, 79-86 (2009). https://doi.org/10.1002/gepi.20359
4. Zhu X, Stephens M. Bayesian large-scale multiple regression with summary statistics from genome-wide association studies. *Ann Appl Stat* 11, 1561-1592 (2017). https://doi.org/10.1214/17-AOAS1046
5. Wang G, Sarkar A, Carbonetto P, Stephens M. A simple new approach to variable selection in regression, with application to genetic fine mapping. *J R Stat Soc B* 82, 1273-1300 (2020). https://doi.org/10.1111/rssb.12388
6. Zou Y, Carbonetto P, Wang G, Stephens M. Fine-mapping from summary data with the "Sum of Single Effects" model. *PLOS Genetics* 18, e1010299 (2022). https://doi.org/10.1371/journal.pgen.1010299
7. Weissbrod O, et al. Functionally informed fine-mapping and polygenic localization of complex trait heritability. *Nat Genet* 52, 1355-1363 (2020). https://doi.org/10.1038/s41588-020-00735-5

## Licence

Copyright (c) 2026 Sarwan Zada

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
