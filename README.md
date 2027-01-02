# HISAT2

HISAT2 aligns DNA or RNA sequencing reads to an indexed reference and reports the alignments in SAM format.

HISAT2 is developed by the [HISAT2 project](https://daehwankimlab.github.io/hisat2/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `hisat2` · `2.2.3-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/hisat2/2.2.3-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/hisat2) and [GHCR](https://github.com/taffish/hisat2/pkgs/container/hisat2).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**HISAT2 2.2.3** includes small and large index binaries. Select a program after the TAFFISH launcher.

- **Alignment and indexes** use `hisat2`, `hisat2-build`, `hisat2-inspect` and `hisat2-repeat`. The image also includes `samtools`.
- **Annotation helpers** include `hisat2_extract_splice_sites.py`, `hisat2_extract_exons.py`, `extract_splice_sites.py` and `extract_exons.py`.
- **Variants and reads** are covered by `hisat2_extract_snps_haplotypes_UCSC.py`, `hisat2_extract_snps_haplotypes_VCF.py`, `hisat2_simulate_reads.py` and `hisat2_read_statistics.py`.

Prebuilt genome indexes are separate. Recipes under `/opt/hisat2/scripts` can download large references. Six legacy recipes need the absent `bowtie2-build` program. The developer script `sa.py` depends on Bowtie 2 and Python 2 and cannot run as shipped.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install hisat2 2.2.3-r1
```

## Quick Start

Place the reference FASTA `genome.fa` in a writable directory and reserve `genome` as a new index basename.

```sh
taf-hisat2-v2.2.3-r1 hisat2-build genome.fa genome
```

Look for the index files with the `genome` prefix and `.ht2` extension in the working directory.

## Usage

Show TAFFISH app help:

```sh
taf-hisat2 --help
```

Show the TAFFISH package version:

```sh
taf-hisat2 --version
```

Show the upstream HISAT2 version:

```sh
taf-hisat2 hisat2 --version
taf-hisat2 -- --version
```

Show upstream command help:

```sh
taf-hisat2 hisat2 --help
taf-hisat2 hisat2-build --help
taf-hisat2 hisat2-inspect --help
```

Build an index:

```sh
taf-hisat2 hisat2-build genome.fa genome
```

Align single-end FASTQ reads:

```sh
taf-hisat2 hisat2 -x genome -U reads.fq.gz -S output.sam
```

Align paired-end FASTQ reads:

```sh
taf-hisat2 hisat2 -x genome -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S output.sam
```

Align FASTA reads and disable spliced alignment for DNA-seq style mapping:

```sh
taf-hisat2 hisat2 -f -x genome -U reads.fa -S output.sam --no-spliced-alignment
```

Use known splice sites or exons extracted from a GTF:

```sh
taf-hisat2 hisat2_extract_splice_sites.py genes.gtf > splicesites.txt
taf-hisat2 hisat2_extract_exons.py genes.gtf > exons.txt
taf-hisat2 hisat2-build --ss splicesites.txt --exon exons.txt genome.fa genome
```

Inspect an existing index:

```sh
taf-hisat2 hisat2-inspect -n genome
taf-hisat2 hisat2-inspect -s genome
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the in-container command. For normal HISAT2 usage, naming the upstream command
explicitly is the clearest form:

```sh
taf-hisat2 hisat2 -x genome -U reads.fq.gz -S output.sam
taf-hisat2 hisat2-build genome.fa genome
taf-hisat2 hisat2-inspect -n genome
```

The app also accepts the common shorthand when the first argument is a HISAT2
option:

```sh
taf-hisat2 -- --help
taf-hisat2 -x genome -U reads.fq.gz -S output.sam
```

This README lists common usage patterns, not the full upstream manual. The
TAFFISH wrapper calls the upstream `hisat2` script directly, so official HISAT2
options are available as upstream implements them. Use `taf-hisat2 hisat2
--help`, `taf-hisat2 hisat2-build --help`, and the upstream manual for the
complete option list.

### TAFFISH help

```sh
taf-hisat2-v2.2.3-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/hisat2/2.2.3-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

`hisat2-build` accepts one or more reference FASTA files and an index basename.
It writes the small-index `.ht2` files, or `.ht2l` files when a large index is
requested, using that basename.

`hisat2` accepts single-end or paired-end FASTQ/FASTA reads. The wrapper also
supports gzip and bzip2 compressed read inputs. `-S output.sam` writes SAM to a
named file; without `-S`, upstream HISAT2 writes SAM to standard output. Use
`-p N` to set the aligner thread count.

Splice-site, exon, SNP/haplotype, simulation, and read-statistics helpers write
their normal upstream text files or standard output. Keep input and output
paths inside the TAFFISH-visible working tree or another explicitly mounted
host path.

## Technical Details

Release: [v2.2.3-r1](https://github.com/taffish/hisat2/tree/v2.2.3-r1) · [Package manifest](https://github.com/taffish/hisat2/blob/7f950657c6a5a0ae250c1aef95f3ace3fec40464/taffish.toml) · Image: `ghcr.io/taffish/hisat2:2.2.3-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [HISAT2](https://daehwankimlab.github.io/hisat2/), a fast
and sensitive aligner for DNA and RNA sequencing reads.

This repository packages upstream HISAT2 2.2.3 as a TAFFISH tool app. It builds
the upstream `v2.2.3` source release and exposes the default `hisat2` command
through the versioned `taf-hisat2` wrapper.

Release `2.2.3-r1` follows the upstream release that adds native ARM builds
through a bundled SSE2NEON compatibility header. The TAFFISH build uses that
upstream SIMD implementation directly on `linux/arm64`; it retains only a
small, auditable `mask2iupac` integer portability fix for GCC on Linux ARM.

Package identity:

- name: `hisat2`
- command: `taf-hisat2`
- kind: `tool`
- version: `2.2.3-r1`
- app license: Apache-2.0
- image: `ghcr.io/taffish/hisat2:2.2.3-r1`
- upstream: HISAT2 `v2.2.3`
- runtime version: `2.2.3`

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install hisat2
```

Install the exact release:

```sh
taf install hisat2 2.2.3-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the upstream HISAT2 `v2.2.3` source tarball,
verifies its SHA-256 checksum, applies the pinned `mask2iupac` portability
patch and VCF-helper Python 3 fix, compiles HISAT2 from source, strips
non-runtime debug symbols from native binaries, and installs the runtime files
under `/opt/hisat2`.

Upstream 2.2.3 vendors SSE2NEON 1.9.1 for native ARM compilation. The upstream
third-party inventory and the SSE2NEON MIT license notice are preserved under
`/opt/hisat2/doc/`. The pinned source identity is recorded in
`/opt/hisat2/doc/TAFFISH-SOURCE.txt`:

```text
tag: v2.2.3
commit: 0d244324f98de541bce04d45c75e83bc3522f7f4
source SHA-256: b53107422e5b44ebea4b20b1a77bb9e240d6b92d654fcd7e6a6ab5d1aae86c45
portability patch SHA-256: 934f593c062ccf85371f8849561cb33466f954cb50ef75eca6a0d7d4443667ab
VCF Python 3 patch SHA-256: 31b7f50abef7e2822c8b10c920bb951a0f3a2a54db342c278384439f2f681f64
```

The local patch is the non-SIMD compilation-fix portion of the previously
used, commit-pinned Bioconda patch. It changes a table containing a `-1`
sentinel from `char` to `int` and casts its character return explicitly. This
avoids GCC's narrowing error where ARM Linux defaults to unsigned `char` while
leaving HISAT2 behavior unchanged. The complete patch origin is recorded in
the image provenance file.

The VCF helper already imports `cmp_to_key`, following upstream's Python 3
migration commit `640d0804cde16be94e4b0ba0c70c77100ff77cc6`, but the
`--genotype-vcf` branch retained one Python 2-only `sorted(..., cmp=...)`
call in both `v2.2.3` and the upstream `master` branch. The second local patch
converts that overlooked call to the same upstream `cmp_to_key` pattern. A
synthetic genotype VCF smoke exercises this branch and its `samtools faidx`
external call.

The image includes these user-facing commands and runtimes:

```text
hisat2
hisat2-build
hisat2-inspect
hisat2-align-s
hisat2-align-l
hisat2-build-s
hisat2-build-l
hisat2-inspect-s
hisat2-inspect-l
hisat2-repeat
hisat2_extract_splice_sites.py
hisat2_extract_exons.py
hisat2_extract_snps_haplotypes_UCSC.py
hisat2_extract_snps_haplotypes_VCF.py
hisat2_simulate_reads.py
hisat2_read_statistics.py
extract_splice_sites.py
extract_exons.py
python3
python
perl
gzip
bzip2
samtools
curl
```

`hisat2`, `hisat2-build`, and `hisat2-inspect` are upstream wrapper scripts.
They expect the small and large binaries to live in the same installation
directory, so the container keeps the full command set together in
`/opt/hisat2` and symlinks public commands into `/usr/local/bin`.

The runtime includes `gzip` and `bzip2` because the upstream `hisat2` wrapper
uses those executables for compressed input and selected compressed output
paths. It includes both `python` and `python3` entry points because upstream
wrappers still use `/usr/bin/env python`, while newer helper scripts use
`python3`. It includes Perl because the main `hisat2` wrapper is a Perl script.
It includes `samtools` because the VCF SNP/haplotype helper can call
`samtools faidx` in genotype-reference modes. For larger
downstream SAM/BAM work, using the dedicated `taf-samtools` and `taf-bcftools`
apps is still the cleaner TAFFISH composition.

The runtime includes `curl` and CA certificates because current
`scripts/make_*.sh` reference-building recipes download public genome files.
Those recipes require network access and can consume substantial storage; no
reference download is performed by ordinary smoke checks.

The upstream example data and index-building scripts are kept under
`/opt/hisat2/example` and `/opt/hisat2/scripts`. They are useful as references,
but they are not public commands installed into `/usr/local/bin`. Six legacy
recipes (`make_a_thaliana_tair.sh`, `make_b_taurus_UMD3.sh`,
`make_canFam2.sh`, `make_e_coli.sh`, `make_mm9.sh`, and `make_rn4.sh`) call the
separate `bowtie2-build` program. Bowtie 2 is intentionally not duplicated in
this image; use `taf-bowtie2` for those legacy Bowtie-oriented recipes. The
developer-only `scripts/sa.py` is likewise an upstream Bowtie 2/Python 2
diagnostic helper, not part of the supported HISAT2 command surface.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

</details>

<details>
<summary>Boundaries</summary>

This app packages the stable HISAT2 `v2.2.3` release from the main upstream
line. HISAT-3N is documented by upstream, but its commands live on the separate
`hisat-3n` branch and are not present in the `v2.2.3` release tarball. This app
therefore does not provide `hisat-3n`, `hisat-3n-build`, or
`hisat-3n-table`. Those should be packaged separately if TAFFISH Hub needs
first-class HISAT-3N support.

HISAT-genotype is also a separate upstream project and is not included here.

This build does not enable HISAT2 SRA access with `USE_SRA=1`, because that
requires the NCBI NGS/VDB toolkit at build and runtime. For SRA access, download
or convert reads with an SRA-focused tool first, then pass FASTQ/FASTA files to
`taf-hisat2`.

No prebuilt genome indexes are bundled. Users can build indexes with
`hisat2-build`, use their own downloaded HISAT2 indexes, or mount shared index
directories into the TAFFISH working environment.

The TAFFISH metadata declares a Docker smoke check:

```text
exist: hisat2, hisat2-build, hisat2-inspect, small/large binaries,
       helper scripts, Python, Perl, gzip, bzip2, samtools
test:  upstream version is 2.2.3 and source provenance is present
test:  the pinned Linux ARM portability patch is recorded
test:  bundled SSE2NEON inventory and MIT license notice are present
test:  upstream help is available
test:  runtime interpreters and compression tools are present
test:  helper script help and hisat2-repeat usage are available
test:  read-statistics runs on a tiny FASTQ
test:  a tiny reference can be indexed, inspected, and aligned against
test:  gzip and bzip2 read inputs are accepted
test:  a tiny large-index path runs
test:  GTF splice-site and exon helper scripts run
test:  genotype VCF extraction creates reference/backbone output via samtools
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the expected command surface, reports the pinned upstream
version, and can run representative local alignment and helper workflows. It
does not validate biological alignment quality, large genome performance,
prebuilt index downloads, SRA access, HISAT-3N, or HISAT-genotype.

Each smoke command is self-contained because the public index runs every
`[smoke].test` entry in a fresh temporary container. No smoke entry depends on
files created by an earlier entry.

</details>

<details>
<summary>Maintainer Notes</summary>

Useful checks before publishing:

```sh
taf check
docker build -t ghcr.io/taffish/hisat2:2.2.3-r1 -f docker/Dockerfile .
taf build
TAFFISH_CONTAINER_BACKEND=docker target/taf-hisat2-v2.2.3-r1 -- --version
TAFFISH_CONTAINER_BACKEND=docker target/taf-hisat2-v2.2.3-r1 hisat2 --version
taf publish --release --dry-run
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-or-later; bundled SSE2NEON under MIT.

### Upstream

- Project: HISAT2
- Homepage: <https://daehwankimlab.github.io/hisat2/>
- Source: <https://github.com/DaehwanKimLab/hisat2>
- Release: <https://github.com/DaehwanKimLab/hisat2/releases/tag/v2.2.3>
- Download: <https://github.com/DaehwanKimLab/hisat2/archive/refs/tags/v2.2.3.tar.gz>
- Source commit: `0d244324f98de541bce04d45c75e83bc3522f7f4`
- Source SHA-256: `b53107422e5b44ebea4b20b1a77bb9e240d6b92d654fcd7e6a6ab5d1aae86c45`
- Portability patch SHA-256: `934f593c062ccf85371f8849561cb33466f954cb50ef75eca6a0d7d4443667ab`
- VCF Python 3 patch SHA-256: `31b7f50abef7e2822c8b10c920bb951a0f3a2a54db342c278384439f2f681f64`
- Portability patch origin: Bioconda recipes commit
  `7231b605452eb5c582f779e9f935e93f810c6740`
- Upstream license: GPL-3.0-or-later; bundled SSE2NEON is MIT licensed
- Citations:
  - Kim D, Langmead B, Salzberg SL. HISAT: a fast spliced aligner with low memory requirements. Nature Methods, 2015. DOI: 10.1038/nmeth.3317; PMID: 25751142
  - Kim D, Paggi JM, Park C, Bennett C, Salzberg SL. Graph-based genome alignment and genotyping with HISAT2 and HISAT-genotype. Nature Biotechnology, 2019. DOI: 10.1038/s41587-019-0201-4; PMID: 31375807

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
