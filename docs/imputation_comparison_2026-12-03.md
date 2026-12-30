Reference-Based Imputation Comparison

Date: December 3, 2026
Dataset: SIM_B_lowcov_nocont
Pipeline: viral-ngs v1.25.0 (adapted)

Objective

Compare the historical default MUSCLE alignment method with the alternative MUMmer alignment method during reference-based imputation.

Methods

Both imputation runs used the same ordered and oriented assembly, HXB2 reference sequence, historical viral-ngs source code, and imputation parameters. Only the alignment algorithm differed.

MUSCLE version: 3.8.1551

MUMmer version: 4.0.0beta2

Minimum length fraction: 0.5

Minimum unambiguous fraction: 0.5

Replacement length: 0

Reference indexing: Disabled during imputation because Novoalign was unavailable.

MUMmer was initially used because MUSCLE could not be downloaded directly through the HPC network proxy. MUSCLE was subsequently downloaded locally, transferred through Open OnDemand, and installed offline without reported changes to existing dependencies.

Results

Sequence

Length (bp)

N bases

Ordered assembly

8813

0

MUMmer-imputed assembly

9677

0

MUSCLE-imputed assembly

9677

0

HXB2 reference

9719

0

Both imputation commands completed with exit status 0.

Both imputed FASTA files had the following SHA-256 checksum:

eba6fbf324017d10d9e1bc02b704dc2f33ebecb746db7c3eefd877f5a22b3c5a

The two imputation methods produced identical FASTA outputs.

Interpretation

The choice of alignment algorithm did not affect the resulting imputed assembly for this test dataset. Imputation increased assembly length by a net 864 bp (9.80%).

The imputed assembly length was 99.57% of the HXB2 reference length. This percentage represents relative sequence length, not sequence identity or assembly accuracy.

Decision

Proceed with the MUSCLE-imputed assembly as the primary input for refinement because MUSCLE is the historical viral-ngs default. Retain the MUMmer output for supplementary methodological comparison.

Limitations

Only one dataset was evaluated.

Biological accuracy has not yet been assessed against simulation ground truth.

The precise positions and origins of imputed nucleotides have not been independently characterized.

Novoalign-dependent indexing was omitted.

The exact assembly reference configuration for this dataset remains unconfirmed.

Both output files contain the FASTA identifier "None", consistent with the historical source-code naming behavior.
