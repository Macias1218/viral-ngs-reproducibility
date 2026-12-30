# Viral-ngs v1.25.0 Reproducibility Project
## Environment Recovery Guide

### Project information
- Computing system: Northeastern University Explorer HPC
- Scheduler: Slurm
- Historical pipeline: viral-ngs v1.25.0
- Original project path: /scratch/$USER/viral_ngs_reproduction
- Backup path: /courses/BINF6310.202710/students/macias.a/viral_ngs_backup
- Backup created: November 18, 2026

### Backed-up components
- viral-ngs-v1.25.0/: Historical source code and bundled test files
- conda_envs/: Installed Conda environments
- containers/: Apptainer container images
- config/: Modified dependency requirements
- docs/, logs/, results/, scripts/: Project directories

### Important notes
- Restore files to the original scratch path when possible.
- Conda environments may contain absolute paths.
- The historical software environment is incomplete.
- Novoalign was unavailable through the attempted installation method.
- BWA may need to run outside the historical container.
- Verify restored files and test software execution before analysis.
- Confirm course storage retention before relying on this backup long-term.

### Restore project after scratch purge

1. Log in to Explorer and obtain an appropriate compute session.
2. Restore the project using:

mkdir -p "/scratch/$USER/viral_ngs_reproduction"

rsync -avh \
  "/courses/BINF6310.202710/students/$USER/viral_ngs_backup/" \
  "/scratch/$USER/viral_ngs_reproduction/"

3. Recreate the empty data directories as needed.
4. Verify the restored files against the backup.
5. Test the historical Python interpreter and viral-ngs scripts.

Important: The backup directory contains RECOVERY_GUIDE.md.
Restoring it into scratch is harmless.

## Backup update: November 30, 2026

### Additional backed-up components

- data/: Simulated read and consensus ZIP archives,
  extracted paired-end FASTQ files, reference FASTAs,
  and BWA reference indexes.
- results/SIM_B_lowcov_nocont/: Unaligned BAM,
  BWA-aligned SAM, and BWA-aligned BAM.

### Data and analysis status

- Dataset: SIM_B_lowcov_nocont
- Paired-end reads: 8,800 pairs (17,600 reads)
- BWA version: 0.7.18-r1243-dirty
- Samtools version: 1.9
- BWA mapped reads: 100%
- BWA properly paired reads: 99.48%
- BWA alignment was performed as a diagnostic analysis.
- Its role in the published workflow remains unverified.

### Backup verification

- 22 additional files transferred successfully.
- Research backup checked using rsync --checksum --dry-run.
- No file differences or transfer errors reported.
- Individual course storage quota could not be verified.

### Recovery changes

- The data directory is now included in the backup.
- The original rsync restore command will also restore
  the backed-up research data and results.

### Next analysis step

- Retrieve scripts/vngs.sh from Zenodo record 19188632.
- Inspect the authors' actual viral-ngs workflow.
- Determine required preprocessing and assembly parameters.
- Document any necessary software substitutions.

## November 30, 2026 - End-of-day update

### Completed
- Retrieved and inspected authors' benchmarking scripts.
- Identified simulation mode: sim_simref.
- Selected HXB2 as the candidate assembly reference.
- Retrieved HXB2 reference and Nextera adapter FASTA.
- Verified normalized BAM read identifiers.
- Confirmed historical assemble_spades command compatibility.
- Successfully coordinate-sorted unaligned BAM using Picard.
- Validated sorted BAM: 17600 reads, 8800 pairs,
  zero mapped reads, SO:coordinate.
- Copied unaligned_sorted.bam to persistent backup.

### Outstanding dependencies
Required by viral-ngs v1.25.0:
- SPAdes 3.12.0
- Trimmomatic 0.38
- PRINSEQ 0.20.4

None registered in historical Conda environment
or found in configured container PATH.

### December 1 starting point
1. Check whether scratch purge occurred.
2. Restore project from persistent backup if necessary.
3. Verify restored data and software functionality.
4. Install and test historical assembly dependencies.
5. Prepare and execute assemble_spades.

### Remaining limitations
- Exact simulation-specific assembly configuration unconfirmed.
- Novoalign replacement with BWA requires implementation.
- GATK3 availability remains unresolved.
- SPAdes assembly has not yet been executed.

Target pipeline completion: December 5, 2026.
Final project deadline: December 17, 2026.


## Progress Update: 2026-12-02

### Environment Recovery

Recovered missing historical Conda environment
files, utility environment files, and raw FASTQs
from the persistent backup.

Historical Python and assembly dependencies
were successfully verified after restoration.

### Assembly Comparison

Run A: historical adapter parameters 2:30:12
Run B: authors' parameters 2:10:7:1:true

Both runs produced identical assembly FASTA
and processed BAM SHA-256 checksums.

Both assemblies contained one 8822 bp contig.
Both retained 8790 paired-end read pairs.

Run B was selected for downstream processing.

### Software Changes

Installed MUMmer4 version 4.0.0beta2.
Perl downgraded from 5.32.1 to 5.26.2.

Both assembly runs were completed before
the Perl downgrade.

PRINSEQ passed its version check after the
downgrade, but full processing was not retested.

Preserve the pre-MUMmer environment backup
separately from the updated environment.

### Order and Orient

Completed successfully with exit status 0.

Original assembly: 8822 bp
Ordered assembly: 8813 bp
N bases: 0
Excluded terminal bases: CTCTCGGCT

Independent Python validation confirmed
reverse complementation and nine-base terminal
trimming without changes to retained bases.

### Current Stopping Point

Completed through Step 91q.

Next computational stage: impute_from_reference

Input:
results/SIM_B_lowcov_nocont/run_B_authors/5VM_ordered.fasta

Assembly reference:
data/references/NCBI_HIV1_HXB2.fasta

Expected output:
results/SIM_B_lowcov_nocont/run_B_authors/5VM_ordered_imputed.fasta

### Outstanding Issues

- Verify MAFFT and imputation dependencies.
- Investigate GATK3 availability.
- Implement documented BWA substitution for Novoalign.
- Identify true simulated quasispecies ground truth.
- Confirm final assembly accuracy.
- Exact simulation-specific reference configuration
  remains unconfirmed.

### Documentation

docs/assembly_comparison_2026-12-02.md
docs/order_and_orient_2026-12-02.md


## Post-MUMmer Environment Archive

Created: 2026-12-02
Archive size: 606 MB
Creation exit status: 0
Archive integrity: PASS

Archive:
viral-ngs-v1.25.0_post_mummer_2026-12-02.tar.gz

SHA-256:
b2b4122315efa45227ca2144d456f6923ee661234be340ae5ac233a92759c14d

The original pre-MUMmer environment remains
preserved under the backup conda_envs directory.

The compressed archive contains the updated
environment with MUMmer4 4.0.0beta2 and Perl 5.26.2.

### Future restoration instructions

First verify the archive checksum:

(cd "$BACKUP" && sha256sum -c viral-ngs-v1.25.0_post_mummer_2026-12-02.tar.gz.sha256)

Only restore if checksum verification passes.

Preserve or rename any existing damaged historical
environment before extracting the archive.

Create the parent directory if necessary:

mkdir -p "$PROJECT/conda_envs"

Extract the archive:

tar -xzf "$BACKUP/viral-ngs-v1.25.0_post_mummer_2026-12-02.tar.gz" -C "$PROJECT/conda_envs"

Restore to the original environment path.

After extraction, verify Python, MUMmer,
PRINSEQ and other required dependencies
before resuming pipeline execution.

A complete restoration and functional test
of this archive has not yet been performed.

December 3, 2026 — Post-MUSCLE Recovery Point

Environment backup

Archive: viral-ngs-v1.25.0_post_muscle_2026-12-03.tar.gz

Location: $BACKUP/

Size: 606 MB

Archive integrity: PASS

SHA256: 1b6b718c1a2126d3cd4f802f9ee65fe767935a577b6c34f9d7be48716c435e54

Full restoration test: Not performed.

Previous December 2 recovery point retained.

Software changes

Installed MUSCLE 3.8.1551, build h7d875b9_6.

No other Conda package changes during MUSCLE installation.

Original MUSCLE package preserved in $BACKUP/software_packages/.

Updated explicit environment manifest saved in docs/.

GATK 3.8 acquired and verified using host Java 8.

GATK remains outside the Conda environment archive.

GATK licensing and redistribution permissions remain unverified.

Pipeline progress

Reference imputation completed using both MUMmer and MUSCLE.

Both methods produced identical FASTA files containing 9,677 nucleotides and zero ambiguous bases.

MUSCLE output selected for continued refinement because it matches the historical viral-ngs default aligner.

Reference disambiguation completed without nucleotide changes.

FASTA index and sequence dictionary generated.

Read alignment and remaining refinement steps are pending.

Reconstruction accuracy against the simulation ground truth has not yet been evaluated.

Recovery instructions

Verify the December 3 archive using the saved SHA256 checksum file.

Preserve or rename any damaged environment before restoration.

Extract the verified archive into $PROJECT/conda_envs/ to restore the original environment prefix.

Restore project results, logs, documentation, and software packages from persistent storage.

Verify Python, Biopython, MUSCLE, MUMmer, and other historical dependencies inside the Apptainer container.

Recover GATK separately from its documented source and verify its recorded checksums.

Resume refinement from the validated disambiguated reference.

Do not overwrite the updated environment with the older pre-MUMmer directory backup.

## December 4, 2026 - Recovery Checkpoint

### Completed Milestones
- Consensus refinement completed December 3.
- Consensus postprocessing completed December 4.
- Final FASTA generated and checksum verified.
- Intermediate FASTA files preserved.

### Documentation
- docs/refinement_results_2026-12-03.md
- docs/postprocessing_results_2026-12-04.md
- docs/postprocessing_explicit_2026-12-04.txt
- docs/SIM_B_lowcov_nocont_gabm_batch.conf

### Software Recovery
- Retain the December 3 post-MUSCLE environment archive.
- Postprocessing uses a separate Conda environment.
- Python 3.11.18 and Biopython 1.84.
- Restore environments to their original prefixes.
- GATK recovery instructions remain applicable.
- Full environment restoration has not been tested.

### Remaining Work
- Independent position-by-position validation.
- Identify the golden consensus.
- Downstream variant analysis.
- Ground-truth benchmarking.
- Compare results with other group members.
- Prepare final report.

The missing golden consensus limits accuracy assessment
but is not an execution blocker for variant calling.


### December 4 Postprocessing Environment Archive
- Archive: postprocessing_2026-12-04.tar.gz
- Location: persistent course backup directory
- Archive readability validation: PASS
- SHA-256:
  3b56725e769a2dc140c6f4b3c7a4335464eeb1e72d40dd3dce498b985e31d069
- Original environment prefix: $PROJECT/conda_envs/postprocessing
- Full restoration test remains outstanding.

