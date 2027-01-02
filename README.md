# pggb

PGGB builds a pangenome variation graph from a collection of genome sequences.

pggb is developed by the [pggb project](https://github.com/pangenome/pggb). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `pggb` · `0.7.4-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/pggb/0.7.4-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/pggb) and [GHCR](https://github.com/taffish/pggb/pkgs/container/pggb).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**PGGB 0.7.4** reports build `v0.7.4-0-ge25486b`. This Linux amd64 release includes a small HLA example. Select `pggb` after the launcher for the main program or choose a companion by name.

- **Partitioning and graph construction** include `partition-before-pggb`, `wfmash`, `seqwish`, `smoothxg`, `gfaffix` and `odgi`.
- **Variant and file tools** include `vg`, `vcfbub`, `vcfwave`, `bcftools`, `samtools`, `bgzip`, `tabix`, `bedtools` and `rtg`.
- **Sequence and report tools** include `nucmer`, `mummer`, `fastix`, `pafplot` and `multiqc`.

Supply your own project references. The runtime does not fetch them.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install pggb 0.7.4-r1
```

## Quick Start

Use a BGZF-compressed FASTA `in.fa.gz` for nine haplotypes with its `.fai` and `.gzi` indexes and a fresh `pggb-out/` path.

```sh
taf-pggb-v0.7.4-r1 -i in.fa.gz -o pggb-out -n 9 -t 16 -p 90 -s 5k
```

Look for the final variation graph in `pggb-out/` under a name ending in `.final.gfa`.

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

### Command Mode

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

### TAFFISH help

```sh
taf-pggb-v0.7.4-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/pggb/0.7.4-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| FASTA/FASTQ | assemblies or contigs to build a pangenome graph | often compressed with `bgzip` |
| `.fai` | FASTA index | required; create with `samtools faidx` |
| PAF | optional precomputed alignment | use `-a/--input-paf` to skip mapping |
| PanSN names | sample/haplotype/contig naming | recommended for haplotype inference and VCF workflows |

### Outputs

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

## Technical Details

Release: [v0.7.4-r1](https://github.com/taffish/pggb/tree/v0.7.4-r1) · [Package manifest](https://github.com/taffish/pggb/blob/8f3deeba9bfb99796d6f9bb377a4efa12b836b3f/taffish.toml) · Image: `ghcr.io/taffish/pggb:0.7.4-r1`

<details>
<summary>Package overview</summary>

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

</details>

<details>
<summary>What This App Packages</summary>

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

</details>

<details>
<summary>Scope</summary>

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

</details>

<details>
<summary>Container Contents</summary>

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

</details>

<details>
<summary>Platform and Resources</summary>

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

</details>

<details>
<summary>Boundaries</summary>

- No production reference graph, database, or external data bundle is included.
- The image does not perform runtime downloads for normal graph construction.
- The smoke test is intentionally tiny. It confirms the container and key
  command path work, but it is not a benchmark and does not validate graph
  quality on production assemblies.
- Optional VCF and MultiQC paths are covered by command availability/version
  checks; full VCF/report validation is left to larger project tests because it
  is much heavier than index smoke.

</details>

<details>
<summary>Testing</summary>

The smoke suite checks:

- `pggb` runtime version `v0.7.4-0-ge25486b`
- upstream help for `pggb` and `partition-before-pggb`
- command availability for the bundled runtime stack
- key helper versions for graph construction, VCF, reporting, and indexing
- a tiny offline PGGB path that creates FASTA index, runs `pggb`, and verifies
  `*.final.gfa`, `*.final.og`, and `*.params.yml`

All smoke tests are designed to be offline and independent under index-style
container execution.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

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

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
