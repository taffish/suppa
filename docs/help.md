suppa 2.4-r1

Purpose:
  Run SUPPA2 v2.4 to generate alternative-splicing or transcript events,
  calculate PSI, test differential splicing, and cluster events.

Usage:
  taf-suppa -- --help
  taf-suppa -- --version
  taf-suppa suppa.py SUBCOMMAND [OPTIONS]
  taf-suppa HELPER [OPTIONS]

Core subcommands:
  generateEvents   Generate local events (IOE/GTF) or transcript events (IOI).
  psiPerEvent      Calculate event PSI from IOE and transcript expression.
  psiPerIsoform    Calculate transcript PSI within each gene.
  diffSplice       Test differential splicing or transcript usage.
  clusterEvents    Cluster significant events from DPSI and PSIVEC files.
  joinFiles        Combine PSI or TPM tables.

Typical workflow:
  1. Prepare a GTF containing exon rows with gene_id and transcript_id.
  2. Quantify transcript abundance separately and keep matching IDs.
  3. Generate an IOE or IOI event definition.
  4. Calculate PSI for every condition and replicate set.
  5. Run diffSplice, then optionally clusterEvents.

Examples:
  taf-suppa suppa.py generateEvents \
    -i annotation.gtf -o events -f ioe -e SE SS MX RI FL

  taf-suppa suppa.py psiPerEvent \
    -i events_SE_strict.ioe -e transcript_tpm.tsv -o sample_events

  taf-suppa suppa.py diffSplice -m empirical \
    -p control.psi treated.psi -e control.tpm treated.tpm \
    -i events_SE_strict.ioe -o control_vs_treated

  taf-suppa suppa.py clusterEvents \
    -d control_vs_treated.dpsi -p control_vs_treated.psivec \
    -g 1-3,4-6 -o clusters

Inputs:
  GTF          Exon rows must contain gene_id and transcript_id attributes.
  TPM table    Header has sample names; data rows start with transcript ID.
  IOE or IOI   Event-to-transcript mapping, normally from generateEvents.
  PSI files    Replicate order must match the corresponding TPM files.
  DPSI/PSIVEC  Paired differential outputs used by clusterEvents.

Key outputs:
  generateEvents   PREFIX_TYPE_strict.ioe/.gtf or PREFIX.ioi
  PSI/differential PREFIX.psi, PREFIX.dpsi, and PREFIX.psivec
  clustering       PREFIX.clustvec and PREFIX_scores.log

Packaged helpers:
  multipleFieldSelection.py, format_unique_fasta_RefSeq_annotation.py,
  generate_boxplot_event.py, format_Ensembl_ids.R, split_file.R,
  Volcano_MA_plot.R, and rmats_to_suppa_ids_*_events.pl.

Command mode:
  SUPPA subcommands are not standalone executables. Always write
  taf-suppa suppa.py generateEvents ... rather than taf-suppa generateEvents ...
  A real helper executable can be called directly, for example:
  taf-suppa generate_boxplot_event.py --help

Paths containing spaces:
  Preserve literal single quotes through command mode, for example:
  -i "'data/my annotation.gtf'" -o "'results/my events'"
  The inner quotes are intentional; ordinary shell quoting is not sufficient.

Upstream identity:
  taf-suppa -- --version prints SUPPA 2.3. This is the unchanged banner in
  official tag v2.4; the image separately pins the v2.4 source and checksum.

Platform and resources:
  Native linux/amd64 and linux/arm64 images are provided. SUPPA is CPU-only;
  it needs no database, GPU, service port, display server, or network access.
  Static Python plots use a headless backend.

Boundaries:
  Alignment, transcript quantification, annotation downloads, and UCSC browser
  visualization are external steps. Volcano_MA_plot.R is an upstream editable
  example with hard-coded paths, not a general argument-driven plotting CLI.
Manual: https://github.com/comprna/SUPPA/blob/v2.4/README.md

Wrapper options:
  taf-suppa --help       Show this TAFFISH help.
  taf-suppa --version    Show TAFFISH package version.
  taf-suppa --compile    Print the generated wrapper shell.
  taf-suppa -- --help    Pass --help to the default upstream command.
