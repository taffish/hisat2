FROM debian:12-slim AS builder

ARG HISAT2_VERSION=2.2.2
ARG HISAT2_SOURCE_SHA256=d3996d7bee30e38e51beb69c44b10461a4692e686487c465f9a20e3f54b6e815
ARG BIOCONDA_RECIPES_COMMIT=7231b605452eb5c582f779e9f935e93f810c6740
ARG HISAT2_SIMDE_PATCH_SHA256=4bc001f7c16d50748f23dbf5e9c73ee8a160f77c737a501d29f266e82f671881

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl \
            libsimde-dev \
            patch \
            python-is-python3; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/hisat2

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/DaehwanKimLab/hisat2/archive/refs/tags/v${HISAT2_VERSION}.tar.gz" \
      -o hisat2.tar.gz; \
    echo "${HISAT2_SOURCE_SHA256}  hisat2.tar.gz" | sha256sum -c -; \
    tar -xzf hisat2.tar.gz --strip-components=1; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://raw.githubusercontent.com/bioconda/bioconda-recipes/${BIOCONDA_RECIPES_COMMIT}/recipes/hisat2/simde-mr-c.patch" \
      -o simde-mr-c.patch; \
    echo "${HISAT2_SIMDE_PATCH_SHA256}  simde-mr-c.patch" | sha256sum -c -; \
    patch -p1 < simde-mr-c.patch; \
    make -j"$(nproc)"; \
    mkdir -p /opt/hisat2 /opt/hisat2/doc; \
    install -m 0755 \
      hisat2 \
      hisat2-build \
      hisat2-inspect \
      hisat2-align-s \
      hisat2-align-l \
      hisat2-build-s \
      hisat2-build-l \
      hisat2-inspect-s \
      hisat2-inspect-l \
      hisat2-repeat \
      hisat2_extract_splice_sites.py \
      hisat2_extract_exons.py \
      hisat2_extract_snps_haplotypes_UCSC.py \
      hisat2_extract_snps_haplotypes_VCF.py \
      hisat2_simulate_reads.py \
      hisat2_read_statistics.py \
      /opt/hisat2/; \
    ln -sf hisat2_extract_splice_sites.py /opt/hisat2/extract_splice_sites.py; \
    ln -sf hisat2_extract_exons.py /opt/hisat2/extract_exons.py; \
    cp -a scripts example /opt/hisat2/; \
    install -m 0644 AUTHORS LICENSE MANUAL MANUAL.markdown NEWS README.md TUTORIAL VERSION /opt/hisat2/doc/; \
    /opt/hisat2/hisat2 --version 2>&1 | grep -F "version ${HISAT2_VERSION}" >/dev/null; \
    /opt/hisat2/hisat2-build --version 2>&1 | grep -F "version ${HISAT2_VERSION}" >/dev/null; \
    /opt/hisat2/hisat2-inspect --version 2>&1 | grep -F "version ${HISAT2_VERSION}" >/dev/null

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bzip2 \
            gzip \
            libgcc-s1 \
            libstdc++6 \
            perl \
            python3 \
            python-is-python3 \
            samtools; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/hisat2 /opt/hisat2

RUN set -eux; \
    for exe in \
      hisat2 \
      hisat2-build \
      hisat2-inspect \
      hisat2-align-s \
      hisat2-align-l \
      hisat2-build-s \
      hisat2-build-l \
      hisat2-inspect-s \
      hisat2-inspect-l \
      hisat2-repeat \
      hisat2_extract_splice_sites.py \
      hisat2_extract_exons.py \
      hisat2_extract_snps_haplotypes_UCSC.py \
      hisat2_extract_snps_haplotypes_VCF.py \
      hisat2_simulate_reads.py \
      hisat2_read_statistics.py \
      extract_splice_sites.py \
      extract_exons.py; do \
        ln -sf "/opt/hisat2/${exe}" "/usr/local/bin/${exe}"; \
    done; \
    hisat2 --version 2>&1 | grep -F "version 2.2.2" >/dev/null; \
    hisat2-build --version 2>&1 | grep -F "version 2.2.2" >/dev/null; \
    hisat2-inspect --version 2>&1 | grep -F "version 2.2.2" >/dev/null; \
    ldd /opt/hisat2/hisat2-align-s >/dev/null; \
    python --version >/dev/null; \
    python3 --version >/dev/null; \
    perl -v >/dev/null; \
    gzip --version >/dev/null; \
    bzip2 --help >/dev/null; \
    samtools --version >/dev/null

RUN set -eux; \
    mkdir -p /tmp/hisat2-check; \
    cd /tmp/hisat2-check; \
    printf '>ref\nACGTACGTTGCAAGTCGATCGTACGATCGTTAACCGGTTAACCGGTT\n' > ref.fa; \
    hisat2-build ref.fa ref >/dev/null; \
    printf '@r1\nTGCAAGTCGATCGTACGATCGTTAACCGGTTA\n+\nIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII\n' > reads.fq; \
    gzip -c reads.fq > reads.fq.gz; \
    bzip2 -c reads.fq > reads.fq.bz2; \
    hisat2 -x ref -U reads.fq.gz -S gz.sam --quiet --no-spliced-alignment; \
    grep -v '^@' gz.sam | cut -f3 | grep -Fx ref >/dev/null; \
    hisat2 -x ref -U reads.fq.bz2 -S bz2.sam --quiet --no-spliced-alignment; \
    grep -v '^@' bz2.sam | cut -f3 | grep -Fx ref >/dev/null; \
    hisat2-inspect -n ref | grep -Fx ref >/dev/null; \
    cd /; \
    rm -rf /tmp/hisat2-check

ENV PATH=/opt/hisat2:${PATH}
ENV HISAT2_HOME=/opt/hisat2

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=hisat2
