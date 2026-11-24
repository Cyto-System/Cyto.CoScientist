<img src="assets/cytoco-logo.png" width="64" alt="CytoCoScientist logo">

# CytoCoScientist

**An AI co-scientist for bioinformatics and multi-omics research.**

[System architecture](#system-architecture) · [Five case films](#case-films)

## System architecture

Given a research question and the available data, a central agent chooses whether to retrieve literature, propose a hypothesis, write a program or run an analysis. Review determines what each result supports and whether the next step should extend the current approach or revisit an earlier one. The investigation changes; the model weights stay fixed.

![CytoCoScientist architecture: the research decision loop, a branching investigation and five applications](assets/research-cycle.png)

In **a**, follow the loop from choosing an action to reviewing its outcome. In **b**, follow a branch back to an earlier hypothesis. A shared timeline records which conclusions survived review so later steps can use the corrected interpretation.

## Case films

Panels **c–g** of the overview correspond to the five films below, in order.

### 01 · Single-cell RNA denoising

How much signal should a cell borrow from its neighbors? Follow the shift from a shared expression prior to a rule that pools counts while retaining the cell’s own profile.

https://github.com/user-attachments/assets/426e78d3-e29c-4884-809e-e9a3502fa780

### 02 · Lung adenocarcinoma survival

Why reject a high-scoring model? See how reviewing the way three assays were combined led to separate risk estimates for RNA, miRNA and DNA methylation.

https://github.com/user-attachments/assets/c7f6b19d-3054-43b9-b9ba-cea39fa85edf

### 03 · Sepsis mortality

A single blood draw and a change within the same patient answer different questions. This film follows the switch to paired day 1 and day 7 samples—and why the mortality association remains unresolved.

https://github.com/user-attachments/assets/401efc27-20f2-4ac4-8b1f-7a4129841599

### 04 · Paired lymph nodes in esophageal cancer

Memory B cells made up a smaller share of the B-cell population in metastatic nodes, yet the remaining memory B cells expressed more *TOP2A*. Paired nodes reveal what an average across cells can hide.

https://github.com/user-attachments/assets/5e7927a2-5bd8-453f-816d-76b4e38bac9e

### 05 · Acute aortic dissection

Across patients, two blood assays pointed to the same *SMAD3* region. Follow the checks that distinguished a cross-material association from evidence of a mechanism within cells.

https://github.com/user-attachments/assets/193fddc6-c74d-4476-9eb6-579731186b65
