IVD data analysis is broader than analytical-performance evaluation. A complete study may involve reagent and instrument performance, diagnostic accuracy, observer agreement, reference intervals, clinical prediction, follow-up outcomes, evidence synthesis, and high-dimensional biomarker data. This chapter provides a review of CRAN packages that support these tasks.

## Scope and Inclusion Rules

This review includes packages available from CRAN by 2026-09-01 that directly target IVD/laboratory medicine or provide core methods used in IVD research. It also includes foundational or recommended packages such as `stats`, `survival`, `MASS`, and `nlme`. It does not attempt to list every general data-wrangling, plotting, database, or arbitrary statistics package, and it excludes packages available only from Bioconductor, GitHub, or other repositories. Package availability, versions, defaults, and maintenance status can change; inclusion is not a quality or regulatory endorsement.

## Classification Framework

| Analysis level | Typical question | Sections |
|---|---|---|
| Analytical performance | Is the method precise, linear, stable, unbiased, and sensitive? | Method comparison, precision, calibration/sensitivity, stability/QC |
| Clinical performance | Can the test distinguish states, and how should a cutoff or equivalence be evaluated? | Diagnostic accuracy, ROC, paired comparison, agreement |
| Clinical utility | Does the result improve risk stratification, decisions, or long-term prediction? | Regression, prediction, survival, decision curves |
| Evidence synthesis | How should sensitivity and specificity from several studies be combined? | Diagnostic-accuracy and general meta-analysis |
| Biomarker discovery | What structure and discrimination signals exist in multi-marker or high-dimensional data? | Multivariate analysis, chemometrics, machine learning |
| Study support | How should missing data, outliers, repeats, sample size, and reproducibility be handled? | Design, data validation, reporting, audit |

## Analytical-Performance Evaluation

### Integrated IVD Tools

| Package | Main capabilities | Typical use |
|---|---|---|
| `ivdtools` | Method comparison, commutability, Bland--Altman, ROC, qualitative agreement, precision, linearity, interference, dilution, stability, QC, reference intervals, uncertainty, and sample size | A unified, auditable workflow for IVD reagent evaluation |
| `mcradds` | Method comparison, Bland--Altman, diagnostic tables, ROC comparison, precision, reference intervals, and sample size | IVD clinical and analytical-performance workflows; some features use `mcr` and `pROC` |

### Method Comparison, Bias, and Agreement

| Package | Main methods | Typical IVD use |
|---|---|---|
| `ivdtools` | OLS/WLS, Deming, weighted Deming, Passing--Bablok, Bland--Altman, bias, commutability | Unified comparison, reference-material bias, and commutability workflow |
| `mcr` | Deming, weighted Deming, Passing--Bablok, Theil--Sen, bootstrap intervals | Regression and medical-decision-level bias |
| `MethComp` | Method-comparison regression, repeated-measurement comparison, Bland--Altman | Multiple methods or repeated measures |
| `deming` | Deming regression and repeated-measurement extensions | Error in both procedures |
| `blandr`, `BlandAltmanLeh` | Bland--Altman statistics, intervals, and plots | LoA, proportional bias, and visualization |
| `SimplyAgree` | Continuous and categorical agreement, equivalence-oriented analyses | Method, device, or observer agreement |

Correlation measures co-variation, not agreement. Different packages may use different error ratios, weighting, repeated-measurement models, bootstrap schemes, and interval definitions; cross-package checks must harmonize these choices.

### Precision, Variance Components, and Repeatability

| Package | Main capabilities | Typical use |
|---|---|---|
| `ivdtools` | Nested/repeated-measurement precision, variance components, precision profiles, C5/C95 | Repeatability, within-laboratory precision, reproducibility, and qualitative detection probability |
| `VCA` | Crossed/nested ANOVA, REML components, intervals | EP05-style precision |
| `VFP` | Imprecision profiles and LoQ | CV/SD versus concentration |
| `lme4`, `nlme`, `glmmTMB` | Linear, nonlinear, generalized, and zero-inflated mixed models | Unbalanced day, lot, instrument, center, or operator designs |
| `rptR` | Repeatability and intraclass correlation | Operator, device, or reader repeatability |

More flexible mixed models do not automatically implement a particular precision guideline; preserve the variance model, degrees of freedom, negative-component handling, and interval method.

### Calibration, Linearity, Dose Response, and Detection Capability

| Package | Main capabilities | Typical use |
|---|---|---|
| `ivdtools` | Linearity, weighted regression, response curves, LoB/LoD/LoQ, dilution/spike recovery, hook effect | Measuring interval and analytical sensitivity studies |
| `stats` | `lm()`, `glm()`, `nls()`, polynomial and isotonic regression | Linear/nonlinear calibration and response probabilities |
| `drc`, `dr4pl` | Dose-response and four-parameter logistic models | Immunoassay, C5/C50/C95, concentration-response curves |
| `chemCal` | Analytical calibration, inverse prediction, detection limits | Calibration and LoD calculations |
| `minpack.lm`, `investr` | Robust nonlinear fitting, inverse estimation, calibration intervals | 4PL/5PL and inverse concentration estimates |
| `segmented`, `isotone` | Breakpoints and monotone constraints | Measuring ranges, plateaus, and monotone calibration |
| `NADA`, `NADA2`, `EnvStats` | Censored and below-detection-limit methods | LoB/LoD data description and regression |

LoB, LoD, and LoQ depend on study design and claim definition; a package name alone does not determine suitability.

### Reference Intervals

| Package | Main capabilities |
|---|---|
| `ivdtools`, `referenceIntervals`, `mcradds` | Direct parametric, nonparametric, and robust intervals |
| `refineR`, `reflimR` | Indirect intervals from routine laboratory data |
| `RIbench` | Simulation and benchmarking of indirect algorithms |
| `mclust` | Gaussian finite mixtures for exploratory subpopulations |
| `quantreg`, `gamlss` | Conditional quantiles and distributional reference curves |

Direct and indirect reference-interval methods answer different questions. Indirect results depend on source population, pathological-value fraction, partitioning, truncation, and distributional assumptions.

### Stability, Interference, Recovery, Lot Differences, and QC

`ivdtools` provides stability regression, interference/recovery, dilution, lot bias, uncertainty, and Westgard QC components. General-purpose alternatives include `stats`, `nlme`, `lme4`, `emmeans`, `multcomp`, `segmented`, `strucchange`, `changepoint`, `qcc`, `IQCC`, `qicharts2`, `SixSigma`, `spc`, `metRology`, `propagate`, `errors`, and `units`. These tools can support time trends, mixed models, marginal comparisons, control charts, and uncertainty propagation, but study-specific acceptance limits and design remain external.

## Clinical Diagnostic Performance

### Binary Metrics, ROC, and Cutoffs

| Package | Main capabilities |
|---|---|
| `ivdtools` | ROC, AUC, cutoff, C5/C95, qualitative agreement, classification summaries |
| `epiR` | Sensitivity, specificity, predictive values, likelihood ratios, prevalence adjustment |
| `pROC` | ROC, AUC/pAUC, DeLong/bootstrap intervals, ROC comparison |
| `ROCR`, `ROCit`, `cutpointr` | Threshold metrics, performance curves, bootstrap cutoffs |
| `OptimalCutpoints`, `ThresholdROC`, `nsROC` | Optimal threshold and nonparametric ROC methods |
| `PRROC`, `precrec` | Precision--recall curves for imbalance |
| `yardstick`, `mlr3measures`, `EvalTest` | Consistent classification and probability metrics |
| `bdpv`, `presize` | Prevalence-based predictive values and precision/sample-size planning |

Cutoff selection must be prespecified and externally or internally validated. A cutoff optimized and evaluated on the same data has optimism.

### Paired Tests, Multiclass, No Gold Standard, and Agreement

`DTComPair`, `testCompareR`, and `CompareTests` compare paired binary tests. `bcROCsurface` and `ROCpsych` support multiclass ROC. `poLCA`, `randomLCA`, and `BayesLCA` support latent-class models when no perfect reference exists. `vcd`, `DescTools`, `irr`, and `irrCAC` support Kappa and categorical agreement; `psych`, `irr`, and `SimplyAgree` support ICC and continuous agreement. `RJafroc` and `MRMCaov` support multi-reader multi-case designs.

## Diagnostic Accuracy and General Meta-Analysis

### Diagnostic-Accuracy Meta-Analysis

`mada` provides diagnostic odds ratios, bivariate Reitsma models, meta-regression, and SROC; `meta4diag` and `bamdit` provide Bayesian bivariate models; `diagmeta` models multiple cutoffs within a study; `CopulaREMADA` handles more complex dependence; `DTAplots` and `dmetatools` support plots and supplementary SROC inference. Verify TP/FP/FN/TN, thresholds, spectrum, reference standards, and continuity corrections before selecting a model.

### General Effect Sizes and Prognostic Meta-Analysis

`meta`, `metafor`, and `rmeta` provide fixed/random effects, heterogeneity, meta-regression, and plots. `metasens`, `robustmeta`, `netmeta`, `mvmeta`, `metaSEM`, `metavcov`, `robumeta`, `clubSandwich`, `bayesmeta`, `MetaStan`, `metamisc`, `metaSurvival`, `metagear`, `revtools`, `citationchaser`, and `PRISMA2020` cover sensitivity/bias analyses, network and multivariate meta-analysis, Bayesian models, prognostic synthesis, survival-curve reconstruction, and review workflows.

## Survival and Event Outcomes

`survival`, `prodlim`, and `rms` support Kaplan--Meier and Cox models; `survminer` and `ggsurvfit` support presentation; `flexsurv`, `rstpm2`, and `eha` support flexible parametric models; `cmprsk`, `riskRegression`, `mstate`, and `msm` support competing risks and multistate models; `timeROC` and `survivalROC` support time-dependent ROC; `pec` and `riskRegression` support prediction error and calibration; `glmnet`, `randomForestSRC`, and `ranger` support penalized or machine-learning survival models; `JMbayes2` and `joineR` support joint longitudinal-event models; `powerSurvEpi`, `gsDesign`, and `rpact` support design and power.

Baseline prognostic value, time-varying biomarkers, treatment-effect modification, and diagnostic accuracy are different estimands. Report time origin, censoring, competing events, prediction horizon, validation, and proportional-hazards checks.

## Multivariate Analysis, Chemometrics, and High-Dimensional Biomarkers

`FactoMineR`, `factoextra`, `psych`, `GPArotation`, `ade4`, `RGCCA`, `cluster`, `mclust`, `dbscan`, `fpc`, `compositions`, `robCompositions`, `rrcov`, `robustbase`, `mvoutlier`, `MVN`, and `mvnormtest` support PCA, factor analysis, multi-table analysis, clustering, compositional data, robust covariance, and multivariate normality. `pls`, `mdatools`, `chemometrics`, `prospectr`, `ChemoSpec`, `ChemoSpec2D`, `hyperSpec`, and `ALS` support PLS/PCR, spectral preprocessing, chemometric calibration, and multivariate curve resolution.

For prediction, `glmnet`, `e1071`, `kernlab`, `rpart`, `randomForest`, `ranger`, `xgboost`, `caret`, `tidymodels`, and `mlr3` support regularization, SVM, trees, ensembles, and complete resampling workflows. `themis` and `ROSE` support imbalance handling; `iml` and `DALEX` support explanations. Preprocessing, feature selection, and threshold selection must occur inside resampling folds to avoid leakage.

## Regression, Clinical Prediction, and Utility

`stats` and `MASS` provide basic regression; `logistf` and `brglm2` address separation; `mgcv` and `rms` support smooth and spline effects; `geepack`, `lme4`, `nlme`, and `glmmTMB` support repeated measures and clustering; `emmeans`, `multcomp`, `sandwich`, and `clubSandwich` support contrasts and robust SEs; `pROC`, `yardstick`, `rms`, `riskRegression`, and `pec` support model performance; `pmcalibration` supports calibration; and `dcurves` supports decision-curve analysis. Adding a marker should be assessed for discrimination, calibration, clinical thresholds, net benefit, overfitting, and external validation—not AUC increment alone.

## Sample Size, Missing Data, and Statistical Support

`ivdtools`, `presize`, `pROC`, `MKmisc`, `pmsampsize`, `WebPower`, `pwr`, `longpower`, `powerSurvEpi`, `gsDesign`, and `rpact` support different sample-size and design problems. Partition total sample size into positive and negative targets, and account separately for prevalence, attrition, invalid samples, clustering, pairing, and multiple endpoints.

`naniar` and `VIM` diagnose missingness; `mice`, `Amelia`, `missForest`, and `missMDA` support imputation; `outliers`, `EnvStats`, `nortest`, `rrcov`, `mvoutlier`, and `robustbase` support distribution and outlier diagnostics; `boot` and `rsample` support resampling; `multcomp` and `emmeans` support multiplicity adjustments. Below-detection-limit results, instrument errors, missing visits, and random missing values are different mechanisms and should not all be treated as ordinary `NA`.

## Data Management, Reporting, and Reproducibility

`readr`, `readxl`, `haven`, `data.table`, `dplyr`, and `tidyr` support import and data preparation. `checkmate`, `pointblank`, `validate`, and `assertr` support validation rules. `broom`, `parameters`, and `performance` tidy and audit model results. `gtsummary`, `tableone`, `arsenal`, and `finalfit` generate statistical tables. `ggplot2`, `patchwork`, and `forestplot` support visualization. `knitr` and `rmarkdown` create dynamic reports, `renv` and `sessioninfo` lock environments, and `targets` orchestrates reproducible pipelines.

A formal IVD project should preserve a read-only raw-data copy, data-generation rules, package versions, arguments, random seeds, exclusions, output objects, and the final report. CRAN availability is not the same as project-level software validation or regulatory approval.

## Complete Review

### Scope and Inclusion Rules

This review uses the following reproducible scope:

1. Include packages available from CRAN before 2026-09-01 that directly target IVD/laboratory medicine or provide core statistical methods for IVD research. Foundational or recommended packages such as stats, survival, MASS, and nlme are included.
2. Cover analytical performance, clinical performance, meta-analysis, survival analysis, multivariate analysis, and prediction modeling; one package may appear in several categories.
3. Do not call every data-wrangling, plotting, database, or general statistics package an IVD package. Otherwise the set of all packages usable for IVD would have no finite boundary.
4. Exclude packages released only through Bioconductor, GitHub, or other repositories, and packages withdrawn from CRAN. Many omics tools are hosted by Bioconductor and should be searched separately.

This is a thematic, broad directory as of the stated date, not a software-quality ranking or regulatory endorsement. CRAN availability, versions, defaults, and maintenance may change. A CRAN Task View is navigation by a defined topic, not a certification of the packages it lists.

## Analytical-Performance Evaluation

### Integrated IVD Packages

| Package | Main capabilities | Use |
|---|---|---|
| ivdtools | Method comparison, commutability, Bland--Altman, ROC, qualitative agreement, precision, linearity, interference, dilution, stability, QC, reference intervals, uncertainty, and sample size | A unified auditable workflow for IVD reagent evaluation |
| mcradds | Method comparison, Bland--Altman, diagnostic tables, ROC comparison, precision, reference intervals, and sample size | IVD clinical and analytical-performance workflows, partly built around mcr and pROC |

An integrated package helps organize a coherent workflow, but offering a calculation does not mean that every element of a CLSI document is implemented. Study design, sample selection, acceptance limits, and reporting remain matters for the applicable standard or protocol.

### Method Comparison, Bias, and Agreement

| Package | Main methods | Typical IVD use |
|---|---|---|
| ivdtools | OLS/WLS, Deming, weighted Deming, Passing--Bablok, Bland--Altman, bias, and commutability | One workflow from method comparison to reference-material and patient-sample bias |
| mcr | Deming, weighted Deming, Passing--Bablok, Theil--Sen, and bootstrap intervals | Candidate versus comparison-method regression and bias at medical decision levels |
| MethComp | Method-comparison regression, repeated-measurement comparison, and Bland--Altman | Multiple methods or repeated measures |
| deming | Deming regression and repeated-measurement extensions | Two methods with measurement error |
| blandr | Bland--Altman statistics, confidence intervals, and ggplot2 figures | Limits of agreement and proportional bias |
| BlandAltmanLeh | Bland--Altman and sunflower plots | Overlapping points and basic agreement summaries |
| SimplyAgree | Continuous and categorical agreement and equivalence-oriented methods | Method, device, or observer agreement |
| mcradds | Wrappers around mcr comparison, bias, and plots | Workflows that also need other IVD modules |

Correlation is only a description of linear association and cannot replace agreement analysis. Before cross-checking packages, harmonize error ratios, replicate handling, weights, bootstrap settings, outlier rules, and confidence-interval definitions.

### Precision, Variance Components, and Repeatability

| Package | Main capabilities | Typical use |
|---|---|---|
| ivdtools | Nested/repeated-measurement precision, variance components, precision profiles, and C5/C95 | Repeatability, within-laboratory precision, reproducibility, and qualitative detection probability |
| VCA | Crossed/nested ANOVA, REML variance components, and intervals | Repeatability, within-laboratory precision, and reproducibility |
| VFP | Imprecision profiles and LoQ | SD/CV versus concentration |
| lme4 | Linear and generalized mixed models | Day, lot, instrument, center, or operator random effects |
| nlme | Linear/nonlinear mixed models, correlation, and heteroscedasticity | Concentration-dependent variance and repeated-measurement correlation |
| glmmTMB | Flexible GLMM, dispersion, and zero-inflation | Qualitative, count, or complex precision data |
| rptR | Repeatability and within-group correlation | Operator, device, or reader repeatability |

A more flexible model is not automatically compliant with a precision guideline; check degrees of freedom, variance-component intervals, and negative estimates.

### Calibration, Linearity, Dose Response, and Detection Capability

| Package | Main capabilities | Typical IVD use |
|---|---|---|
| ivdtools | Linearity, weighted regression, response equations, analytical sensitivity, dilution recovery, spike recovery, and hook effect | Measuring interval, dose response, LoB/LoD/LoQ, and extended-range studies |
| stats | lm, glm, nls, polynomial, and isotonic regression | Linear/nonlinear calibration and qualitative response probability |
| drc | Dose-response models and effective doses | Immunoassays and C5/C50/C95 curves |
| dr4pl | Four-parameter logistic curves | 4PL calibration and dose response |
| chemCal | Analytical calibration, inverse prediction, and detection limits | Calibration and LoD |
| minpack.lm | Nonlinear least-squares solvers | 4PL/5PL convergence support |
| investr | Inverse estimation and calibration intervals | Estimate unknown concentrations from responses |
| segmented | Segmented regression and breakpoints | Measuring interval, plateau, and hook-effect transitions |
| isotone | Monotone regression | Monotone calibration response |
| NADA/NADA2 | Censored-data methods | Below-detection-limit data |
| EnvStats | Distribution, censoring, outlier, and interval methods | Supplementary LoB/LoD data analysis |

LoB, LoD, and LoQ depend on the design and intended claim. VFP focuses on imprecision profiles; chemCal focuses on analytical calibration and detection limits; detection-probability curves can use glm, drc, brglm2, or logistf.

### Reference Intervals

| Package | Main capabilities | Typical use |
|---|---|---|
| ivdtools | Parametric, nonparametric, robust, outlier, and reference-limit intervals | Reference-interval establishment |
| referenceIntervals | Parametric, nonparametric, robust, outlier, and reference-limit intervals | Reference-interval establishment |
| mcradds | Direct reference intervals and related figures | Reference-interval establishment |
| refineR | Indirect intervals from routine laboratory data | Mixed healthy/pathological populations |
| reflimR | Indirect limits using truncated Q-Q methods | Historical laboratory data |
| RIbench | Simulation and benchmarking | Compare indirect reference-limit algorithms |
| mclust | Gaussian finite mixtures | Exploratory mixed subpopulations |
| quantreg/gamlss | Conditional quantiles and distributional regression | Age/sex or other covariate-dependent reference curves |

Direct and indirect methods answer different questions. Indirect results depend on source population, pathological-value fraction, partitioning, truncation, and distribution assumptions.

### Stability, Interference, Recovery, Lot Differences, and QC

CRAN has no single universal IVD package for these tasks. ivdtools provides stability regression, interference/recovery, dilution, lot bias, uncertainty, and Westgard QC components. General-purpose alternatives include stats, nlme, lme4, emmeans, multcomp, segmented, strucchange, changepoint, qcc, IQCC, qicharts2, SixSigma, spc, metRology, propagate, errors, and units. These support regression, ANOVA, repeated measures, mixed models, marginal comparisons, change points, control charts, and uncertainty propagation.

Stability, interference, and lot differences are not only comparisons of means. Time correlation, pairing, concentration-dependent bias, allowable error, and worst-case decisions must be expressed in the model and protocol.

## Clinical Diagnostic Performance

### Binary Metrics, ROC, and Cutoffs

| Package | Main capabilities | Use |
|---|---|---|
| ivdtools | ROC, AUC, cutoff, C5/C95, qualitative agreement, and classification summaries | Integrated IVD workflow; cutoff still requires prespecification and validation |
| epiR | Sensitivity, specificity, predictive values, likelihood ratios, and prevalence adjustment | Four-fold tables |
| pROC | ROC, AUC/pAUC, DeLong/bootstrap intervals, and ROC comparison | Continuous markers and paired ROC |
| ROCR/ROCit | Classification curves and threshold metrics | Model/marker visualization |
| cutpointr | Cutoff criteria, bootstrap, and subgroup analysis | Exploratory and validated thresholds |
| OptimalCutpoints/ThresholdROC/nsROC | Optimal thresholds and ROC inference | Cutoff sensitivity analysis |
| PRROC/precrec | Precision--recall curves | Low prevalence or class imbalance |
| yardstick/mlr3measures | Unified classification and probability metrics | Resampling and machine learning |
| EvalTest | Diagnostic metrics, cutoff, ROC, and interactive exploration | Rapid exploratory diagnostic report |
| bdpv | Prevalence-based Bayesian predictive values | PPV/NPV and prevalence uncertainty |
| presize | Precision-based design for sensitivity, specificity, predictive values, and AUC | Sample-size planning |

A cutoff is part of the research question, not an attachment to an ROC plot. Prespecify population, positive direction, reference standard, error costs, and internal/external validation; selecting and evaluating the cutoff on the same data creates optimism.

### Paired Tests, Multiclass, No Gold Standard, and Observer Agreement

| Problem | Packages | Use |
|---|---|---|
| Paired binary tests | DTComPair, testCompareR, CompareTests | Paired sensitivity, specificity, predictive value, or accuracy comparisons |
| Multiclass ROC | bcROCsurface, ROCpsych | ROC surface, VUS, and multiclass ROC |
| No perfect reference | poLCA, randomLCA, BayesLCA | Latent-state and latent-class estimation |
| Binary agreement | vcd, DescTools, irr, irrCAC | Kappa, weighted Kappa, and observer agreement |
| Continuous agreement | psych, irr, SimplyAgree | ICC and device/reader agreement |
| Multi-reader multi-case | RJafroc, MRMCaov | Imaging or reader studies |

Latent-class models do not create a gold standard; identifiability depends on assumptions such as conditional independence. Multi-reader data must not be analyzed as independent ordinary observations.

## Diagnostic Accuracy and General Meta-Analysis

### Diagnostic-Accuracy Meta-Analysis

Pooling sensitivity and specificity separately ignores their dependence and threshold effects. Diagnostic meta-analysis often needs bivariate random-effects, HSROC, or multi-threshold models.

| Package | Main capabilities | Typical use |
|---|---|---|
| mada | Diagnostic odds ratio, bivariate Reitsma, meta-regression, SROC | Standard diagnostic-accuracy meta-analysis |
| meta4diag | Bayesian bivariate diagnostic meta-analysis | Bayesian inference |
| bamdit | JAGS-based Bayesian bivariate random-effects models | Bayesian DTA |
| diagmeta | Within-study multiple cutoffs | Multi-threshold studies |
| CopulaREMADA | Copula bivariate mixture models | More complex dependence |
| DTAplots | Forest and SROC plots | Presentation |
| MVPBT | Small-study-effect tests | Supplementary bias analysis |
| dmetatools | SROC AUC intervals and related methods | Supplementary SROC inference |

Before selecting a model, verify TP, FP, FN, TN, thresholds, spectrum, reference standard, zero-cell correction, multiple cutoffs, case-control sampling, and inter-study threshold differences.

### General Effect Sizes, Prognosis, and IPD Meta-Analysis

meta, metafor, and rmeta provide fixed/random effects, heterogeneity, meta-regression, and plots. metasens and robustmeta support sensitivity and robust analyses; netmeta supports network meta-analysis; mvmeta, metaSEM, and metavcov support multivariate outcomes; robumeta and clubSandwich support dependent effects and robust variance; bayesmeta and MetaStan support Bayesian synthesis; metamisc supports prognostic studies; metaSurvival supports survival-curve reconstruction; metagear, revtools, citationchaser, and PRISMA2020 support review workflows.

Diagnostic performance, treatment effects, and prognostic effects are different problems even when all are called meta-analysis. IPD meta-analysis must model the study level explicitly and may combine with lme4, nlme, survival, or Bayesian hierarchical models.

## Survival and Event Outcomes

IVD biomarkers are often used for prognostic stratification, companion diagnostics, or treatment monitoring, where outcomes are censored recurrence, progression, or death rather than a simple positive/negative label.

| Area | Packages | Main capabilities |
|---|---|---|
| Basic survival | survival, prodlim, rms | Kaplan--Meier, Cox, survival probabilities, regression |
| Presentation | survminer, ggsurvfit | Curves and risk tables |
| Flexible parametric | flexsurv, rstpm2, eha | Parametric and Royston--Parmar models |
| Nonproportional hazards | timereg, coxphw, nph | Additive, weighted Cox, and non-PH methods |
| Competing risks | cmprsk, riskRegression | CIF, cause-specific and Fine--Gray models |
| Multistate | mstate, etm, msm | Disease progression and transitions |
| Time-dependent ROC | timeROC, survivalROC, riskRegression | Time-specific AUC and ROC |
| Prediction error | pec, riskRegression, rms | Brier score, calibration, resampling |
| Penalized/ML survival | glmnet, randomForestSRC, ranger | High-dimensional Cox and survival forests |
| Frailty/clustered events | coxme, frailtypack, frailtyEM | Center, family, or recurrent-event dependence |
| Interval censoring | icenReg, interval | Events known only within an interval |
| Cure models | smcure, flexsurvcure | Long-term event-free subgroups |
| Joint models | JMbayes2, joineR, joineRML, rstanarm | Longitudinal markers and event time |
| Design | powerSurvEpi, gsDesign, rpact | Events and sequential designs |

Baseline prognostic value, time-varying biomarkers, treatment modification, and diagnostic accuracy are distinct estimands. Report time origin, censoring, competing events, prediction time, validation, and proportional-hazards assumptions.

## Multivariate Analysis, Chemometrics, and High-Dimensional Biomarkers

### Exploratory Multivariate Analysis

FactoMineR, factoextra, psych, GPArotation, ade4, and RGCCA support PCA, factor analysis, rotations, multiple-table analysis, and multi-block integration. cluster, mclust, dbscan, and fpc support clustering. compositions and robCompositions address compositional data. rrcov, robustbase, and mvoutlier support robust covariance and multivariate outliers. MVN, mvnormtest, and ICSNP support multivariate normality and inference.

PCA, clustering, and heatmaps explore structure but do not prove generalizable diagnostic performance. If variables are selected and AUC is reported on the same data, use nested resampling or independent data to correct selection bias.

### Chemometrics, Spectra, and Multimarker Quantitation

| Package | Main capabilities | IVD scenario |
|---|---|---|
| pls | PLS/PCR and cross-validation | Multichannel and collinear calibration |
| mdatools | PCA, SIMCA, PLS/PLS-DA, preprocessing, validation | Spectra, metabolites, biomarker panels |
| chemometrics | Multivariate calibration and variable selection | Analytical chemistry |
| prospectr | Smoothing, derivatives, and scatter correction | Spectral preprocessing |
| ChemoSpec/ChemoSpec2D | Spectral exploration, PCA, clustering | NMR/IR data |
| hyperSpec | Spectral and hyperspectral data objects | Multichannel instrument data |
| ALS | MCR--ALS | Overlapping-signal decomposition |

Preprocessing, peak selection, batch correction, and tuning are part of the analysis pipeline and must occur inside cross-validation; selecting wavelengths or variables on all data before validation leaks outcome information.

### Classification, Prediction, and Machine Learning

| Family | Packages | Main capabilities |
|---|---|---|
| Classical discrimination | MASS, klaR, mda, nnet | LDA/QDA, regularized discrimination, flexible discrimination |
| Regularization | glmnet | Lasso, Ridge, Elastic Net |
| Kernel methods | e1071, kernlab | SVM and kernel classification |
| Trees/ensembles | rpart, randomForest, ranger, xgboost | Trees, random forest, boosting |
| Unified workflows | caret, tidymodels, mlr3 | Preprocessing, tuning, resampling, metrics |
| Imbalance | themis, ROSE | Sampling and synthetic cases, within training folds only |
| Explainability | iml, DALEX | Importance and local explanations |

Machine-learning packages optimize prediction and do not automatically satisfy diagnostic requirements for target population, cutoff, calibration, interpretability, and external validation. Compare algorithms under the same leakage-free resampling plan.

## Regression, Clinical Prediction, and Clinical Utility

| Task | Packages | Main capabilities |
|---|---|---|
| Basic regression | stats, MASS | Linear, logistic, Poisson, and extensions |
| Small sample/separation | logistf, brglm2 | Firth and bias-reduced logistic regression |
| Nonlinear effects | mgcv, rms | Smooth terms and restricted cubic splines |
| Repeated/clustered data | geepack, lme4, nlme, glmmTMB | GEE and mixed models |
| Adjusted comparisons | emmeans, multcomp, sandwich, clubSandwich | Marginal means, simultaneous inference, robust SE |
| Model performance | pROC, yardstick, rms, riskRegression, pec | Discrimination, calibration, Brier, validation |
| Calibration | pmcalibration, rms | Calibration curves, intercept, slope |
| Clinical utility | dcurves | Decision curves and net benefit |
| Causal adjustment | MatchIt, WeightIt, survey, cobalt | Matching, weighting, balance |

After adding a new marker, assess calibration, clinically relevant sensitivity/specificity, net benefit, overfitting, and external validation rather than AUC increment alone. For causal questions, distinguish predictors, confounders, and mediators.

## Sample Size, Missing Data, and Statistical Support

| Package | Main capabilities | Typical IVD use |
|---|---|---|
| ivdtools | Method-comparison, precision, linearity, ROC, reference-interval, stability, QC, and sample-size modules | Modular performance-evaluation planning |
| presize | Precision-based sample size | Sensitivity, specificity, predictive values, AUC, means, proportions |
| pROC | ROC/AUC power and sample size | One or two ROC curves |
| MKmisc | Diagnostic and common design power tools | Basic sensitivity/specificity planning |
| pmsampsize | Prediction-model sample size | Continuous, binary, and survival outcomes |
| WebPower, pwr | General power calculations | Initial planning and sensitivity |
| longpower, powerSurvEpi | Longitudinal and survival power | Repeated biomarker and event outcomes |
| gsDesign, rpact | Group-sequential and adaptive designs | Prospective clinical performance or utility |

Total sample size should be divided into positive and negative targets, with separate additions for prevalence, attrition, invalid samples, clustering, pairing, and multiple primary endpoints.

naniar and VIM inspect missingness; mice and Amelia support chained-equation or joint-model imputation; missForest and missMDA support nonlinear or multivariate imputation; outliers, EnvStats, and nortest support univariate distribution diagnostics; rrcov, mvoutlier, and robustbase support multivariate diagnostics; boot and rsample support resampling; multcomp and emmeans support multiplicity.

Below-detection-limit results, instrument errors, lost follow-up, and random missingness are different mechanisms. The imputation model should include the outcome, design variables, and auxiliary variables and should be compatible with the primary analysis.

## Data Management, Reporting, and Reproducibility

| Stage | Packages | Main use |
|---|---|---|
| Import and reshaping | readr, readxl, haven, data.table, dplyr, tidyr | Instrument exports, EDC data, analysis datasets |
| Data validation | checkmate, pointblank, validate, assertr | Type, range, uniqueness, logic, and cross-field checks |
| Model tidying | broom, parameters, performance | Traceable result tables and model checks |
| Statistical tables | gtsummary, tableone, arsenal, finalfit | Baseline and regression tables |
| Figures | ggplot2, patchwork, forestplot | Performance and forest plots |
| Dynamic reports | knitr, rmarkdown | Integrated code, results, and narrative |
| Environment locking | renv, sessioninfo | Dependency and runtime records |
| Workflow orchestration | targets | Incremental auditable pipelines |

A formal IVD project should retain a read-only raw-data copy, data-generation rules, package versions, function arguments, random seeds, exclusion records, output objects, and the final report. CRAN publication status is not project-level software validation or regulatory approval.
