<img src="assets/cytoco-logo.png" width="64" alt="CytoCoScientist logo">

# CytoCoScientist

**An AI co-scientist for bioinformatics and multi-omics research.** CytoCoScientist uses the results of an analysis to decide what to try next. This showcase follows those decisions through a system diagram and five narrated studies.

[System architecture](#system-architecture) · [Five case films](#case-films)

## System architecture

Given a research question and the available data, a central agent chooses whether to retrieve literature, propose a hypothesis, write a program or run an analysis. Review determines what each result supports and whether the next step should extend the current approach or revisit an earlier one. The investigation changes; the model weights stay fixed.

![CytoCoScientist architecture: the research decision loop, a branching investigation and five applications](assets/research-cycle.png)

**How to read the architecture**

- **Explore alternatives (a–b).** The agent keeps competing hypotheses or programs rather than committing to its first answer. It can select one branch for further work and use a reviewer's critique to revise it.
- **Check what the result supports.** A program can run correctly without answering the research question. In the lung cancer study, for example, a high survival-prediction score prompted a check of how the three assays had been combined, rather than automatic acceptance of the model.
- **Carry corrections forward.** The research timeline links decisions to their supporting analyses. In the aortic dissection study, the agent withdrew a claim about chromatin contact while retaining the narrower observation that two blood assays implicated the same *SMAD3* region.

## Case films

Panels **c–g** correspond to the films below. The first two follow **method development**: how to denoise single-cell counts and combine assays for survival prediction. The final three follow **cohort investigations**: how paired samples, cell composition, and the tissue or material assayed change what a biological observation can support.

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
