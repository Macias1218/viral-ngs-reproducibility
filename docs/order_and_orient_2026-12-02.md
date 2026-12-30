# Order and Orient Results

Date: 2026-12-02
Dataset: SIM_B_lowcov_nocont
Configuration: Run B (authors' adapter parameters)
viral-ngs: v1.25.0-adapted
MUMmer4: 4.0.0beta2
MUMmer build: pl526he1b5a44_5

## Environment changes

Installed mummer4=4.0.0beta2.
Perl downgraded from 5.32.1 to 5.26.2.
PRINSEQ 0.20.4 passed its version check
following the downgrade.

Full PRINSEQ processing equivalence under
the older Perl version has not been tested.

## Reference and parameters

Reference: NCBI_HIV1_HXB2.fasta
Accession: K03455.1
maxgap: 200
minmatch: 10
min_pct_id: 0.6
min_contig_len: 200
min_pct_contig_aligned: 0.3
Threads: 4

HXB2 was selected as the best-supported
assembly reference. The exact simulation-specific
configuration remains unconfirmed.

## Execution

Exit status: 0
Approximate logged runtime: 1.3 seconds
Reference alignment: 682-9536
Contig alignment: 8813-1
Contig orientation: reverse

## Sequence validation

Original length: 8822 bp
Ordered length: 8813 bp
Original N bases: 0
Ordered N bases: 0
Sequence count: 1
Length retained: 99.898 percent

Exact forward match: False
Exact reverse-complement match: True
Reverse-complement start index: 9
Excluded original terminal bases: CTCTCGGCT
Matches predicted trimmed sequence: True

## Conclusion

The order_and_orient stage reverse-complemented
the original assembly and excluded nine terminal
nucleotides. All retained nucleotides matched the
corresponding reverse-complemented original
sequence exactly.

No N bases were introduced.

Whether terminal trimming improved assembly
accuracy remains unknown pending comparison
with the simulated ground truth.

## Output

results/SIM_B_lowcov_nocont/run_B_authors/5VM_ordered.fasta

## Next stage

impute_from_reference
