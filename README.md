# Research Statement

[![Build Research Statement](https://github.com/inoue0426/research_statement/actions/workflows/build-pdf.yml/badge.svg)](https://github.com/inoue0426/research_statement/actions/workflows/build-pdf.yml)

Public research statement for **Yoshitaka Inoue**.

## Research vision

**From Predictive Biological Modeling to Mechanism-Guided Therapeutic Discovery**

I develop machine learning methods to understand biological responses to interventions: what mechanisms can be supported by the available data, how responses can be represented consistently, and when they transfer across biological contexts. The current focus is cancer drug response and transfer from single-cell perturbation data to patients.

My central hypothesis is that drug responses that are identifiable from perturbation data and consistently represented across machine learning models are more likely to transfer to patients. I aim to develop representation learning methods that prioritize these responses and predict when transfer is reliable from pretreatment tumor profiles.

**Last updated: December 2026**

Published version: <https://inoue0426.github.io/research_statement/>

## Research aims

1. **Identifiability:** Determine which cellular drug responses can be identified from unpaired perturbation data and how additional dynamic measurements narrow identification intervals.
2. **Representation:** Learn response representations that are consistent across models and datasets, using identification intervals to constrain predicted response heterogeneity.
3. **Transfer:** Determine when cellular drug responses transfer to patients and when individual predictions should be adjusted toward the average drug response.

## Long-term research program

- **Five years:** Establish an independent computational discovery program in mechanism-aware cancer drug-response modeling, extending the three aims to genetic perturbations, cellular dynamics and spatial tumor microenvironments with experimental collaborators.
- **Ten years:** Lead an interdisciplinary program connecting machine learning, computational biology, experimental cancer biology and therapeutic discovery, translating testable mechanistic hypotheses into better treatment strategies and new therapeutic candidates.

## Selected work

### PerturbRx
**PerturbRx: Learning Treatment-Conditioned Latent Transitions for Patient Drug Response Prediction**

Models treatment- and dose-conditioned latent changes from single-cell perturbation data and evaluates their use for patient-level treatment-response prediction. The program studies which treatment-induced responses can be identified from perturbation data, represented consistently across models, and transferred to patients.

- [Preprint](https://arxiv.org/abs/2608.21349)

### drGT
**drGT: Interpretable Drug Response Prediction with Attention-Guided Gene Attribution on a Drug-Cell-Gene Heterogeneous Graph**

A heterogeneous drug–cell–gene graph model for treatment-response prediction with gene-level attribution. Published in *BMC Bioinformatics*.

- [Paper](https://doi.org/10.1186/s12859-026-06417-z)
- [Code](https://github.com/sciluna/drGT)

### DrugAgent
**DrugAgent: Reliable Multi-Agent Integration of Conflicting Biomedical Evidence for Drug-Target Interaction Assessment**

A multi-agent framework for integrating machine-learning, knowledge-graph, and literature evidence for biomedical interaction assessment.

- [Preprint](https://arxiv.org/abs/2408.13378)
- [Code](https://github.com/sciluna/DrugAgent)

### Additional research foundations

- **BiGCN** (bioRxiv, 2024): bi-graph convolution for single-cell transcriptome imputation.
- **GraphPINE** (ICLR 2025 Workshop on Machine Learning for Genomics Explorations): interpretable graph importance propagation for drug response prediction.
- **CellMinerCDB v2.2** (*Nucleic Acids Research*, 2026): cross-database cancer-cell-line pharmacogenomics resource.
- **Drug discovery in the era of artificial intelligence** (*Health Data Science*, 2026): review of AI methods spanning target identification to clinical trials.

These publications complement the selected projects above; PerturbRx is already listed as a preprint, rather than a peer-reviewed journal article.

## Source and build

The statement is written in LaTeX:

- `main.tex` — research statement, including references
- `ewsf_three_findings_compact.pdf` — preliminary results
- `drug_dynamics_revised.pdf` — proposed research framework
- `main.pdf` — generated PDF (updated by the build workflow)

To build locally:

```bash
latexmk -pdf main.tex
```

More about my research: [inoue0426.github.io](https://inoue0426.github.io/).
