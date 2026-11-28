# Intrinsic capacity and chronic disease across six ageing cohorts

Main analysis code for the pooled six-cohort study of intrinsic capacity at the first report of chronic disease and at progression to multimorbidity.

## Contents

- 六队列_全面分析.do builds both pooled four-visit risk sets from the harmonised cohort inputs.
- 六队列_全面分析.R fits the continuous and multistate models and runs the continuous-outcome decomposition.
- 六队列_全面分析存档 contains four-visit eligibility, model and resampling code. 状态中介重抽样.R runs the decomposition for the change in low intrinsic capacity and cumulative mortality.

## Run

Extract the archive and set that directory as the working directory. The study used Stata 18 and R 4.5.1. Required R packages include dplyr, tidyr, haven, readr, lme4, Matrix, hmmTMB, reformulas, nnet and boot.

1. In Stata, run the .do entry point with the project directory as its first argument and the directory holding the six harmonised cohort subdirectories as its second argument. Each cohort input is named handled.dta within its CHARLS, SHARE, HRS, ELSA, KLoSA or MHAS directory. The prepared input datasets are subject to cohort data-use conditions.
2. Run Rscript 六队列_全面分析.R from the project directory for the pooled analyses.
3. Run Rscript 六队列_全面分析存档/状态中介重抽样.R after the pooled state models to estimate the decomposition intervals for the state outcomes.

The archive contains only the pooled analysis entry points and their supporting scripts. Access to underlying participant data is governed by the original cohort studies and the Gateway to Global Aging Data.
