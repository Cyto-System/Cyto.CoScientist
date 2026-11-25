<p align="center">
  <img src="assets/cytoco-logo.png" width="88" alt="">
</p>

<h1 align="center">CytoCoScientist</h1>

<p align="center">
  <strong>Within-task recursive self-improvement (RSI)</strong><br>
  An architecture for long-horizon autonomous research
</p>

<p align="center">
  This companion to the technical report presents five studies spanning<br>
  bioinformatics algorithm development and open-ended multi-omics investigation.
</p>

<p align="center">
  <a href="#system-architecture"><strong>System architecture</strong></a>
  &nbsp;·&nbsp;
  <a href="#experiments"><strong>Experiments</strong></a>
</p>

## System architecture

CytoCoScientist implements *within-task recursive self-improvement* (RSI) under fixed model parameters. A central agent selects each research action from a persistent state that records candidate research objects and their lineages, evidence and review decisions, and the history of the investigation. After each action, review determines which results may update candidate evaluations or support scientific conclusions. The revised state informs the next decision: the agent may extend a candidate, reassess an earlier interpretation, or acquire evidence to distinguish competing explanations.

![CytoCoScientist architecture: the research decision loop, a branching investigation and five applications](assets/research-cycle.png)

**Panel a · Five architectural mechanisms**

- **Research state and agent architecture.** The main agent selects research activities from the persistent research state; outer-loop meta-review provides independent feedback on the trajectory.
- **Explicit search spaces and candidate evolution** *(lower left).* Parent selection determines which branch to extend; review feedback guides candidate revision.
- **Evidence-based execution control and research supervision.** Operation preconditions govern execution, layered review (R0–R4) assesses outputs, and completion gating checks evidence and deliverables against the research goal.
- **Long-horizon research state and experience reuse.** Task-specific contexts isolate local work; a revisable timeline and hierarchical research memory (L1–L3) preserve decisions and their supporting evidence.
- **Research skill discovery and integration.** The main agent retrieves and combines methodological skills, then refines them in light of execution outcomes and review feedback.

*Panel b illustrates one possible research trajectory through this architecture.*

## Experiments

All five studies run under fixed model parameters through the same within-task RSI loop. The two studies in **bioinformatics algorithm development** use quantitative performance metrics; the three studies in **open-ended bioinformatics inquiry** have no prespecified scalar objective.

| Case | Task type | Data | Original research objective |
| --- | --- | --- | --- |
| **01 · Single-cell RNA-seq denoising** (OpenProblems)<br>Fig. 1c | Single-omics algorithm development | Training count matrices from lung (24,540 cells), pancreas (1,937), and peripheral blood mononuclear cells (1,087). | Synthesize a general-purpose single-cell RNA-seq denoising pipeline without pre-supplied denoising code or tissue-specific tuning. Minimize equally weighted mean squared error (MSE) across the three tissues. |
| **02 · Lung adenocarcinoma survival** (TCGA-LUAD)<br>Fig. 1d | Multi-omics algorithm development | RNA sequencing, miRNA expression, and DNA methylation beta values from 420 patients: 336 for training and 84 for evaluation. Candidate programs have no access to evaluation survival outcomes. | Synthesize and evolve a multi-omics survival risk prediction pipeline without pre-supplied survival code to maximize Harrell’s concordance index (C-index) on the 84-patient evaluation split. |
| **03 · Sepsis mortality**<br>Fig. 1e | Open-ended inquiry & cross-cohort discovery | Only CMAISE, a restricted-access cohort requiring an application, was provided. CytoCoScientist independently identified and assessed additional public studies and datasets. | Propose hypotheses about measurable molecular changes associated with mortality, without prespecifying an infection source or mechanism. For each hypothesis proposed for testing, specify a prediction that distinguishes the proposed explanation from alternatives such as illness severity, blood-cell composition, organ clearance capacity, or treatment background. |
| **04 · Lymph-node metastasis in esophageal squamous cell carcinoma**<br>Fig. 1f | Single-omics bioinformatics analysis | 110 single-cell libraries from 40 patients. CytoCoScientist identified 12 patients with paired nodes profiled on the C4 platform, comprising 102,676 B and plasma cells. | Compare B- and plasma-cell composition, states, and gene expression between metastatic and tumor-free nodes from the same patient. Distinguish recurrent from patient-specific responses and propose questions for independent validation, without assuming a dominant response. |
| **05 · Acute aortic dissection**<br>Fig. 1g | Multi-omics integrative analysis | 13 preoperative patients and 5 healthy controls. A single blood draw per participant provided PBMC single-cell transcriptomics and single-cell chromatin accessibility, plasma proteomics, cell-free DNA methylation, and whole-genome sequencing data. | Compare cases and controls within each modality, then investigate associations linking genetic variation, epigenetic regulation, cell-type-specific transcription, protein abundance, and phenotype. Prioritize disease-associated cell populations and molecular features, screen for potential early-detection biomarkers, and propose experimental validation plans for high-priority biomarkers and candidate pathogenic pathways. |

### Fig. 1c · Redesigning the single-cell RNA-seq denoising operator

When further tuning of empirical Bayes shrinkage yielded little improvement, CytoCoScientist changed how each cell drew on its neighbors. The new operator pooled counts in a single step across reciprocal neighbors, restricted the genes retained from that step, and mixed the result with the cell’s observed profile. Mean squared error across the three tissues fell from 0.2723 before the redesign to 0.1940 after it. Subsequent refinements brought it to **0.1919**, below the published MAGIC baseline (0.2013).

https://github.com/user-attachments/assets/e70500f2-abc5-4422-a5d8-9ed3871bf908

### Fig. 1d · Revising multi-omics risk prediction in lung adenocarcinoma

A model that concatenated features from three assays achieved a C-index of 0.6382, but review identified a mismatch in scale across assays. CytoCoScientist retained a lower-scoring alternative (0.5954) that estimated risk separately for each assay. Aligning the three risk estimates to training-set percentiles and averaging them yielded a **C-index of 0.6458**. The same 84-patient split guided model selection, so this score does not constitute external validation.

https://github.com/user-attachments/assets/53b80c9e-4962-492d-a841-b257d2d77212

### Fig. 1e · Revising the study design for sepsis mortality

Starting with the restricted-access CMAISE cohort and no prespecified molecular hypothesis, CytoCoScientist identified public cohorts and tested competing explanations for mortality-associated patterns. Review of the single-draw comparisons led it to examine **changes within the same patient** from day 1 to day 7. Among non-survivors, mean phenylalanine rose in absolute terms but fell relative to 19 reference amino acids. Whether the relative change differs by survival outcome remains unresolved.

https://github.com/user-attachments/assets/749cd818-2f84-4550-8a93-17a737073797

### Fig. 1f · Separating cell composition from expression in paired esophageal cancer lymph nodes

Memory B cells accounted for a smaller share of the B-cell population in metastatic nodes, yet *TOP2A* expression within memory B cells increased in all 10 evaluable patient pairs. For *CXCL13*, an apparent reduction after filtering disappeared when CytoCoScientist compared **the same nine patients** before and after filtering. Most *CXCL13*-positive cells labeled as B cells in metastatic nodes also expressed T-cell markers, leaving the cellular source of the RNA unresolved.

https://github.com/user-attachments/assets/931f0666-49a2-44bd-b93b-35838f77f269

### Fig. 1g · Testing patient-level agreement across blood assays in acute aortic dissection

Across 13 patients, higher plasma cell-free DNA methylation at *SMAD3* tracked with lower chromatin accessibility in peripheral blood mononuclear cells. This was the only one of 48 prespecified cross-material comparisons to pass multiple-testing correction (ρ = −0.841; adjusted *q* = 0.0091). It supports an association across patients, not regulation within cells. At a separate locus, **CP6B**, CytoCoScientist withdrew a physical chromatin contact interpretation after tracing it to records that did not measure contact.

https://github.com/user-attachments/assets/9721d4fb-0535-4a88-a730-2000f1529d7a
