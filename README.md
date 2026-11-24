<img src="assets/cytoco-logo.png" width="64" alt="CytoCoScientist logo">

# CytoCoScientist

**An AI co-scientist for bioinformatics and multi-omics research.**

[System architecture](#system-architecture) · [Five case films](#case-films)

## System architecture

Given a research question and the available data, a central agent chooses whether to retrieve literature, propose a hypothesis, write a program or run an analysis. Review determines what each result supports and whether the next step should extend the current approach or revisit an earlier one. The investigation changes; the model weights stay fixed.

[![CytoCoScientist architecture: the research decision loop, a branching investigation and five applications](assets/research-cycle.png)](assets/research-cycle.png)

In **a**, follow the loop from choosing an action to reviewing its outcome. In **b**, follow a branch back to an earlier hypothesis. A shared timeline records which conclusions survived review so later steps can use the corrected interpretation.

## Case films

Panels **c–g** of the overview correspond to the five films below, in order.

### 01 · Single-cell RNA denoising

How much signal should a cell borrow from its neighbors? Follow the shift from a shared expression prior to a rule that pools counts while retaining the cell’s own profile.

[![Single-cell RNA denoising film cover](assets/OpenProblems-cover.jpg)](videos/OpenProblems_case_demo.mp4)

[Watch film · 1:06](videos/OpenProblems_case_demo.mp4)

### 02 · Lung adenocarcinoma survival

Why reject a high-scoring model? See how reviewing the way three assays were combined led to separate risk estimates for RNA, miRNA and DNA methylation.

[![Lung adenocarcinoma survival film cover](assets/TCGA-LUAD-cover.jpg)](videos/TCGA-LUAD_case_demo.mp4)

[Watch film · 1:07](videos/TCGA-LUAD_case_demo.mp4)

### 03 · Sepsis mortality

A single blood draw and a change within the same patient answer different questions. This film follows the switch to paired day 1 and day 7 samples—and why the mortality association remains unresolved.

[![Sepsis mortality film cover](assets/Sepsis-cover.jpg)](videos/Sepsis_case_demo.mp4)

[Watch film · 3:34](videos/Sepsis_case_demo.mp4)

### 04 · Paired lymph nodes in esophageal cancer

Memory B cells made up a smaller share of the B-cell population in metastatic nodes, yet the remaining memory B cells expressed more *TOP2A*. Paired nodes reveal what an average across cells can hide.

[![Paired lymph nodes in esophageal cancer film cover](assets/ESCC-cover.jpg)](videos/ESCC_case_demo.mp4)

[Watch film · 3:16](videos/ESCC_case_demo.mp4)

### 05 · Acute aortic dissection

Across patients, two blood assays pointed to the same *SMAD3* region. Follow the checks that distinguished a cross-material association from evidence of a mechanism within cells.

[![Acute aortic dissection film cover](assets/Anzhen-cover.jpg)](videos/Anzhen_case_demo.mp4)

[Watch film · 1:14](videos/Anzhen_case_demo.mp4)
