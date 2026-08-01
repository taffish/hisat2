FROM debian:12-slim AS builder

ARG HISAT2_VERSION=2.2.3
ARG HISAT2_COMMIT=0d244324f98de541bce04d45c75e83bc3522f7f4
ARG HISAT2_SOURCE_SHA256=b53107422e5b44ebea4b20b1a77bb9e240d6b92d654fcd7e6a6ab5d1aae86c45
ARG HISAT2_PORTABILITY_PATCH_SHA256=934f593c062ccf85371f8849561cb33466f954cb50ef75eca6a0d7d4443667ab
ARG HISAT2_VCF_PATCH_SHA256=31b7f50abef7e2822c8b10c920bb951a0f3a2a54db342c278384439f2f681f64

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl \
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

COPY docker/patches/0001-mask2iupac-int.patch /tmp/build/0001-mask2iupac-int.patch
COPY docker/patches/0002-vcf-genotype-python3-sort.patch /tmp/build/0002-vcf-genotype-python3-sort.patch

RUN set -eux; \
    echo "${HISAT2_PORTABILITY_PATCH_SHA256}  /tmp/build/0001-mask2iupac-int.patch" | sha256sum -c -; \
    echo "${HISAT2_VCF_PATCH_SHA256}  /tmp/build/0002-vcf-genotype-python3-sort.patch" | sha256sum -c -; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/DaehwanKimLab/hisat2/archive/refs/tags/v${HISAT2_VERSION}.tar.gz" \
      -o hisat2.tar.gz; \
    echo "${HISAT2_SOURCE_SHA256}  hisat2.tar.gz" | sha256sum -c -; \
    tar -xzf hisat2.tar.gz --strip-components=1; \
    patch -p1 < /tmp/build/0001-mask2iupac-int.patch; \
    patch -p1 < /tmp/build/0002-vcf-genotype-python3-sort.patch; \
    make -j"$(nproc)"; \
    strip --strip-unneeded \
      hisat2-align-s hisat2-align-l \
      hisat2-build-s hisat2-build-l \
      hisat2-inspect-s hisat2-inspect-l \
      hisat2-repeat; \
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
    install -m 0644 third_party/README.md /opt/hisat2/doc/THIRD_PARTY.md; \
    sed -n '4,26p' third_party/sse2neon.h > /opt/hisat2/doc/SSE2NEON-LICENSE.txt; \
    printf '%s\n' \
      'upstream_name=HISAT2' \
      'upstream_repo=https://github.com/DaehwanKimLab/hisat2' \
      "upstream_version=${HISAT2_VERSION}" \
      "upstream_tag=v${HISAT2_VERSION}" \
      "upstream_commit=${HISAT2_COMMIT}" \
      "source_url=https://github.com/DaehwanKimLab/hisat2/archive/refs/tags/v${HISAT2_VERSION}.tar.gz" \
      "source_sha256=${HISAT2_SOURCE_SHA256}" \
      'arm_simd=sse2neon v1.9.1 (vendored upstream)' \
      'portability_patch=0001-mask2iupac-int.patch' \
      "portability_patch_sha256=${HISAT2_PORTABILITY_PATCH_SHA256}" \
      'portability_patch_origin=https://github.com/bioconda/bioconda-recipes/blob/7231b605452eb5c582f779e9f935e93f810c6740/recipes/hisat2/simde-mr-c.patch' \
      'vcf_python3_patch=0002-vcf-genotype-python3-sort.patch' \
      "vcf_python3_patch_sha256=${HISAT2_VCF_PATCH_SHA256}" \
      'vcf_python3_patch_basis=https://github.com/DaehwanKimLab/hisat2/commit/640d0804cde16be94e4b0ba0c70c77100ff77cc6' \
      > /opt/hisat2/doc/TAFFISH-SOURCE.txt; \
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
            ca-certificates \
            curl \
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
    hisat2 --version 2>&1 | grep -F "version 2.2.3" >/dev/null; \
    hisat2-build --version 2>&1 | grep -F "version 2.2.3" >/dev/null; \
    hisat2-inspect --version 2>&1 | grep -F "version 2.2.3" >/dev/null; \
    grep -Fx 'upstream_commit=0d244324f98de541bce04d45c75e83bc3522f7f4' /opt/hisat2/doc/TAFFISH-SOURCE.txt >/dev/null; \
    grep -Fx 'portability_patch_sha256=934f593c062ccf85371f8849561cb33466f954cb50ef75eca6a0d7d4443667ab' /opt/hisat2/doc/TAFFISH-SOURCE.txt >/dev/null; \
    grep -Fx 'vcf_python3_patch_sha256=31b7f50abef7e2822c8b10c920bb951a0f3a2a54db342c278384439f2f681f64' /opt/hisat2/doc/TAFFISH-SOURCE.txt >/dev/null; \
    grep -F 'key=cmp_to_key(compare_vars)' /opt/hisat2/hisat2_extract_snps_haplotypes_VCF.py >/dev/null; \
    grep -F 'sse2neon.h' /opt/hisat2/doc/THIRD_PARTY.md >/dev/null; \
    grep -F 'MIT License' /opt/hisat2/doc/SSE2NEON-LICENSE.txt >/dev/null; \
    ldd /opt/hisat2/hisat2-align-s >/dev/null; \
    python --version >/dev/null; \
    python3 --version >/dev/null; \
    perl -v >/dev/null; \
    gzip --version >/dev/null; \
    bzip2 --help >/dev/null 2>&1; \
    curl --version >/dev/null; \
    test -s /etc/ssl/certs/ca-certificates.crt; \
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
