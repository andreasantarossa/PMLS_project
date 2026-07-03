# Computational Memory Capacity Predicts Aging and Cognitive Decline

## Introduction

This project is the final assignment for the **Physical Models of Living Systems** course, part of the Physics of Data Master’s degree program at the University of Padova (UNIPD).

The aim of the project is to investigate how **computational memory capacity (MC)**, derived from brain connectome data, relates to **aging and cognitive decline**. In particular, we analyze how memory capacity changes across different **network density regimes**, and how these changes are modulated by age and sex.

The analysis combines network neuroscience and statistical modeling to quantify the relationship between structural connectivity and cognitive performance proxies. We compute memory capacity curves, extract area-under-the-curve (AUC) measures across density bands, and evaluate age-related effects using both regression models and non-parametric group comparisons.

---

## Project Overview

The project is structured around the following analyses:

- Construction of **structural brain networks (connectomes)**
- Computation of **memory capacity (MC)** across network density thresholds
- Extraction of **AUC (Area Under the Curve)** in three density regimes:
  - Low density (2–10%)
  - Medium density (11–20%)
  - High density (21–30%)
- Statistical analysis of age effects:
  - Linear regression (AUC ~ Age + Sex)
  - Group comparison (Young vs Old)
  - Mann–Whitney U tests
  - FDR correction for multiple comparisons

---

## Repository Structure

The repository is organized as follows:

- **data**: Contains processed and raw connectome data used in the analysis, including subject-level network matrices and derived memory capacity measures.

- **plots**: Contains all figures generated during the analysis, including scatter plots, regression fits, boxplots, and summary visualizations.

- **presentation**: Contains slides and supporting images used for the final oral presentation of the project.

- **results**: Stores intermediate outputs from simulations and statistical analyses, including computed AUC values and statistical test results.

