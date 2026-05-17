FROM debian:12-slim

ARG GENOMESCOPE_VERSION=2.1.0
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            r-base-core \
            r-cran-argparse \
            r-cran-jsonlite \
            r-cran-minpack.lm; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      sleep 5; \
    done; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/tbenavi1/genomescope2.0/archive/refs/tags/v${GENOMESCOPE_VERSION}.tar.gz" \
      -o genomescope.tar.gz; \
    echo "40d310c0024f67d880e9f072d4fbf1c75c644e63ea5699f57ea9e71a52e3a6b2  genomescope.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/genomescope; \
    tar -xzf genomescope.tar.gz --strip-components=1 -C /opt/genomescope; \
    R CMD INSTALL /opt/genomescope; \
    install -m 0755 /opt/genomescope/genomescope.R /usr/local/bin/genomescope.R; \
    rm -rf /tmp/build

RUN set -eux; \
    genomescope.R --version | grep -F "GenomeScope 2.0" >/dev/null; \
    genomescope.R --help | grep -F "input histogram file" >/dev/null; \
    Rscript -e "stopifnot(as.character(packageVersion('genomescope')) == '${GENOMESCOPE_VERSION}'); library(argparse); library(jsonlite); library(minpack.lm); library(genomescope)"; \
    mkdir -p /tmp/genomescope-check; \
    genomescope.R -i /opt/genomescope/tests/inputk21.hist -o /tmp/genomescope-check/output -k 21 --json_report >/tmp/genomescope-check/run.log 2>&1; \
    test -s /tmp/genomescope-check/output/summary.txt; \
    test -s /tmp/genomescope-check/output/linear_plot.png; \
    test -s /tmp/genomescope-check/output/log_plot.png; \
    test -s /tmp/genomescope-check/output/report.json; \
    rm -rf /tmp/genomescope-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=genomescope
