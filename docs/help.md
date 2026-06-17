pggb 0.7.4-r1

Purpose:
  PGGB builds pangenome variation graphs from FASTA/FASTQ assemblies. It
  orchestrates all-to-all mapping, graph induction, graph normalization,
  diagnostic graph visualization, optional VCF generation, and optional
  MultiQC reporting.

Usage:
  taf-pggb -- --version
  taf-pggb -- --help
  taf-pggb -i in.fa.gz -o out -n 9 -t 16 -p 90 -s 5k
  taf-pggb pggb -i in.fa.gz -o out -n 9 -t 16 -p 90 -s 5k
  taf-pggb partition-before-pggb -i in.fa.gz -o parts -n 9 -t 16

Input preparation:
  Put assemblies in one FASTA/FASTQ file.
  Compressing with bgzip is supported.
  Create the FASTA index before running:
    taf-pggb samtools faidx in.fa.gz
  Use PanSN names when possible, for example sample#hap#contig.
  If names are not PanSN-compatible, provide -n/--n-haplotypes.

Common examples:
  taf-pggb -i in.fa -o pggb-out -n 4 -t 8 -p 90 -s 5k
  taf-pggb -i in.fa.gz -o pggb-out -t 16
  taf-pggb -i in.fa -o pggb-out -n 4 -t 8 -V ref:1000
  taf-pggb -i in.fa -o pggb-out -n 4 -t 8 -m
  taf-pggb partition-before-pggb -i in.fa -o parts -n 32 -t 16

Packaged commands:
  pggb                   Upstream PGGB pipeline script.
  partition-before-pggb  Upstream partitioning helper.
  wfmash                 All-to-all mapping.
  seqwish                Graph induction.
  smoothxg               Progressive graph normalization.
  gfaffix                Redundant fork cleanup.
  odgi                   Graph conversion, layout, stats, visualization.
  vg, vcfbub, vcfwave    Optional VCF generation and decomposition.
  samtools, bcftools     FASTA/VCF indexing and statistics helpers.
  multiqc, R, Python     Optional reporting and helper-script runtime.

Outputs:
  PGGB writes into the output directory given by -o/--output-dir.
  Key products include *.final.gfa, *.final.og, logs, params YAML, optional
  visualization PNGs, optional MAF, optional VCF files, and optional MultiQC.

Platform and resources:
  This app is native linux/amd64 only. Docker and Podman runs request
  --platform linux/amd64 from src/main.taf, so arm64 hosts may use amd64
  emulation when the backend supports it. Apptainer should be used on an
  amd64-capable environment.
  PGGB can be very CPU-, memory-, disk-, and time-intensive. Set -t and -T
  deliberately, and use -D for a suitable temporary directory on large jobs.

Boundaries:
  No reference database is bundled or downloaded at runtime.
  The image bundles the upstream PGGB runtime stack; full scientific validation
  still depends on input quality, naming, graph parameters, and resource sizing.
  The smoke test uses a tiny synthetic graph path and does not benchmark or
  validate production-scale pangenome builds.

Detailed documentation:
  https://github.com/pangenome/pggb
  https://pggb.readthedocs.io/
  https://github.com/pangenome/PanSN-spec

Wrapper options:
  taf-pggb --help       Show this TAFFISH help.
  taf-pggb --version    Show TAFFISH wrapper version.
  taf-pggb --compile    Compile the TAFFISH wrapper.
  taf-pggb -- --help    Pass option-leading help to upstream pggb.
