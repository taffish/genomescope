# GenomeScope 2.0

GenomeScope estimates genome size, heterozygosity and repeat content from k-mer count histograms without a reference genome.

GenomeScope 2.0 is developed by the [GenomeScope 2.0 project](http://genomescope.org/genomescope2.0/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `genomescope` · `2.1.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/genomescope/2.1.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/genomescope) and [GHCR](https://github.com/taffish/genomescope/pkgs/container/genomescope).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**GenomeScope 2.0** ships as R package `genomescope` 2.1.0. Use `genomescope.R` for command-line profiling or `Rscript` to load the package in a script. Supply a precomputed k-mer histogram. The package excludes k-mer counters and the web interface. Existing output files may be overwritten.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install genomescope 2.1.0-r1
```

## Quick Start

Supply `reads.histo`, a histogram of 21-mer counts, not raw reads. Use a new writable `genomescope-out/` directory.

```sh
taf-genomescope-v2.1.0-r1 genomescope.R  -i reads.histo  -o genomescope-out  -k 21
```

Read `genomescope-out/summary.txt` for the estimates and inspect the fitted model in `genomescope-out/linear_plot.png`.

## Usage

Show TAFFISH app help:

```sh
taf-genomescope --help
```

Show the TAFFISH package version:

```sh
taf-genomescope --version
```

Show the upstream GenomeScope version:

```sh
taf-genomescope genomescope.R --version
taf-genomescope -- --version
```

Show upstream command help:

```sh
taf-genomescope genomescope.R --help
taf-genomescope -- --help
```

Run GenomeScope on a k-mer histogram:

```sh
taf-genomescope genomescope.R \
  -i reads.histo \
  -o genomescope-out \
  -k 21
```

Use the default command directly when the first argument is an upstream option:

```sh
taf-genomescope -i reads.histo -o genomescope-out -k 21
```

Set ploidy, an initial k-mer coverage estimate, and a name prefix:

```sh
taf-genomescope genomescope.R \
  -i reads.histo \
  -o genomescope-out \
  -k 21 \
  -p 4 \
  -l 35 \
  -n sample
```

Write a JSON report in addition to the text summary:

```sh
taf-genomescope genomescope.R \
  -i reads.histo \
  -o genomescope-out \
  -k 21 \
  --json_report
```

Limit the maximum k-mer coverage included in model fitting:

```sh
taf-genomescope genomescope.R \
  -i reads.histo \
  -o genomescope-out \
  -k 21 \
  -m 10000
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the in-container command. For normal GenomeScope usage, naming the upstream
`genomescope.R` script explicitly is the clearest form:

```sh
taf-genomescope genomescope.R -i reads.histo -o genomescope-out -k 21
taf-genomescope Rscript -e "library(genomescope); packageVersion('genomescope')"
```

The `--` separator is useful for option-leading arguments sent to the default
`genomescope.R` command:

```sh
taf-genomescope -- --help
taf-genomescope -- --version
taf-genomescope -- -i reads.histo -o genomescope-out -k 21
```

This README lists common usage patterns, not the full upstream manual. Use the
upstream help for the complete option list:

```sh
taf-genomescope genomescope.R --help
```

### TAFFISH help

```sh
taf-genomescope-v2.1.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/genomescope/2.1.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

GenomeScope does not count k-mers from FASTQ files by itself. It expects a
histogram where the first column is k-mer multiplicity and the second column is
the number of k-mers observed at that multiplicity.

The upstream documentation recommends generating the histogram with tools such
as KMC or Jellyfish. Those tools are separate workflow steps and are not
bundled in this image:

```sh
kmc -k21 -t10 -m64 -ci1 -cs10000 @FILES reads tmp/
kmc_tools transform reads histogram reads.histo -cx10000
```

```sh
jellyfish count -C -m 21 -s 1000000000 -t 10 *.fastq -o reads.jf
jellyfish histo -t 10 reads.jf > reads.histo
```

Use dedicated TAFFISH apps or a future TAFFISH flow to generate the histogram,
then pass the resulting `.histo` file to `taf-genomescope`.

### Outputs

GenomeScope writes its results to the output directory specified by `-o`.
Typical outputs include:

```text
summary.txt
model.txt
progress.txt
linear_plot.png
log_plot.png
transformed_linear_plot.png
transformed_log_plot.png
report.json              when --json_report is used
```

Optional advanced modes may also write files such as `fitted_hist.png`,
`lookup_table.txt`, or testing summaries.

## Technical Details

Release: [v2.1.0-r1](https://github.com/taffish/genomescope/tree/v2.1.0-r1) · [Package manifest](https://github.com/taffish/genomescope/blob/9544eba68cdd9d259253f8d990eb1a1b02e5a9f6/taffish.toml) · Image: `ghcr.io/taffish/genomescope:2.1.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [GenomeScope 2.0](https://github.com/tbenavi1/genomescope2.0),
a reference-free genome profiling tool that estimates genome size,
heterozygosity, repetitiveness, and related properties from k-mer count
histograms.

This repository packages upstream GenomeScope 2.0 tag `v2.1.0` as a TAFFISH
tool app. It installs the upstream R package and exposes the command-line
`genomescope.R` script through the versioned `taf-genomescope` command.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install genomescope
```

Install the exact release:

```sh
taf install genomescope 2.1.0-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: genomescope
command: taf-genomescope
version: 2.1.0-r1
kind: tool
image: ghcr.io/taffish/genomescope:2.1.0-r1
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, installs R and the required R packages from Debian packages,
downloads the upstream `v2.1.0` source tag, verifies the archive checksum,
installs the upstream R package, and installs `genomescope.R` on `PATH`.

Included runtime components:

```text
genomescope.R
R
Rscript
R package: genomescope 2.1.0
R package: argparse
R package: jsonlite
R package: minpack.lm
```

KMC, Jellyfish, FastK, Smudgeplot, and FASTQ preprocessing tools are not
included. They are upstream-adjacent tools for generating histograms or
follow-up analysis, not hidden runtime dependencies of `genomescope.R`.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

The TAFFISH metadata declares a Docker smoke check:

```text
exist: genomescope.R, R, Rscript
test:  genomescope.R reports GenomeScope 2.0
test:  upstream command help is available
test:  required R packages load and genomescope package version is 2.1.0
test:  upstream test histogram runs locally and writes summary, PNG plots, and JSON report
```

During TAFFISH Hub indexing, this smoke metadata verifies the installed R
runtime, command-line script, package version, plotting path, and a minimal
real modeling path. It does not validate biological accuracy on large
histograms or generate k-mer histograms from raw reads.

Each smoke command is self-contained because the public index runs every
`[smoke].test` entry in a fresh temporary container. No smoke entry depends on
files created by an earlier entry.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Apache-2.0.

### Upstream

- Source: <https://github.com/tbenavi1/genomescope2.0>
- Tag: <https://github.com/tbenavi1/genomescope2.0/tree/v2.1.0>
- Web tool: <http://genomescope.org/genomescope2.0/>
- Upstream license: Apache-2.0
- Citation: Ranallo-Benavidez, Jaron, and Schatz 2020
- DOI: `10.1038/s41467-020-14998-3`
- PMID: `32188846`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
