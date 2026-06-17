# pggb

`pggb` packages the upstream PanGenome Graph Builder for TAFFISH.

Package identity:

- name: `pggb`
- command: `taf-pggb`
- kind: `tool`
- version: `0.7.4-r1`
- license: Apache-2.0
- upstream: https://github.com/pangenome/pggb
- upstream release: `v0.7.4`
- runtime version: `pggb --version` reports `pggb v0.7.4-0-ge25486b`
- image: `ghcr.io/taffish/pggb:0.7.4-r1`
- native platform: `linux/amd64`

## What This App Packages

PGGB builds pangenome variation graphs from a set of input sequences. The
upstream README describes the pipeline as all-to-all alignment with `wfmash`,
graph induction with `seqwish`, progressive normalization with `smoothxg` and
`gfaffix`, graph diagnostics with `odgi`, and optional VCF reporting with `vg`.

This TAFFISH package pins the upstream PGGB scripts to the official `v0.7.4`
tag and uses the upstream official PGGB container digest as a runtime source
stage:

- upstream PGGB tag: `v0.7.4`
- upstream PGGB commit: `e25486b9b219877eca82631a13953129386c8b09`
- upstream runtime source: `ghcr.io/pangenome/pggb@sha256:08bd929d8b60270719449434308fe78965f4567c45b35ea1a9558f2ee3004cc0`

The public upstream image only exposes `latest`, and that `latest` image has
already moved beyond the `v0.7.4` release script. To keep the TAFFISH package
version stable while avoiding the full upstream image size, the Dockerfile
first removes build caches and source/build directories from the official
runtime filesystem, copies the cleaned root filesystem into the final image,
then replaces `/usr/local/bin/pggb`, `partition-before-pggb`,
`/usr/local/bin/scripts/`, and the script-side `.git` metadata from the
`v0.7.4` tag.

## Scope

This app supports the upstream PGGB command-line surface, including:

- pangenome graph construction from indexed FASTA/FASTQ input
- `partition-before-pggb` sequence partitioning
- all-to-all mapping through `wfmash`
- graph induction through `seqwish`
- graph normalization through `smoothxg`
- redundant fork cleanup through `gfaffix`
- graph sorting, conversion, statistics, layout, drawing, and visualization
  through `odgi`
- optional VCF generation/decomposition through `vg`, `vcfbub`, `vcfwave`,
  `bcftools`, and related helpers
- optional MultiQC report generation

This app does not bundle project-specific references or pangenome inputs, does
not download data at runtime, and does not replace biological validation or
parameter tuning for production graph builds.

## Container Contents

The image exposes the upstream PGGB runtime stack. Key commands include:

- `pggb`, `partition-before-pggb`
- `wfmash`, `seqwish`, `smoothxg`, `gfaffix`, `odgi`
- `vg`, `vcfbub`, `vcfwave`, `vcfuniq`, `bcftools`
- `samtools`, `bgzip`, `tabix`, `pigz`, `bedtools`
- `rtg`, `nucmer`, `mummer`
- `fastix`, `pafplot`, `multiqc`
- `python3`, `Rscript`, GNU `parallel`, `bc`, and helper scripts

Upstream docs, license, source metadata, and a small HLA example FASTA are kept
under `/usr/local/share/doc/pggb/`, `/usr/local/share/licenses/pggb/`, and
`/usr/local/share/pggb/testdata/`.

The image intentionally keeps runtime components needed by the upstream PGGB
stack, but drops build-only artifacts such as Rustup toolchains, Cargo registry
and git caches, upstream source/build trees, pip caches, and temporary files.
Bundled Python wheel library directories used by reporting/plotting helpers are
registered with the runtime linker cache so their transitive shared libraries
remain resolvable after slimming.

## Usage

Show upstream help and version:

```sh
taf-pggb -- --help
taf-pggb -- --version
taf-pggb pggb --version
```

Prepare input:

```sh
taf-pggb samtools faidx in.fa.gz
```

Run a basic graph build:

```sh
taf-pggb -i in.fa.gz -o pggb-out -n 9 -t 16 -p 90 -s 5k
```

Equivalent explicit command-mode form:

```sh
taf-pggb pggb -i in.fa.gz -o pggb-out -n 9 -t 16 -p 90 -s 5k
```

Generate VCF against a reference path:

```sh
taf-pggb -i in.fa.gz -o pggb-out -n 9 -t 16 -V ref:1000
```

Run sequence partitioning before PGGB:

```sh
taf-pggb partition-before-pggb -i in.fa.gz -o parts -n 9 -t 16 -p 90 -s 5k
```

## Command Mode

TAFFISH command mode is enabled. Normal PGGB calls usually begin with options
such as `-i`, so `taf-pggb -i ...` is safe and goes to the default upstream
`pggb` command.

Use explicit command mode for helper commands:

```sh
taf-pggb partition-before-pggb --help
taf-pggb samtools faidx in.fa.gz
taf-pggb odgi version -v
taf-pggb vg version
```

If a call starts with a non-option token that is meant for upstream `pggb`, use
the explicit `taf-pggb pggb ...` form.

## Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| FASTA/FASTQ | assemblies or contigs to build a pangenome graph | often compressed with `bgzip` |
| `.fai` | FASTA index | required; create with `samtools faidx` |
| PAF | optional precomputed alignment | use `-a/--input-paf` to skip mapping |
| PanSN names | sample/haplotype/contig naming | recommended for haplotype inference and VCF workflows |

## Outputs

PGGB writes into the directory given by `-o/--output-dir`. Typical outputs
include:

- `*.final.gfa`
- `*.final.og`
- `*.params.yml`
- `*.log`
- optional visualization PNGs from ODGI
- optional MAF output with `-M`
- optional VCF and VCF stats with `-V`
- optional MultiQC report with `-m`

PGGB output filenames encode parameters by hash unless `--names-with-params` is
used.

## Platform and Resources

This package is native `linux/amd64` only. The upstream official runtime digest
is an amd64 image and includes x86-64 binaries such as `vg` and RTG tools. The
TAFFISH wrapper embeds Docker/Podman `--platform linux/amd64`, so arm64 hosts
such as Apple Silicon Macs can run it through amd64 emulation when the backend
supports that. This is not native arm64 support. Apptainer users should run on
an amd64-capable environment.

PGGB can be very resource-intensive. Runtime, memory, and disk use scale with
assembly size, number of haplotypes, graph complexity, `-s`, `-p`, `-k`, `-t`,
and POA settings. For large runs, choose `-t`, `-T`, `-D`, and output storage
deliberately; keep temporary files only when needed for debugging.

## Boundaries

- No production reference graph, database, or external data bundle is included.
- The image does not perform runtime downloads for normal graph construction.
- The smoke test is intentionally tiny. It confirms the container and key
  command path work, but it is not a benchmark and does not validate graph
  quality on production assemblies.
- Optional VCF and MultiQC paths are covered by command availability/version
  checks; full VCF/report validation is left to larger project tests because it
  is much heavier than index smoke.

## Testing

The smoke suite checks:

- `pggb` runtime version `v0.7.4-0-ge25486b`
- upstream help for `pggb` and `partition-before-pggb`
- command availability for the bundled runtime stack
- key helper versions for graph construction, VCF, reporting, and indexing
- a tiny offline PGGB path that creates FASTA index, runs `pggb`, and verifies
  `*.final.gfa`, `*.final.og`, and `*.params.yml`

All smoke tests are designed to be offline and independent under index-style
container execution.

## License and Citation

TAFFISH app packaging: Apache-2.0.

Upstream PGGB is distributed under the MIT license. Bundled third-party tools
retain their own upstream licenses inside the official PGGB runtime stack. Cite
PGGB as:

Garrison et al. Building pangenome graphs. Nature Methods (2024). DOI:
`10.1038/s41592-024-02430-3`.

Upstream resources:

- https://github.com/pangenome/pggb
- https://github.com/pangenome/pggb/releases/tag/v0.7.4
- https://pggb.readthedocs.io/
- https://github.com/pangenome/PanSN-spec
