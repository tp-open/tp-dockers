FROM --platform=$BUILDPLATFORM alpine:3.23 AS download

ARG TARGETARCH
ARG UDF_VERSION=0.0.1
ARG SHA256_AMD64=33997073eb6d82b7be4f27f9fc8ec9e28a395e0f20674d5d54bb2fa28a75488d
ARG SHA256_ARM64=e5605ebffa82a450ebbcdf6cf19dad546e1e40d52dbf3e03cfd2d2d5b7394211

WORKDIR /download
RUN set -e; \
  case "$TARGETARCH" in \
    amd64) sha256="$SHA256_AMD64" ;; \
    arm64) sha256="$SHA256_ARM64" ;; \
    *) echo "unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
  esac; \
  wget -O udf.tar.gz "https://github.com/SigNoz/signoz/releases/download/histogram-quantile%2Fv${UDF_VERSION}/histogram-quantile_linux_${TARGETARCH}.tar.gz"; \
  echo "${sha256}  udf.tar.gz" | sha256sum -c -; \
  tar -xzf udf.tar.gz

FROM alpine:3.23
COPY --from=download --chmod=755 /download/histogram-quantile /udf/histogramQuantile
COPY --from=download --chmod=644 /download/LICENSE /udf/LICENSE

# Same UID/GID as ClickHouse
USER 101:101
CMD ["cp", "/udf/histogramQuantile", "/var/lib/clickhouse/user_scripts/histogramQuantile"]
