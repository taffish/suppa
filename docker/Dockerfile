ARG DEBIAN_IMAGE=debian:12-slim@sha256:7b140f374b289a7c2befc338f42ebe6441b7ea838a042bbd5acbfca6ec875818

FROM ${DEBIAN_IMAGE} AS source

ARG SUPPA_VERSION=2.4
ARG SUPPA_TAG=v2.4
ARG SUPPA_COMMIT=cda335d4a028c1af3ade440b856df61753f18a99
ARG SUPPA_SOURCE_SHA256=a71b3017dd13ceb4b8b837dfae201eb3bc55fb11dfcb201434f6ff1e4733093c

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl; then \
        break; \
      fi; \
      if [ "${attempt}" = 5 ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    curl --http1.1 -fSL --retry 5 --retry-delay 2 --retry-all-errors \
      "https://codeload.github.com/comprna/SUPPA/tar.gz/refs/tags/${SUPPA_TAG}" \
      -o "/tmp/suppa-${SUPPA_TAG}.tar.gz"; \
    echo "${SUPPA_SOURCE_SHA256}  /tmp/suppa-${SUPPA_TAG}.tar.gz" \
      | sha256sum -c -; \
    mkdir -p \
      /opt/suppa \
      /opt/suppa/share/provenance \
      /opt/suppa/share/source; \
    tar -xzf "/tmp/suppa-${SUPPA_TAG}.tar.gz" \
      -C /opt/suppa --strip-components=1; \
    install -m 0644 "/tmp/suppa-${SUPPA_TAG}.tar.gz" \
      "/opt/suppa/share/source/suppa-${SUPPA_TAG}.tar.gz"; \
    find /opt/suppa -type f \( -name '*.pyc' -o -name '*.pyo' \) -delete; \
    find /opt/suppa -depth -type d -name __pycache__ -exec rm -rf '{}' +; \
    printf '%s\n' \
      "upstream_repo=https://github.com/comprna/SUPPA" \
      "upstream_tag=${SUPPA_TAG}" \
      "upstream_version=${SUPPA_VERSION}" \
      "upstream_commit=${SUPPA_COMMIT}" \
      "source_url=https://codeload.github.com/comprna/SUPPA/tar.gz/refs/tags/${SUPPA_TAG}" \
      "source_sha256=${SUPPA_SOURCE_SHA256}" \
      "runtime_version_banner=SUPPA 2.3" \
      > /opt/suppa/share/provenance/source.txt; \
    grep -Fx 'The MIT License (MIT)' /opt/suppa/LICENSE.txt >/dev/null; \
    grep -F "version='%(prog)s 2.3'" /opt/suppa/suppa.py >/dev/null

FROM ${DEBIAN_IMAGE}

ARG SUPPA_VERSION=2.4
ARG SUPPA_TAG=v2.4
ARG SUPPA_SOURCE_SHA256=a71b3017dd13ceb4b8b837dfae201eb3bc55fb11dfcb201434f6ff1e4733093c

LABEL org.opencontainers.image.title="TAFFISH SUPPA" \
      org.opencontainers.image.description="SUPPA2 alternative-splicing event generation, PSI quantification, differential analysis, clustering, and official helper scripts" \
      org.opencontainers.image.source="https://github.com/taffish/suppa" \
      org.opencontainers.image.version="${SUPPA_VERSION}" \
      org.opencontainers.image.licenses="Apache-2.0"

ENV DEBIAN_FRONTEND=noninteractive \
    MPLBACKEND=Agg \
    MPLCONFIGDIR=/tmp/matplotlib \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONNOUSERSITE=1 \
    TAFFISH_ENV=TAFFISH \
    TAFFISH_NAME=suppa

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            fontconfig \
            fonts-dejavu-core \
            perl \
            python3 \
            python3-matplotlib \
            python3-numpy \
            python3-pandas \
            python3-scipy \
            python3-sklearn \
            python3-statsmodels \
            r-base-core \
            r-cran-ggplot2 \
            r-cran-ggrepel \
            r-cran-scales; then \
        break; \
      fi; \
      if [ "${attempt}" = 5 ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    dpkg-query -W -f='${binary:Package}\t${Version}\n' \
      | sort > /tmp/debian-packages.tsv; \
    rm -rf \
      /usr/include \
      /usr/lib/gcc \
      /usr/lib/python3/dist-packages/beniget* \
      /usr/lib/python3/dist-packages/gast* \
      /usr/lib/python3/dist-packages/pythran* \
      /usr/lib/python3/dist-packages/sympy* \
      /usr/share/R/doc \
      /usr/share/info/* \
      /usr/share/man/* \
      /usr/share/unicode; \
    rm -f \
      /usr/bin/c++ \
      /usr/bin/cpp \
      /usr/bin/cpp-* \
      /usr/bin/g++ \
      /usr/bin/g++-* \
      /usr/bin/gcc \
      /usr/bin/gcc-* \
      /usr/bin/gcov* \
      /usr/bin/*-linux-gnu-c++ \
      /usr/bin/*-linux-gnu-cpp* \
      /usr/bin/*-linux-gnu-g++* \
      /usr/bin/*-linux-gnu-gcc* \
      /usr/bin/*-linux-gnu-gcov* \
      /usr/bin/*-linux-gnu-lto-dump*; \
    find /usr/lib/python3/dist-packages -type d \
      \( -name test -o -name tests \) -prune -exec rm -rf '{}' +; \
    find /usr/share/doc -type f ! -name copyright -delete; \
    find /usr/share/doc -type l -delete; \
    find /usr/share/doc -depth -type d -empty -delete; \
    find /usr -xdev -type f \( -name '*.pyc' -o -name '*.pyo' -o -name '*.a' \) -delete; \
    find /usr -xdev -depth -type d -name __pycache__ -empty -delete; \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*

COPY --from=source /opt/suppa /opt/suppa
COPY docker/suppa-python-launcher /usr/local/libexec/suppa-python-launcher
COPY docker/suppa-r-launcher /usr/local/libexec/suppa-r-launcher
COPY docker/suppa-smoke /usr/local/bin/suppa-smoke

RUN set -eux; \
    install -d /opt/suppa/share/provenance; \
    install -m 0644 /tmp/debian-packages.tsv \
      /opt/suppa/share/provenance/debian-packages.tsv; \
    chmod 0755 \
      /usr/local/libexec/suppa-python-launcher \
      /usr/local/libexec/suppa-r-launcher \
      /usr/local/bin/suppa-smoke \
      /opt/suppa/rmats_to_suppa_ids_A3_events.pl \
      /opt/suppa/rmats_to_suppa_ids_A5_events.pl \
      /opt/suppa/rmats_to_suppa_ids_SE_events.pl; \
    for command in \
      suppa suppa.py multipleFieldSelection.py \
      format_unique_fasta_RefSeq_annotation.py generate_boxplot_event.py; do \
      ln -s /usr/local/libexec/suppa-python-launcher "/usr/local/bin/${command}"; \
    done; \
    for command in Volcano_MA_plot.R format_Ensembl_ids.R split_file.R; do \
      ln -s /usr/local/libexec/suppa-r-launcher "/usr/local/bin/${command}"; \
    done; \
    for command in \
      rmats_to_suppa_ids_A3_events.pl \
      rmats_to_suppa_ids_A5_events.pl \
      rmats_to_suppa_ids_SE_events.pl; do \
      ln -s "/opt/suppa/${command}" "/usr/local/bin/${command}"; \
    done; \
    python3 -c 'import importlib.metadata as md; names = ("numpy", "pandas", "scipy", "scikit-learn", "statsmodels", "matplotlib"); print("\n".join(f"{name}=={md.version(name)}" for name in names))' \
      > /opt/suppa/share/provenance/python-packages.txt; \
    Rscript -e 'pkgs <- c("R", "scales", "ggplot2", "ggrepel"); versions <- c(R.version.string, vapply(pkgs[-1], function(x) as.character(packageVersion(x)), character(1))); write.table(data.frame(package=pkgs, version=versions), "/opt/suppa/share/provenance/r-packages.tsv", sep="\t", quote=FALSE, row.names=FALSE)' ; \
    test "$(suppa.py --version)" = 'SUPPA 2.3'; \
    suppa.py --help 2>&1 | grep -F 'generateEvents' >/dev/null; \
    python3 -c 'import numpy, pandas, scipy, sklearn, statsmodels, matplotlib; import sys; sys.path.insert(0, "/opt/suppa"); import eventGenerator, psiCalculator, psiPerGene, significanceCalculator, eventClusterer, fileMerger' ; \
    Rscript -e 'stopifnot(all(vapply(c("scales","ggplot2","ggrepel"), requireNamespace, logical(1), quietly=TRUE)))'; \
    for script in /opt/suppa/rmats_to_suppa_ids_*.pl; do perl -c "$script"; done; \
    echo "${SUPPA_SOURCE_SHA256}  /opt/suppa/share/source/suppa-${SUPPA_TAG}.tar.gz" \
      | sha256sum -c -; \
    test ! -e /usr/lib/gcc; \
    test ! -e /usr/share/unicode; \
    test -z "$(find /usr/lib/python3/dist-packages -type d \( -name test -o -name tests \) -print -quit)"; \
    sh -n /usr/local/bin/suppa-smoke; \
    suppa-smoke buildtime

WORKDIR /root
