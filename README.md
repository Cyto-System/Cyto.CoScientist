<p align="center">
  <a href="https://github.com/Cyto-System">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cyto-System/.github/main/profile/assets/cyto_logo_dark.svg">
      <img src="https://raw.githubusercontent.com/Cyto-System/.github/main/profile/assets/cyto_logo_light.svg" width="28" height="28" align="absmiddle" alt="Cyto System">
    </picture>
  </a>
  &nbsp;Cyto Model Family · <strong>Scientific Discovery Coordination Layer</strong><br>
  <sub>Beijing Zhongguancun Academy · BGI Research</sub>
</p>

<p align="center">
  <img src="assets/cytoco_logo_cell.gif" width="120" height="120" alt="Cyto.CoScientist animated cell logo">
</p>

<h1 align="center">Cyto.CoScientist</h1>

<p align="center"><strong>Within-Task Recursive Self-Improvement for Long-Horizon Autonomous Biological Research</strong></p>

<p align="center">
  <a href="https://arxiv.org/abs/2611.37495"><img src="https://img.shields.io/badge/arXiv-2611.37495-b31b1b.svg" alt="arXiv:2611.37495"></a>
  <a href="https://cyto-system.github.io/#model-coscientist"><img src="https://img.shields.io/badge/Website-cyto--system.github.io-059669.svg" alt="Project Website"></a>
  <a href="https://github.com/Cyto-System"><img src="https://img.shields.io/badge/Family-Cyto%20System-1B6B63.svg" alt="Family: Cyto System"></a>
  <img src="https://img.shields.io/badge/Method-Within--Task%20RSI-2B6F88.svg" alt="Method: Within-Task RSI">
  <a href="#experiments"><img src="https://img.shields.io/badge/Studies-5%20biological%20case%20studies-1B6B63.svg" alt="Studies: 5 biological case studies"></a>
</p>

<p align="center">
  This repository presents five studies spanning bioinformatics algorithm development<br>
  and open-ended multi-omics investigation.
</p>

<p align="center">
  <a href="#system-architecture"><strong>System architecture</strong></a>
  &nbsp;·&nbsp;
  <a href="#experiments"><strong>Experiments</strong></a>
</p>

## System architecture

Cyto.CoScientist implements *within-task recursive self-improvement* (RSI) under fixed model parameters. A central agent selects each research action from a persistent state that records candidate research objects and their lineages, evidence and review decisions, and the history of the investigation. After each action, review determines which results may update candidate evaluations or support scientific conclusions. The revised state informs the next decision: the agent may extend a candidate, reassess an earlier interpretation, or acquire evidence to distinguish competing explanations.

![Cyto.CoScientist architecture: the research decision loop, a branching investigation and five applications](assets/research-cycle.png)

**Fig. 1a · Five architectural mechanisms**

- **Research state and agent architecture.** The main agent selects research activities from the persistent research state; outer-loop meta-review provides independent feedback on the trajectory.
- **Explicit search spaces and candidate evolution** *(lower left).* Parent selection determines which branch to extend; review feedback guides candidate revision.
- **Evidence-based execution control and research supervision.** Operation preconditions govern execution, layered review (R0–R4) assesses outputs, and completion gating checks evidence and deliverables against the research goal.
- **Long-horizon research state and experience reuse.** Task-specific contexts isolate local work; a revisable timeline and hierarchical research memory (L1–L3) preserve decisions and their supporting evidence.
- **Research skill discovery and integration.** The main agent retrieves and combines methodological skills, then refines them in light of execution outcomes and review feedback.

*Fig. 1b illustrates one possible research trajectory through this architecture.*

## Experiments

All five studies run under fixed model parameters through the same within-task RSI loop. The two studies in **bioinformatics algorithm development** use quantitative performance metrics; the three studies in **open-ended bioinformatics inquiry** have no prespecified scalar objective.

| Case | Task type | Data | Original research objective |
| --- | --- | --- | --- |
| **01 · Single-cell RNA-seq denoising** (OpenProblems)<br>Fig. 1c | Single-omics algorithm development | Training count matrices: 24,540 lung cells, 1,937 pancreatic cells, and 1,087 peripheral blood mononuclear cells (PBMCs). | Synthesize a general-purpose single-cell RNA-seq denoising pipeline without pre-supplied denoising code or tissue-specific tuning. Minimize equally weighted mean squared error (MSE) across the three tissues. |
| **02 · Lung adenocarcinoma survival** (TCGA-LUAD)<br>Fig. 1d | Multi-omics algorithm development | RNA sequencing, miRNA expression, and DNA methylation beta values from 420 patients: 336 for training and 84 for evaluation. Candidate programs have no access to evaluation survival outcomes. | Synthesize and evolve a multi-omics survival risk prediction pipeline without pre-supplied survival code to maximize Harrell’s concordance index (C-index) on the 84-patient evaluation split. |
| **03 · Sepsis mortality**<br>Fig. 1e | Open-ended inquiry & cross-cohort discovery | Only CMAISE, a restricted-access cohort requiring an application, was provided. Cyto.CoScientist independently identified and assessed additional public studies and datasets. | Propose hypotheses about measurable molecular changes associated with mortality, without prespecifying an infection source or mechanism. For each hypothesis proposed for testing, specify a prediction that distinguishes the proposed explanation from alternatives such as illness severity, blood-cell composition, organ clearance capacity, or treatment background. |
| **04 · Lymph-node metastasis in esophageal squamous cell carcinoma**<br>Fig. 1f | Single-omics bioinformatics analysis | 110 single-cell libraries from 40 patients. Cyto.CoScientist identified 12 patients with paired nodes profiled on the C4 platform, comprising 102,676 B and plasma cells. | Compare B- and plasma-cell composition, states, and gene expression between metastatic and tumor-free nodes from the same patient. Distinguish recurrent from patient-specific responses and propose questions for independent validation, without assuming a dominant response. |
| **05 · Acute aortic dissection**<br>Fig. 1g | Multi-omics integrative analysis | 13 preoperative patients and 5 healthy controls. A single blood draw per participant provided PBMC single-cell transcriptomics and single-cell chromatin accessibility, plasma proteomics, cell-free DNA methylation, and whole-genome sequencing data. | Compare cases and controls within each modality, then investigate associations linking genetic variation, epigenetic regulation, cell-type-specific transcription, protein abundance, and phenotype. Prioritize disease-associated cell populations and molecular features, screen for potential early-detection biomarkers, and propose experimental validation plans for high-priority biomarkers and candidate pathogenic pathways. |

### Single-cell denoising: redesigning the operator when shrinkage stalled

In cells with many observed transcripts, adding pseudocounts gave neighboring cells too little influence. Cyto.CoScientist retained the reciprocal-neighbor graph but replaced empirical Bayes shrinkage with a single count-propagation step. The new operator limited which genes received pooled signal and mixed that signal with each cell’s own profile to reduce oversmoothing. On the fixed OpenProblems split, the same rule across all three tissues achieved **4.7% lower mean squared error** than the published MAGIC baseline.

https://github.com/user-attachments/assets/7a96f688-5ea4-4168-9a1e-4f39cba8bc80

[Original MP4 (1:23)](videos/OpenProblems_case_demo_v5.mp4)

### Lung adenocarcinoma: choosing a survival model on more than its score

Cyto.CoScientist rejected a candidate that combined features from three assays without calibrating their scales, despite its C-index of 0.6382. It developed a lower-scoring alternative (0.5954) that estimated risk separately for each assay. Converting those estimates to training-set percentiles before averaging them yielded a C-index of **0.6458**, 0.0508 above the DeepProg baseline on the same split. The 84-patient evaluation split informed model selection; it was not an external validation cohort.

https://github.com/user-attachments/assets/a615e4d3-61b0-4128-9901-4331cce39361

[Original MP4 (1:28)](videos/TCGA-LUAD_case_demo_v5.mp4)

### Sepsis mortality: from single blood draws to within-patient trajectories

Given a clinical question but no prespecified molecular hypothesis, Cyto.CoScientist identified public cohorts and tested competing explanations for patterns in single blood draws. In two cohorts, S100A8 and S100A9 could both be high even when APOA1 was relatively preserved. A single draw could not reveal whether those proteins had changed together over time. Cyto.CoScientist therefore redesigned the second round around changes from day 1 to day 7 within each patient. Relative to 19 reference amino acids, phenylalanine declined on average in both groups, but less so in non-survivors. The 95% confidence interval for the between-group difference included zero, leaving the mortality association unresolved.

https://github.com/user-attachments/assets/ecc5c8b8-09d9-4fb9-b1bc-74a79f6b642a

[Original MP4 (1:21)](videos/Sepsis_case_demo_v5.mp4)

### Esophageal cancer: distinguishing B-cell state changes from uncertain RNA origin

In paired lymph nodes, memory B cells made up a smaller share of the B-cell population in metastatic nodes, yet *TOP2A* expression within memory B cells was higher in metastatic nodes in all 10 evaluable pairs. For *CXCL13*, an apparent decrease after filtering disappeared when the comparison used the same nine patients. Most *CXCL13*-positive cells labeled as B cells in metastatic nodes also carried T-cell markers. The data thus support a within-state change in *TOP2A*; assigning *CXCL13* to B cells requires localization in tissue.

https://github.com/user-attachments/assets/c3de8dc4-db96-454f-a250-f1abae5fdb89

[Original MP4 (1:30)](videos/ESCC_case_demo_v6.mp4)

### Acute aortic dissection: testing which cross-omics associations hold across patients

Group averages suggested that both PBMC *MMP8* RNA and plasma MMP8 protein were elevated, yet one patient had high plasma protein without elevated PBMC *MMP8* RNA. Aligning measurements by patient identified a regional association at *SMAD3*: higher plasma cfDNA methylation tracked with lower PBMC chromatin accessibility across 13 cases. This does not establish regulation within cells. At CP6B, Cyto.CoScientist withdrew a proposed physical chromatin contact after review found no direct contact measurement.

https://github.com/user-attachments/assets/338e01a6-ab6a-429d-98a5-d05e391e3c05

[Original MP4 (1:25)](videos/Anzhen_case_demo_v5.mp4)

## Cyto.CoScientist in the Cyto Family

**Cyto.CoScientist** is the scientific discovery coordination layer of the **Cyto** model family. Its role is to bring together evidence from the family’s spatial and temporal axes, formulate testable biological hypotheses, and identify what evidence would distinguish competing explanations.

This repository presents five studies in bioinformatics algorithm development and open-ended multi-omics research. They illustrate within-task recursive self-improvement: as new results are reviewed, Cyto.CoScientist revises its hypotheses, programs, or analysis plans while the underlying model parameters remain fixed.

Explore the [**Cyto-System** model family](https://github.com/Cyto-System).

## Institutions

**Cyto.CoScientist** is jointly developed by **Beijing Zhongguancun Academy** and **BGI Research**.

## Citation

If you use **Cyto.CoScientist** in your research, please cite the [technical report](https://arxiv.org/abs/2611.37495) ([PDF](https://arxiv.org/pdf/2611.37495)).

```bibtex
@article{huo2026cytocoscientist,
  title         = {{CytoCoScientist}: Within-Task Recursive Self-Improvement for Autonomous Biological Research},
  author        = {Huo, Jun and Pang, Junjie and Liao, Kai and Jin, Ruofan
                   and Wang, Chuan and Wang, Yue and Shi, Xiaofeng and Wang, Di
                   and Li, Qiuyi and He, Yuan and Gao, Yan and Zhang, Xiaorong
                   and Sun, Meng and Zhang, Qian and Zhang, Yong and Deng, Ziqing
                   and Li, Yuxiang and Qin, Tao and Xu, Xun and Liu, Haiguang
                   and Yin, Qijin and Li, Shaoshuai},
  journal       = {arXiv preprint arXiv:2611.37495},
  year          = {2026},
  eprint        = {2611.37495},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2611.37495}
}
```

## License & Upstream Data Attribution

See the repository’s [Apache License 2.0](LICENSE). For datasets used in the five studies, cite the original data sources listed in the technical report’s Supplementary Information and follow each provider’s access and reuse terms.

The CMAISE cohort (PRJCA006118) and the in-house esophageal cancer and acute aortic dissection cohorts require data-provider authorization and are not available for public redistribution.
