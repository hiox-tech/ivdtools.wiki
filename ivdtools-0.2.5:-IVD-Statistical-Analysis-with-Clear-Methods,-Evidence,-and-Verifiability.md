> **Core statistical tasks from multiple IVD evaluation standards, with results checked step by step against standard examples in the Handbook.**

`ivdtools` has been updated to **version 0.2.5**.

The new release adds Linnet constant-CV Deming regression, precision-profile Deming regression, paired ROC AUC comparisons, EP28-style reference intervals, EP05 precision reports, and several sample-size calculations. It also further improves data processing, result output, and plotting.

Together, these capabilities serve one goal: to make IVD statistical analysis more complete, more transparent, and easier to reproduce.

---

## 1. The Challenge in IVD Statistical Analysis Goes Beyond Calculating Results

A complete IVD evaluation usually requires a series of connected questions to be answered:

- Does the study design match the evaluation objective?
- Are the data structure, replicate measurements, and grouping scheme correct?
- Which statistical model should be used?
- How should confidence intervals and bias be calculated?
- Do the software results agree with standard examples?
- Can the analysis be reviewed and rerun?

When these steps are scattered across different software packages, spreadsheets, and temporary scripts, they create repetitive work and increase the risk of inconsistencies in the analysis population, difference direction, model parameters, and reporting conventions.

`ivdtools` brings these steps into a single R workflow:

> **Study design → Data preparation → Statistical analysis → Result summarization → Visualization → Comparative verification**

The package now covers common tasks including method comparison, reference-material commutability, precision, qualitative agreement, ROC analysis, reference intervals, linearity, interference, dilution and spike recovery, analytical sensitivity, stability, quality control, measurement uncertainty, outlier and normality tests, and sample-size calculations.

It provides more than a collection of functions. More importantly, it helps analysts build workflows that can be saved, traced, and reused.

---

## 2. Covering Core Statistical Tasks with Standards as the Framework

IVD evaluation relies heavily on standards. For this reason, `ivdtools` continuously maps its analysis modules to the statistical tasks specified in relevant standards, rather than simply attaching a standard number to a function name.

### CLSI EP documents

The main areas with implemented functionality or core statistical support currently include:

- **EP05 and EP15: Precision** — repeatability, within-laboratory precision, multisite variance components, CVs, and confidence intervals;
- **EP06: Linearity** — level summaries, linear fitting, deviation from linearity, and allowable deviation;
- **EP07: Interference** — paired interference, dose-response analysis, patient-sample comparison, and point estimates for cross-reactivity;
- **EP09: Method comparison and bias** — multiple regression methods, Bland–Altman analysis, outlier detection, segmented analysis, and bias at medical decision levels;
- **EP12: Qualitative performance** — binary 2 × 2 tables, diagnostic-accuracy measures, agreement tests, and C5/C95 estimation;
- **EP14 and EP30: Reference-material commutability** — prediction intervals, relative residuals, and material classification;
- **EP17: Detection capability** — LoB, LoD, LoQ, precision profiles, and claim verification;
- **EP24: ROC analysis** — AUC, cutoffs, multivariable marker models, and paired AUC comparisons;
- **EP25: Stability** — trends, bias, one-sided limits, time to limit, and accelerated stability;
- **EP28: Reference intervals** — nonparametric and biweight methods with confidence intervals for the limits;
- **EP29: Measurement uncertainty** — uncertainty components, combination, propagation, and staged traceability;
- **EP34: Extended measuring interval** — dilution, spike recovery, mass balance, and high-dose hook effect.

### IFCC documents, Chinese standards, and regulatory guidelines

The reference-material commutability module also covers the bias-difference and uncertainty pathway in **IFCC Part 2**, as well as the calibration-validity pathway in **IFCC Part 3**.

The Handbook systematically reviews the statistical tasks related to precision, trueness, detection capability, linearity, interference, and diagnostic performance in **YY/T 1789.1–1789.6**. It also includes examples from standards such as **WS/T 408** and **YY/T 1709**. For relevant CMDE guidelines, multiple package modules can calculate statistics for method comparison, precision, detection capability, linearity, interference, recovery, ROC analysis, 2 × 2 tables, stability, and reference intervals.

> **An important qualification:** support for standard-related statistical calculations does not mean that the software can automatically complete study design, demonstrate sample representativeness, establish acceptance limits, satisfy quality-system requirements, or reach a regulatory conclusion.

The Handbook clearly describes the scope and current boundaries of tasks for which the core statistics are implemented, only partially implemented, methodologically different, or not yet available through a dedicated interface.

---

## 3. The Handbook Goes Beyond Instructions by Comparing Results with Standards

Many software manuals only explain how to call a function. The `ivdtools` Handbook goes further: wherever possible, it runs complete analyses using data from standard appendices, official workbooks, or public examples, and presents the software results alongside the published standard results.

The Handbook currently includes result comparisons in chapters on method comparison, commutability, measurement uncertainty, stability, precision, linearity, detection capability, ROC analysis, reference intervals, dilution and recovery, and sample size. These comparisons include examples from **EP05, EP06, EP09, EP14, EP17, EP24, EP25, EP28, EP29, EP30, EP34, IFCC, YY/T, WS/T, and CMDE**. The sample-size chapter also compares results with published **SAS and PASS** examples.

The purpose is not to make every number appear identical. It is to determine whether the algorithm, input, and statistical convention truly correspond.

The Handbook distinguishes four situations explicitly:

- **Agreement**: the same data and statistical definition produce matching results;
- **Rounding difference**: a discrepancy results from rounding intermediate values or displayed digits in the standard;
- **Method difference**: the estimand, error model, confidence interval, rejection region, or integer-rounding rule differs;
- **Implementation boundary**: the public information is insufficient, or the functionality is only partially implemented or not yet implemented.

These comparisons help users ask the next questions:

> Why do the results agree? Where does a difference come from? What can the current function answer, and what can it not replace?

**This is central to verifiability.** Users receive not only a result, but also its computational basis, standard reference, and interpretive boundaries.

---

## 4. What Core Analyses Can the Updated ivdtools Perform?

### 1. Method Comparison: Matching the Model to the Real Error Structure

**Complete current capabilities**

The workflow starts with descriptive statistics and correlation analysis, then continues to OLS, WLS, Deming, weighted Deming, and Passing–Bablok regression, as well as Bland–Altman analysis, outlier tests, bias at specified levels, regression prediction, and statistical plots.

**Major enhancements in version 0.2.5**

- Added Linnet constant-CV Deming regression;
- Added precision-profile Deming regression;
- Added summaries of replicate measurements and estimation of the Deming variance ratio with `lambda = "replicates"`;
- Added analytic, jackknife, rank-based, and bootstrap confidence intervals;
- Added segmented analysis using prespecified breakpoints;
- Added median differences, Hodges–Lehmann intervals, and selectable denominators for percentage differences.

**Practical value**

Replicate measurements, constant CVs, heteroscedasticity, and different concentration ranges no longer need to be forced into a single model. Model selection, parameter estimation, and interval calculation can all be retained in the same analysis record.

### 2. Precision: From CV Calculation to a Complete Report

**Complete current capabilities**

Nested designs can be used to estimate repeatability, between-run, between-day, between-site, and within-laboratory variance components. The workflow also supports grouped analyses, outlier and normality assessment, and Sadler precision-profile fitting.

**Major enhancements in version 0.2.5**

- Added confidence intervals for precision estimates;
- Expanded support for multisite study designs;
- Added more complete, structured EP05-style reports.

**Practical value**

The same dataset can answer more than “What is the CV?” It can show where variation comes from, how stable the estimate is, and provide inputs for subsequent analyses such as precision-profile Deming regression.

### 3. ROC and Qualitative Evaluation: From Individual Performance to Direct Comparison

**Complete current capabilities**

The package supports ROC curves, AUCs and their confidence intervals, cutoffs, sensitivity, specificity, multivariable logistic regression, and combined prediction. It also provides 2 × 2 tables for qualitative tests, agreement analyses, and C5/C95 estimation.

**Major enhancements in version 0.2.5**

Paired AUC comparison has been added for two ROC curves obtained from the same participants, using either the **EP24** or **DeLong** method.

**Practical value**

The analysis no longer stops at reporting two separate AUCs. It can directly assess the difference between a candidate test and a comparator, or between competing models.

### 4. Reference Intervals: Comparing Multiple Methods Through One Interface

**Complete current capabilities**

Users can examine their data with outlier tests, normality tests, and distribution plots, and calculate reference intervals using parametric, Type 6 quantile, and Huber robust methods.

**Major enhancements in version 0.2.5**

EP28-style nonparametric and biweight methods have been added, together with improved outlier handling. The current workflow can return reference limits, confidence intervals for the limits, and actual coverage in a consistent format, with plots for comparing methods.

**Practical value**

Analysts can directly see how different distributional assumptions and robust strategies affect the reference limits, without repeatedly rewriting scripts to compare methods.

---

## 5. Beyond the Core Modules: A More Complete Evaluation Toolkit

`ivdtools` also provides the following capabilities:

- **Linearity and curve fitting**: EP06-style linearity evaluation, allowable deviation from linearity, exploratory polynomial analysis, and common equation fitting; version 0.2.5 adds pooled-variance weighting;
- **Interference, dilution, and recovery**: paired interference, dose-response analysis, patient-sample analysis, dilution recovery, spike recovery, and high-dose hook effect;
- **Analytical sensitivity**: LoB, LoD, LoQ, precision profiles, and claim verification;
- **Stability and bottle-to-bottle variation**: stability regression, Arrhenius analysis, mean kinetic temperature, and bottle-to-bottle ANOVA;
- **Reference-material evaluation**: EP14, EP30, IFCC Part 2 and Part 3 commutability pathways, plus reference-material bias;
- **Quality control**: quality-control charts, Westgard rules, and Youden plots;
- **Measurement uncertainty**: Type A and Type B components, covariance, combination, propagation, and staged traceability;
- **Foundational statistical support**: outlier tests, normality tests, data transformation, and result visualization.

These modules share similar approaches to data checking, parameter setting, result summarization, and plotting. When a project changes, users can reuse not only code but also an explicitly defined analysis convention.

---

## 6. Connecting Study Design, Data Preparation, and Formal Analysis

Version 0.2.5 also adds tools that are often needed before formal analysis begins.

### Sample-size calculations

- Bland–Altman agreement studies;
- Precision of a confidence interval for a single proportion;
- One-sample tests of a proportion against a target value.

Assumptions such as the expected proportion, allowable error, clinical acceptance limit, significance level, and statistical power can be stored directly in code, creating a traceable basis for the sample-size calculation.

### Data preparation

- `split_by_cutpoints()`: split data by medical decision levels, measuring ranges, or other prespecified cutpoints;
- `split_by_factors()`: split data by site, instrument, lot, population, or other factors;
- Replicate summaries: retain means, SDs, and replicate counts for method comparison.

### Delivering results

Continuing improvements to input validation, printed output, statistical graphics, documentation, and regression tests allow the analysis population, method, key parameters, confidence level, and result objects to be retained together.

For real projects, this means less manual filtering and copying, clearer statistical conventions, and more efficient review and reuse.

---

## 7. How to Install or Upgrade

Run the following in R:

```r
install.packages("ivdtools")
```

After installation, check the version:

```r
packageVersion("ivdtools")
```

If the output shows `0.2.5`, the upgrade was successful. The current release requires **R ≥ 4.1.0**.

If you are evaluating an IVD reagent, start with one of the most common tasks in your current project: a method-comparison study, a precision dataset, an ROC curve, or a reference-interval study.

First complete data checking, statistical analysis, result summarization, and plotting with `ivdtools`, and then retain the entire process. When the next sample set, lot, or project arrives, you will be able to reuse a clear and traceable analysis workflow.

> Statistical results should still be interpreted in the context of a prespecified study protocol, applicable standards, and clinical or analytical performance acceptance limits. Software can improve efficiency, transparency, and reproducibility, but it cannot replace professional judgment.

---

## Resources

**Chinese Handbook**  
<https://ivdtools.hiox-tech.cn/>

**English Handbook**  
<https://hiox-tech.github.io/ivdtools/>

**CRAN package page**  
<https://CRAN.R-project.org/package=ivdtools>

**CRAN reference manual**  
<https://cran.r-project.org/web/packages/ivdtools/refman/ivdtools.html>

**GitHub project page**  
<https://github.com/hiox-tech/ivdtools>

**Gitee project page**  
<https://gitee.com/hiox-tech/ivdtools>

**Bug reports and feature requests**  
<https://github.com/hiox-tech/ivdtools/issues>

---

**Built for IVD reagent evaluation—to make statistical analysis clearer, more efficient, and more reproducible.**

`#ivdtools` `#IVD` `#InVitroDiagnostics` `#RStats` `#MedicalStatistics` `#MethodComparison` `#Precision` `#ROC`

