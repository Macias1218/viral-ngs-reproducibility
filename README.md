# Viral-ngs Reproducibility Project

## Project Overview
The purpose of this project was to reproduce the viral-ngs analysis described in the original study. The pipeline was tested using HIV-1 subtype B sequencing data to assess its ability to reconstruct viral consensus seqeunces. This project highlighted the importance of evaluating software compatibility and analytical performance when applying publicly available bioinformatics tools to specific datasets.

## Research Objectives
- Reproduce the viral-ngs workflow described in the original study.
- Identify and address software compatibility and dependency challenges encountered during pipeline implementation.
- Evaluate reproducibility by examining generated consensus sequences and potential discrepancies.

## Original Study and Data Availability
- Original study- https://www.mdpi.com/1999-4915/16/12/1824?utm_source=chatgpt.com
- Zenodo data repository- https://zenodo.org/records/19188632?utm_source=chatgpt.com

## Original Study Scripts

The original study's scripts and associated materials are
available through the Zenodo repository:
https://zenodo.org/records/19188632

These materials are distributed under the Creative Commons
Attribution 4.0 International license:
https://creativecommons.org/licenses/by/4.0/

Some original scripts contain environment-specific paths and
require configuration before they can be executed on another
computing system.

## Computational Environment
The analysis was conducted using Northeastern University's high-performance computing (HPC) environment.
Compuational tolls included Linux, Slurm, Conda, and Apptainer.
The post-MUSCLE Conda environment specification contains a local package reference for MUSCLE version 3.8.1551 (build h7d875b9_6). To recreate this environment, obtain the corresponding package and update the local file URI in a copy of the environment specification.

## Results
The viral-ngs workflow generated a refined consensus sequence of 8,811 bp from the SIM_B_lowcov_nocont dataset. Following cropping and nucleotide standardization, the final consensus was 8,605 bp long and contained 99.9884% unambiguous bases, with a GC content of 40.56%.

Definitive reconstruction accuracy could not be established because the golden consensus was not identified. Position-by-position validation and downstream variant calling remain outstanding, and environment restoration has not yet been independently tested.

## Challenges and Adaptations
Challenges encountered during implementation included software dependency management, compatibility with legacy software, adapter trimming, and assembly refinement.
Changes to the original workflow and troubleshooting procedures were documented throughout the project.

## Reproducibility
Large sequencing datasets, installed software environments, and container binaries are excluded from this repository.
Researchers should obtain these resources from their original sources.

## Acknowledgements
This project was conducted as part of the Master of Science in Bioinformatics program at Northeastern University. Credit is given to the authors of the original study and developers of viral-ngs.
The viral-ngs software was developed by the Broad Institute and is distributed under a BSD-style license. This repository includes a compatibility patch for viral-ngs v1.25.0. The original software license is provided in docs/viral-ngs-LICENSE.txt. This project is independent of and is not endorsed by the Broad Institute.
