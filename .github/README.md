# Intrinsic capacity and chronic disease across six ageing cohorts

**Reviewer guide** · [Run the analysis](#2-run-the-analysis) · [Find a paper result](#3-find-a-paper-result) · [Optional Stata check](#4-optional-stata-check)

Start with **R** if you have the prepared pooled samples. The quick run produces the four Table 1 contrasts and the estimates for Figures 1 and 3. The full run also fits the multistate models and computes the mediation intervals. **Stata 18** is only needed to rebuild the pooled samples from the six cohort files.

This guide calls the [original analysis entry points](../README.md) without editing them. It produces numerical results for the paper's tables and figures. The publication artwork is outside the scope of the analysis archive.

## 1. Prepare a private working directory

**Data access.** The participant-level archive was removed from the current branch because participating studies restrict onward sharing. Peer review does not confer permission to receive the pooled records. For example, [SHARE](https://share-eric.eu/data/data-access/conditions-of-use) requires individual registration and download, and [HRS](https://hrs.isr.umich.edu/data-products/access-to-public-data/conditions-of-use) restricts third-party transfers. Please obtain access through the respective study custodians. The [Gateway to Global Aging Data](https://g2aging.org/) lists harmonised products and access routes. Keep all participant records, working copies and model caches on approved storage.

The code starts with prepared study files. The upstream conversion of the six original survey releases into study-specific `handled.dta` files is outside this archive. Raw survey downloads cannot be substituted directly. Contact the corresponding author for preparation details.

Place `six-cohort-main-analysis.zip` in a private working directory and set it as the working directory in RStudio. Keep this session open. Use one of the following authorised inputs:

- **Two prepared pooled files.** Place `六队列_分析样本.dta` and `六队列_单病进展共病样本.dta` beside the code archive.
- **Six prepared cohort files.** Place each `handled.dta` under `inputs/<cohort>/` using CHARLS, ELSA, HRS, KLoSA, MHAS and SHARE. Run the two lines printed by the setup block in Stata 18 before step 2.

<details>
<summary><strong>Software and first-time package installation</strong></summary>

The verification environment used Windows, R 4.5.1 and a UTF-8 locale. Run the relevant lines in R if packages are missing. The commands install the versions available from CRAN at the time of installation.

```r
# Quick and full runs
install.packages(c("digest", "haven", "dplyr", "tidyr", "readr",
                   "lme4", "reformulas", "nnet", "Matrix"))
# Additional packages for a full run
install.packages(c("hmmTMB", "TMB", "boot"))
```

| Step | Versions used for verification |
| --- | --- |
| Input and data handling | digest 0.6.37, haven 2.5.5, dplyr 1.1.4, tidyr 1.3.1, readr 2.1.5 |
| Continuous models | lme4 2.1-0, reformulas 0.4.4, nnet 7.3-20, Matrix 1.7-3 |
| State models and resampling | hmmTMB 2.0.0, TMB 1.9.25, boot 1.3-31 |

</details>

**Run this block once in R.** It verifies the code archive and creates a fresh analysis directory.

```r
code <- "six-cohort-main-analysis.zip"
samples <- c("六队列_分析样本.dta", "六队列_单病进展共病样本.dta")
stopifnot(file.exists(code))

# Check the code archive.
sha <- function(path) {
  bytes <- readBin(path, "raw", n = file.size(path))
  digest::digest(bytes, algo = "sha256", serialize = FALSE)
}
stopifnot(
  sha(code) == "a33688a16176b9d1dc2cf3c17a0854d9789397e6cc6f9285c23e4fe40add9a6a"
)

# Start a fresh run so that an older model cache cannot affect this run.
project <- tempfile("IC-run-", tmpdir = getwd())
stopifnot(dir.create(project))
project <- normalizePath(project, winslash = "/")
writeLines("*", file.path(project, ".gitignore"))
unzip(code, exdir = project)

# Copy prepared pooled files or print the Stata commands to create them.
cohorts <- c("CHARLS", "ELSA", "HRS", "KLoSA", "MHAS", "SHARE")
if (all(file.exists(samples))) {
  stopifnot(all(file.copy(samples, project)))
} else {
  stopifnot(all(file.exists(file.path("inputs", cohorts, "handled.dta"))))
  cat('cd "', project, '"\ndo "六队列_全面分析.do" "." "../inputs"\n', sep = "")
}

# Run the archived entry points in separate R sessions.
exe <- if (.Platform$OS.type == "windows") "Rscript.exe" else "Rscript"
run <- function(script, ...) {
  args <- c(file.path(project, script), project, ...)
  status <- system2(file.path(R.home("bin"), exe), c("--vanilla", shQuote(args)))
  stopifnot(status == 0L)
}
results <- file.path(project, "六队列_全面分析结果")
print(results)
```

## 2. Run the analysis

After the two pooled files are in place, check them in R before continuing.

```r
stopifnot(all(file.exists(file.path(project, samples))))
```

Choose one route in the same R session. Each route uses both risk sets. The scripts print some progress messages in Chinese. A failed step stops the run.

**Quick run** · Continuous IC models, analyses by sex and first reported diagnosis, and continuous mediation point estimates.

```r
run("六队列_全面分析.R", "六队列", "main", "both")
```

**Full run** · Includes the quick analyses. Run the block in order. Each stage starts a clean R process. The final command reads the models and point estimates produced by the earlier stages. Both mediation interval calculations use 1,000 draws.

```r
run("六队列_全面分析.R", "六队列", "all", "both")
run("六队列_全面分析存档/状态中介重抽样.R")
```

**Check Table 1** after either run. The first output is B − A and the second is D − C. The reporting interval is the change from visit 1 to visit 2 in IC points. The slope is the annual change after visit 2 in IC points per year.

```r
for (risk in c("无病进展为单病", "单病进展为共病")) {
  path <- file.path(results, risk, "04_连续IC与性别差异.csv")
  x <- readr::read_csv(path, show_col_types = FALSE)
  print(x[x$contrast == "overall", c("outcome", "n", "estimate", "lower", "upper", "p")])
}
```

## 3. Find a paper result

Open the directory printed in step 1. Each participant contributes the earliest eligible four-visit window within each risk set. A participant can qualify for both risk sets at different times.

| Results subfolder | Reference group | Progression group | Contrast |
| --- | --- | --- | --- |
| `无病进展为单病` | A · No diagnosis at visits 1 and 2 | B · No diagnosis at visit 1 and one at visit 2 | B − A |
| `单病进展为共病` | C · The same single diagnosis at both visits | D · Original diagnosis plus at least one new diagnosis at visit 2 | D − C |

| Paper item | CSV file and rows to inspect |
| --- | --- |
| Table 1 | `04_连续IC与性别差异.csv` in both subfolders. Use `control`, `progressed` and `overall` for the two group estimates and their difference. |
| Figure 1 | In the same files use `overall`, `male` and `female` for each outcome. |
| Figure 2 | In `06_各组状态概率.csv`, average `probability_pct` across baseline states using `n_ref` as weights, separately for each group, visit, destination, sex and model. |
| Figure 3 | `09_七种慢性病.csv` in the first risk set. Each diagnosis is compared with group A. |
| Figure 4 | `10_七病状态概率.csv` in the first risk set. Select `origin = 0` for all baseline states combined. Diagnosis 0 is group A. |
| Table 2 · IC change | `08_连续IC中介.csv` in both subfolders. Select `outcome = interval` and the three individual mediators. |
| Table 2 · Low IC and death | `Table_S6_W4_state_mediation_intervals.csv` in the results root. Select rows where `Contrast` equals `Comparison` and omit the joint row. Use the unrounded gaps, explained amounts and intervals. |

- **Visit numbering.** Steps 0–3 correspond to visits 1–4. Both groups in each comparison had to survive through visit 2, so cumulative mortality comparisons start at visit 3.
- **Diagnosis coding.** Codes 1–7 denote hypertension, diabetes, cancer, lung disease, heart disease, stroke and arthritis, respectively.
- **Units.** IC means intrinsic capacity. State probabilities are percentages, and probability differences are percentage points.

### Reproducibility note for Table 2

Initialisation determines which fitted coefficients the optimiser uses as its first guesses. The two workflows differ in the starting values for the visit 4 mediation model.

| Workflow | Sequence of fits supplying starting values |
| --- | --- |
| Manuscript | Overall state model → pooled model with a group-by-sex interaction → mediation model |
| Deposited scripts | Overall state model → mediation model |

At each arrow, coefficients with matching names are copied into the next model. New terms keep their default starting values. The separate male and female fits each start from the overall model. Neither supplies starting values for mediation. Changing the order of those two fits will therefore have no effect. The deposited workflow omits the intermediate fit.

The final mediation model uses the same sample and formula in both workflows. L-BFGS-B stops when numerical convergence criteria are met, so different starting values can leave small differences in the fitted estimates. In repeated runs with the fixed resampling seed, the deposited workflow gave identical results. Restoring the intermediate fit in a separate check reproduced the manuscript values at the reported precision.

Some visit 4 estimates, confidence limits and percentages in Table 2 therefore differ when the deposited scripts are run unchanged. Compare the explained amount and the original sex gap before comparing percentages. Dividing by a gap close to zero can magnify a small numerical difference.

## 4. Optional Stata check

If you have both the six prepared files in `inputs/` and the two pooled files, run this block in R after step 1 to check the pooled files independently.

```r
stopifnot(dir.create(file.path(project, "rebuild")))
unzip(code, exdir = file.path(project, "rebuild"))
cat('cd "', project, '/rebuild"\ndo "六队列_全面分析.do" "." "../../inputs"\n', sep = "")
```

Run the two commands printed by R in Stata 18. Then compare the rebuilt values with the reference files, still in the `rebuild` directory.

```stata
foreach sample in 六队列_分析样本 六队列_单病进展共病样本 {
    use "`sample'.dta", clear
    isid person step, sort
    cf _all using "../`sample'.dta"
}
```

The comparison checks stored values in participant and visit order.
