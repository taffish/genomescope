taf-genomescope 2.1.0-r1

TAFFISH wrapper for GenomeScope 2.0, a reference-free genome profiling tool
that estimates genome size, heterozygosity, repetitiveness, and related
properties from k-mer count histograms.

Usage:
  taf-genomescope [TAF-APP-OPTION]
  taf-genomescope [GENOMESCOPE-CMD] [GENOMESCOPE-ARGS...]
  taf-genomescope [GENOMESCOPE-OPTION] [GENOMESCOPE-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream option calls:
  taf-genomescope -- --version
  taf-genomescope -- --help
  taf-genomescope -- -i reads.histo -o genomescope-out -k 21

Upstream commands:
  taf-genomescope genomescope.R --version
  taf-genomescope genomescope.R --help
  taf-genomescope genomescope.R -i reads.histo -o genomescope-out -k 21

Recommended examples:
  taf-genomescope --version
  taf-genomescope genomescope.R --version
  taf-genomescope genomescope.R -i reads.histo -o genomescope-out -k 21
  taf-genomescope genomescope.R -i reads.histo -o genomescope-out -k 21 -p 4
  taf-genomescope genomescope.R -i reads.histo -o genomescope-out -k 21 -l 35 -n sample
  taf-genomescope genomescope.R -i reads.histo -o genomescope-out -k 21 --json_report
  taf-genomescope genomescope.R -i reads.histo -o genomescope-out -k 21 -m 10000
  taf-genomescope Rscript -e "library(genomescope); packageVersion('genomescope')"

Common GenomeScope options:
  -i, --input              Input k-mer histogram file
  -o, --output             Output directory
  -k, --kmer_length        K-mer length used to calculate the histogram
  -p, --ploidy             Ploidy model to use, 1 through 6, default 2
  -l, --lambda, --kcov     Initial k-mer coverage estimate
  -n, --name_prefix        Prefix for output files
  -m, --max_kmercov        Maximum k-mer coverage included in model fitting
  --json_report            Write report.json in addition to text output
  --verbose                Print additional progress messages
  --no_unique_sequence     Hide the yellow unique-sequence line in plots

Notes:
  - This command runs GenomeScope inside the TAFFISH container image.
  - The clearest command-mode form is taf-genomescope genomescope.R ...
  - taf-genomescope --help and taf-genomescope --version are handled by the
    TAFFISH command wrapper. Use taf-genomescope genomescope.R --version or
    taf-genomescope -- --version for upstream GenomeScope version output.
  - If the first argument is a GenomeScope option, taf-genomescope forwards it
    to genomescope.R, so taf-genomescope -i reads.histo -o out -k 21 also works.
  - GenomeScope expects a k-mer histogram, not FASTQ reads. Generate the
    histogram with KMC, Jellyfish, FastK, or another k-mer counter before
    running this app.
  - KMC, Jellyfish, FastK, and Smudgeplot are not bundled. Use dedicated
    TAFFISH apps or a workflow step for those tools.
  - GenomeScope is intended for relatively low-error short-read k-mer spectra.
    The upstream documentation does not recommend raw high-error long reads as
    direct input.
  - Output is written under the directory supplied with -o. Existing files may
    be overwritten by upstream GenomeScope behavior.
  - Typical outputs include summary.txt, model.txt, progress.txt,
    linear_plot.png, log_plot.png, transformed_linear_plot.png, and
    transformed_log_plot.png. Use --json_report to also write report.json.
  - This package exposes command-line GenomeScope 2.0. It does not run the
    upstream PHP/web interface as a service.

Container:
  image: ghcr.io/taffish/genomescope:2.1.0-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: GenomeScope 2.0
  source:  https://github.com/tbenavi1/genomescope2.0
  tag:     https://github.com/tbenavi1/genomescope2.0/tree/v2.1.0
  web:     http://genomescope.org/genomescope2.0/
  license: Apache-2.0
  citation: Ranallo-Benavidez, Jaron, and Schatz 2020
  doi: 10.1038/s41467-020-14998-3
  pmid: 32188846
