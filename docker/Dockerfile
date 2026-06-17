ARG PGGB_UPSTREAM_RUNTIME=ghcr.io/pangenome/pggb@sha256:08bd929d8b60270719449434308fe78965f4567c45b35ea1a9558f2ee3004cc0
FROM ${PGGB_UPSTREAM_RUNTIME} AS upstream-runtime

FROM upstream-runtime AS slim-rootfs

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN set -eux; \
    install -m 0755 /vcflib/build/libvcflib.so /usr/local/lib/libvcflib.so; \
    ldconfig; \
    rm -rf \
      /root/.cargo/git \
      /root/.cargo/registry \
      /root/.cache \
      /root/.rustup \
      /smoothxg \
      /vcflib \
      /bcftools-1.19 \
      /mummer-4.0.0rc1 \
      /tmp/* \
      /var/tmp/*; \
    find /opt/venv /usr/local -type d -name '__pycache__' -prune -exec rm -rf {} +; \
    find /opt/venv /usr/local -type f -name '*.pyc' -delete

FROM scratch

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG PGGB_UPSTREAM_RUNTIME
ARG PGGB_VERSION=0.7.4
ARG PGGB_TAG=v0.7.4
ARG PGGB_COMMIT=e25486b9b219877eca82631a13953129386c8b09
ARG PGGB_RUNTIME_VERSION=v0.7.4-0-ge25486b

COPY --from=slim-rootfs / /

LABEL org.opencontainers.image.title="pggb" \
      org.opencontainers.image.description="Slim TAFFISH runtime for PGGB 0.7.4" \
      org.opencontainers.image.source="https://github.com/pangenome/pggb" \
      org.opencontainers.image.licenses="Apache-2.0 AND MIT"

ENV PATH=/opt/venv/bin:/root/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

WORKDIR /tmp/build

RUN set -eux; \
    git clone --depth 1 --branch "${PGGB_TAG}" https://github.com/pangenome/pggb.git pggb-src; \
    test "$(git -C pggb-src rev-parse HEAD)" = "${PGGB_COMMIT}"; \
    rm -rf /usr/local/bin/scripts /usr/local/bin/.git; \
    install -m 0755 pggb-src/pggb /usr/local/bin/pggb; \
    install -m 0755 pggb-src/partition-before-pggb /usr/local/bin/partition-before-pggb; \
    mkdir -p /usr/local/bin/scripts /usr/local/share/doc/pggb /usr/local/share/licenses/pggb /usr/local/share/pggb/testdata; \
    cp -a pggb-src/scripts/. /usr/local/bin/scripts/; \
    find /usr/local/bin/scripts -maxdepth 1 -type f -exec install -m 0755 {} /usr/local/bin/ \;; \
    cp -a pggb-src/.git /usr/local/bin/.git; \
    cp -a pggb-src/README.md pggb-src/Dockerfile /usr/local/share/doc/pggb/; \
    cp -a pggb-src/LICENSE /usr/local/share/licenses/pggb/LICENSE; \
    cp -a pggb-src/data/HLA/DRB1-3123.fa.gz /usr/local/share/pggb/testdata/DRB1-3123.fa.gz; \
    cp -a pggb-src/data/HLA/DRB1-3123.fa.gz.fai /usr/local/share/pggb/testdata/DRB1-3123.fa.gz.fai; \
    ln -sf /opt/venv/bin/multiqc /usr/local/bin/multiqc; \
    py_site="$(python3 -c 'import site; print(site.getsitepackages()[0])')"; \
    mkdir -p /etc/ld.so.conf.d; \
    { \
      for wheel_lib in igraph.libs pillow.libs kaleido/executable/lib; do \
        if [ -d "${py_site}/${wheel_lib}" ]; then \
          printf "%s/%s\n" "${py_site}" "${wheel_lib}"; \
        fi; \
      done; \
    } > /etc/ld.so.conf.d/pggb-python-wheel-libs.conf; \
    ldconfig; \
    sed -i 's/cd - &> \/dev\/null$/cd - \\&> \/dev\/null || true/' /usr/local/bin/pggb /usr/local/bin/partition-before-pggb; \
    { \
      printf "upstream_repo=https://github.com/pangenome/pggb\n"; \
      printf "upstream_tag=%s\n" "${PGGB_TAG}"; \
      printf "upstream_commit=%s\n" "${PGGB_COMMIT}"; \
      printf "runtime_version=pggb %s\n" "${PGGB_RUNTIME_VERSION}"; \
      printf "upstream_runtime_source=%s\n" "${PGGB_UPSTREAM_RUNTIME}"; \
      printf "note=The upstream official runtime image is used as an intermediate source; build/source caches are removed and the cleaned root filesystem is copied into the final image.\n"; \
      printf "note=The pggb scripts and helper scripts are replaced from the %s release tag.\n" "${PGGB_TAG}"; \
      printf "patch=The version-only cd-back command is made non-fatal so pggb --version exits successfully in non-interactive containers.\n"; \
    } > /usr/local/share/doc/pggb/source.txt; \
    rm -rf /tmp/build

RUN set -eux; \
    { pggb --version 2>&1 || true; } | grep -Fx "pggb ${PGGB_RUNTIME_VERSION}" >/dev/null; \
    { partition-before-pggb --version 2>&1 || true; } | grep -F "${PGGB_RUNTIME_VERSION}" >/dev/null; \
    pggb --help 2>&1 | grep -F "usage:" >/dev/null; \
    pggb --help 2>&1 | grep -F "Use wfmash, seqwish, smoothxg, odgi, gfaffix, and vg" >/dev/null; \
    partition-before-pggb --help 2>&1 | grep -F "usage:" >/dev/null; \
    for cmd in pggb partition-before-pggb wfmash seqwish smoothxg odgi gfaffix vg vcfbub vcfwave vcfuniq bcftools samtools bgzip tabix bedtools rtg nucmer mummer fastix pafplot multiqc Rscript python3 parallel pigz time bc; do \
      command -v "$cmd" >/dev/null; \
    done; \
    wfmash --version 2>&1 | grep -E '^[0-9a-f]{7,}$' >/dev/null; \
    seqwish --version 2>&1 | grep -E '^v[0-9]' >/dev/null; \
    smoothxg --version 2>&1 | grep -E '^v[0-9]' >/dev/null; \
    odgi version -v 2>&1 | grep -E '^v[0-9]' >/dev/null; \
    gfaffix --version 2>&1 | grep -F "impg 0.4.1" >/dev/null; \
    vg version 2>&1 | grep -F "vg version" >/dev/null; \
    bcftools --version 2>&1 | grep -F "bcftools 1.19" >/dev/null; \
    samtools --version 2>&1 | grep -F "samtools 1.16" >/dev/null; \
    multiqc --version 2>&1 | grep -F "multiqc, version" >/dev/null; \
    find /opt/venv /usr/local /root/.cargo/bin -type f \( -perm -111 -o -name '*.so' \) -print0 \
      | while IFS= read -r -d '' f; do ldd "$f" >> /tmp/pggb-ldd.txt 2>&1 || true; done; \
    if grep -F "not found" /tmp/pggb-ldd.txt; then exit 1; fi; \
    rm -f /tmp/pggb-ldd.txt

RUN set -eux; \
    tmp=/tmp/taf-pggb-build-check; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}"; \
    cd "${tmp}"; \
    { \
      printf ">sampleA#1#ctg1\n"; \
      i=0; while [ "$i" -lt 80 ]; do printf ACGT; i=$((i + 1)); done; printf "\n"; \
      printf ">sampleB#1#ctg1\n"; \
      i=0; while [ "$i" -lt 40 ]; do printf ACGT; i=$((i + 1)); done; \
      printf TTGT; \
      i=0; while [ "$i" -lt 39 ]; do printf ACGT; i=$((i + 1)); done; printf "\n"; \
    } > tiny.fa; \
    samtools faidx tiny.fa; \
    pggb -i tiny.fa -o out -n 2 -t 1 -T 1 -s 100 -l 100 -p 70 -k 5 -G 100 -X -v 2> run.stderr; \
    find out -type f -name '*.final.gfa' -print -quit | grep -F ".final.gfa" >/dev/null; \
    find out -type f -name '*.final.og' -print -quit | grep -F ".final.og" >/dev/null; \
    find out -type f -name '*.params.yml' -print -quit | grep -F ".params.yml" >/dev/null; \
    grep -R "version:            ${PGGB_RUNTIME_VERSION}" out >/dev/null; \
    rm -rf "${tmp}"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=pggb
