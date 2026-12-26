# Intrinsic capacity and chronic disease across six ageing cohorts

**Reviewer guide** · [Run the analysis](#2-run-the-analysis) · [Find a paper result](#3-find-a-paper-result) · [Optional Stata check](#4-optional-stata-check)

Start with **R** if you have the prepared pooled samples. The quick run produces the four Table 1 contrasts and the estimates for Figures 1 and 3. The full run also fits the multistate models and computes the mediation intervals. **Stata 18** is only needed to rebuild the pooled samples from the six cohort files.

This guide calls the [original analysis entry points](../README.md) without editing them. It produces numerical results for the paper's tables and figures. The publication artwork is outside the scope of the analysis archive.

## 1. Prepare a private working directory

Use participant data only under the applicable cohort permissions. Each investigator is responsible for obtaining the required access from the original studies. Keep the inputs, working copies and model caches on approved storage. Do not redistribute them.

In RStudio, set the working directory to the folder containing the two **unopened** archives, `six-cohort-main-analysis.zip` and your authorised copy of `six-cohort-main-data.zip`. Use a short path with write access. Keep this R session open for the steps below.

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

**Run this block once in R.** It verifies both archives, creates a new `IC-run-...` directory and prints the results path. It handles the extra folder inside the data archive and the different filename encodings. If a checksum fails, check that the original ZIPs have not been repacked.

```r
code <- "six-cohort-main-analysis.zip"
data_zip <- "six-cohort-main-data.zip"
stopifnot(file.exists(code), file.exists(data_zip))

# Check the exact archive versions before using the entry positions below.
sha <- function(path) {
  bytes <- readBin(path, "raw", n = file.size(path))
  digest::digest(bytes, algo = "sha256", serialize = FALSE)
}
stopifnot(
  sha(code) == "a33688a16176b9d1dc2cf3c17a0854d9789397e6cc6f9285c23e4fe40add9a6a",
  sha(data_zip) == "af9bb0259d8866ec70e8e8585f2e0c3f82616b7ce6c9a76a77893b52eeff8de1"
)

# Start a fresh run so that an older model cache cannot affect this run.
project <- tempfile("IC-run-", tmpdir = getwd())
stopifnot(dir.create(project))
project <- normalizePath(project, winslash = "/")
writeLines("*", file.path(project, ".gitignore"))
unzip(code, exdir = project)

# Read each pooled sample by position to handle the original ZIP's filename encoding.
index <- unzip(data_zip, list = TRUE)
extract_input <- function(i, path) {
  f <- unz(data_zip, index$Name[i], open = "rb")
  on.exit(close(f))
  bytes <- readBin(f, "raw", n = index$Length[i])
  stopifnot(length(bytes) == index$Length[i])
  dest <- file.path(project, path)
  dir.create(dirname(dest), recursive = TRUE, showWarnings = FALSE)
  writeBin(bytes, dest)
}
extract_input(15, "六队列_分析样本.dta")
extract_input(16, "六队列_单病进展共病样本.dta")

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

The deposited scripts initialise the visit 4 mediation model from the overall state model. The fit used for the paper was initialised from an intermediate pooled model with a group-by-sex interaction. The two starting points can yield slightly different estimates and confidence limits under the optimiser's stopping rule. The proportion explained divides the explained amount by the original gap. When that gap is close to zero, the reported proportion can change substantially. Check both quantities before comparing percentages. The resampling seeds are fixed in the archived scripts.

## 4. Optional Stata check

To rebuild the two pooled samples, run this block in R after step 1. It extracts the six prepared cohort files into `inputs` and stages the original scripts in a separate `rebuild` directory. The pooled reference files remain in the parent directory.

```r
cohorts <- c("CHARLS", "ELSA", "HRS", "KLoSA", "MHAS", "SHARE")
for (j in seq_along(cohorts)) {
  extract_input(2 * j + 1, file.path("inputs", cohorts[j], "handled.dta"))
}
stopifnot(dir.create(file.path(project, "rebuild")))
unzip(code, exdir = file.path(project, "rebuild"))
cat('cd "', project, '/rebuild"\ndo "六队列_全面分析.do" "." "../inputs"\n', sep = "")
```

Run the two commands printed by R in Stata 18. Then compare the rebuilt values with the reference files, still in the `rebuild` directory.

```stata
foreach sample in 六队列_分析样本 六队列_单病进展共病样本 {
    use "`sample'.dta", clear
    isid person step, sort
    cf _all using "../`sample'.dta"
}
```

The comparison checks the stored values in participant and visit order. The workflow starts from the prepared cohort files and does not require the original survey releases.
