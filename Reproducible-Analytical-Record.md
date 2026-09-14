An IVD performance conclusion usually passes through data checks, specimen exclusions, model selection, parameter settings, statistical computation, and comparison with decision criteria. Yet this information is often scattered across spreadsheets, scripts, software projects, exported figures, and final reports. The number may be correct, but a reviewer may still be unable to tell which data produced it, what happened along the way, or why it supports the conclusion.

The solution is not simply to change software. It is to preserve each analytical execution as a coherent record.

## From a Result File to an Analytical Record

We call this a **reproducible analytical record** (RAR): a version-identified representation of a specific analytical execution that connects input data, consequential decisions, methods and parameters, computation, decision criteria, results, and conclusions in a form that can be independently reviewed.

The evidence chain can be summarized as:

> Input data → Data handling and analysis set → Methods and parameters → Computed results → Decision criteria → Interpretation and conclusion → Reviewed version

An RAR does not require every element to sit in one file. It requires the elements to correspond to one another.

## Four Questions for a Reliable Record

An analytical record should provide at least four capabilities:

1. **Identifiability:** Can we identify the data version, parameter settings, and output version?
2. **Reconstructability:** Can an independent reviewer understand how the result was produced?
3. **Change visibility:** Can changes to data, exclusion rules, models, parameters, or criteria—and their effects—be located?
4. **Re-executability:** When appropriate, can the analysis be run again under the recorded conditions?

Executability is not the same as reviewability. A script may reproduce a number, but without the rationale for excluding a specimen or the source of a criterion, it is still an incomplete analytical record.

## What an RAR Should Answer

There is no need to begin with a complicated template. First make sure each analysis can answer eight questions:

1. What performance question does this analysis address?
2. Which version of the input data was used?
3. Which data were corrected, excluded, or transformed, and why?
4. Which method and consequential parameters were used?
5. Which formula, code, or explicit rule generated the result?
6. Which criterion was applied to the result?
7. How did the result support the final conclusion?
8. Which analytical state and output version received final review?

If these questions cannot be answered quickly, the evidence chain probably still has gaps.

## The Tool Is Secondary; the Connections Matter

Spreadsheets, statistical software, scripts, computational notebooks, and QMD/Quarto can all support an RAR—and all can produce a weak record.

- **Spreadsheets** are accessible, but hidden cells, overwritten formulas, and manual transcription need control.
- **Statistical software projects** can preserve settings and outputs, but data versions, logs, and the software environment must be retained with them.
- **Scripts and computational notebooks** automate calculations, but still need analytical rationales, criteria, and review status.
- **QMD/Quarto** can keep narrative, parameters, code, and results together in readable plain text, supporting execution and version comparison.

QMD/Quarto is therefore a low-complexity reference pathway, but it does not replace quality management, approval workflows, electronic signatures, or audit trails.

## A Method-Comparison Example

Consider a method-comparison study using Deming regression to assess relative bias at prespecified medical decision levels. The original result lies on one side of an acceptance limit. After an evidence-supported data correction, the result moves to the other side and the conclusion changes.

Recalculating the bias is not enough. The record should also show:

- which input version was corrected;
- the evidence and approval supporting the correction;
- whether the analysis set, model, or parameters also changed;
- which criterion was applied to each result; and
- which state produced the final reviewed conclusion.

This is where an RAR adds value: it makes the change and its impact visible, turning “Why did the result change?” into an answerable question.

## How to Start with the Next Analysis

A lightweight process is enough to begin:

1. Give the input data and analytical record explicit version identifiers.
2. Declare key parameters and decision criteria near the beginning of the record.
3. Express corrections, exclusions, and transformations as explicit rules with rationales.
4. Generate tables, figures, and conclusions from the same analytical objects to reduce manual copying.
5. Before release, run from a defined initial state and preserve the source, input identifiers, environment information, and reviewed output together.

Connecting one critical evidence chain first—and then adding automated checks, environment locking, and organizational controls—is usually easier than designing a large system all at once.

## Closing Thought

The credibility of IVD performance evaluation depends not only on whether the final number is reasonable, but also on whether its analytical state is clear. An RAR treats a specific analytical execution as the record object and keeps inputs, decisions, computation, criteria, and conclusions connected.

The goal is not a supposedly “compliant file format.” It is a transparent, reconstructable, reviewable, and—when appropriate—re-executable evidence chain.

## Further Reading

1. [Regulation (EU) 2017/746 on in vitro diagnostic medical devices](https://eur-lex.europa.eu/eli/reg/2017/746/oj)
2. [Provisions for In-vitro Diagnostic Reagent Registration and Filing](https://english.nmpa.gov.cn/2024-06/05/c_993311.htm)
3. [PROV-Overview: An Overview of the PROV Family of Documents](https://www.w3.org/TR/prov-overview/)
4. [Recording provenance of workflow runs with RO-Crate](https://doi.org/10.1371/journal.pone.0309210)
5. [Reproducibility and Replicability in Science](https://doi.org/10.17226/25303)
6. [Quarto Documentation](https://quarto.org/docs/guide/)
