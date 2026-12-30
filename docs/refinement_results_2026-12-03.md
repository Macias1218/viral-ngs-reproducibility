# Assembly Refinement Results
Date: 2026-12-03
Dataset: SIM_B_lowcov_nocont
Pipeline: viral-ngs v1.25.0 adapted

## Alignment
Aligner: BWA-MEM 0.7.18
Input reads: 17600
Mapped reads: 17600 (100%)
Properly paired: 17516 (99.52%)
Minimum mapping quality: 1
Reads retained after filtering: 17600

## BAM Header Correction
Duplicate HD declaration removed.
Original alignment records preserved.
SHA256 comparison: PASS

## Duplicate Removal
Tool: Picard MarkDuplicates 2.21.1-SNAPSHOT
Input pairs: 8800
Duplicate pairs: 1109
Reads removed: 2218
Reads retained: 15382
Percent duplication: 12.6023%
Optical duplicate detection limited by simulated read names.

## GATK Refinement
GATK version: 3.8-1-0-gf15c1c3ef
Java version: 1.8.0_392-b08
RealignerTargetCreator: successful
Candidate intervals: 8
IndelRealigner: successful
Realigned reads: 15382
UnifiedGenotyper: successful
VCF records: 9677

## Consensus Generation
Minimum coverage: 3
Major allele cutoff: 0.5
Terminal N trimming: enabled
BGZIP and Tabix indexing required.
VCF content preservation verified by SHA256.

## Final Refined Assembly
Sequences: 1
Length: 8811 bp
A: 3229
C: 1521
G: 2096
T: 1964
V: 1
N: 0
SHA256:
134e69795963ae31773e71ca114bcc54557e3c12a60ea3311c3307c710600ecc

## Methodological Adaptations and Limitations
BWA substituted for unavailable Novoalign.
SAMtools used for alignment filtering and sorting.
Duplicate BAM header corrected without changing records.
GATK executed directly using host Java 8.
GATK reported a processor availability warning.
All-sites VCF output does not guarantee complete indel discovery.
InbreedingCoeff annotation unavailable for one sample.
Novoalign-specific indexing omitted.
Refined assembly accuracy remains unverified.
Postprocessing and benchmarking remain pending.
