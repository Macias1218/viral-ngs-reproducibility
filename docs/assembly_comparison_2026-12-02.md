# Adapter Parameter Sensitivity Analysis

Dataset: SIM_B_lowcov_nocont
Software: viral-ngs v1.25.0
SPAdes: 3.12.0
Trimmomatic: 0.38
PRINSEQ: 0.20.4

## Experimental configurations

Run A: Original source, adapter parameters 2:30:12
Run B: Adapted source, adapter parameters 2:10:7:1:true

Both runs used the same sorted input BAM, software
environment, thread count, and memory limit.

## Results

Metric                         Run A     Run B
Input read pairs               8800      8800
Pairs after Trimmomatic        8800      8800
Pairs after PRINSEQ             8790      8790
Processed individual reads     17580     17580
Read retention (%)             99.89     99.89
Contig count                   1         1
Assembly length (bp)           8822      8822
N50 (bp)                       8822      8822

## SHA-256 verification

Identical FASTA checksum:
9feb5d1ec79cf014727a6501070eb3bb77597d945dd455495b33d0dda94938bc

Identical processed BAM checksum:
e99caf22bdf21e19a7ef3f8fb977bd91eca284c9861aec9e8506d4ac7f71aa6c

## Conclusion

Both adapter parameter configurations produced
identical processed BAM and de novo assembly files.

## Limitations

Only one simulated dataset was evaluated.
Intermediate trimming outputs were not independently
compared. Consensus accuracy and downstream pipeline
equivalence have not yet been evaluated.
