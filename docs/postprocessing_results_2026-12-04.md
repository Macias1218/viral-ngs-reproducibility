# Postprocessing Results - December 4, 2026

## Objective
Document consensus postprocessing results for the
viral-ngs v1.25.0 reproducibility project.

## Dataset
SIM_B_lowcov_nocont

## Software Environment
- Python: 3.11.18
- Biopython: 1.84
- Conda: 25.9.1
- Platform: linux-64
- Environment: postprocessing
- Explicit environment manifest saved in docs.

## Results
- Refined consensus: 8811 bp
- Cropped consensus: 8605 bp
- Standardized consensus: 8605 bp
- Bases removed during cropping: 206
- Sequence retained: 97.66%
- Final sequence count: 1

## Final Nucleotide Composition
- A: 3190
- C: 1471
- G: 2019
- T: 1924
- N: 1
- Unambiguous bases: 99.9884%
- GC content: 40.56%

## Validation
- Dataset-specific and working reference checksums match.
- Cropped FASTA sequence count and length verified.
- Standardized nucleotide counts match expectations.
- Standardized FASTA contains one sequence.
- File checksum unchanged after renaming.
- Original intermediate FASTA files preserved.

## Final FASTA SHA-256
26b907d1897fe0396e7f6e9ba9dd7139bf417e5141fb7e0be402424f7522d526

## Methodological Differences
- Biopython 1.84 selected for script compatibility.
- Original authors' Biopython version unconfirmed.
- Existing 5VM filename prefix retained.

## Outstanding Limitations
- Golden consensus not yet identified.
- Definitive reconstruction accuracy not established.
- Position-by-position validation outstanding.
- Downstream variant calling not completed.
- Environment restoration not yet tested.
- Unambiguous base percentage is not assembly accuracy.

