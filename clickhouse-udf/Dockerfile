# syntax=docker/dockerfile:1

ARG UDF_VERSION=0.0.1

FROM scratch AS udf-amd64
ARG UDF_VERSION
ADD --unpack=true --checksum=sha256:33997073eb6d82b7be4f27f9fc8ec9e28a395e0f20674d5d54bb2fa28a75488d \
  https://github.com/SigNoz/signoz/releases/download/histogram-quantile%2Fv${UDF_VERSION}/histogram-quantile_linux_amd64.tar.gz /

FROM scratch AS udf-arm64
ARG UDF_VERSION
ADD --unpack=true --checksum=sha256:e5605ebffa82a450ebbcdf6cf19dad546e1e40d52dbf3e03cfd2d2d5b7394211 \
  https://github.com/SigNoz/signoz/releases/download/histogram-quantile%2Fv${UDF_VERSION}/histogram-quantile_linux_arm64.tar.gz /

# Selects the stage for the target platform; the other one is not built
FROM udf-${TARGETARCH} AS udf

FROM alpine:3.23@sha256:469c9ea410b9215eaee7976ba6c0639039b444be8e5d638f7abbada189971eb2
LABEL org.opencontainers.image.title="clickhouse-udf" \
      org.opencontainers.image.description="Init container image that installs the SigNoz histogramQuantile UDF into ClickHouse" \
      org.opencontainers.image.source="https://github.com/tp-open/tp-dockers"
COPY --from=udf --chmod=755 /histogram-quantile /udf/histogramQuantile
COPY --from=udf --chmod=644 /LICENSE /udf/LICENSE

# Same UID/GID as ClickHouse
USER 101:101
CMD ["cp", "/udf/histogramQuantile", "/var/lib/clickhouse/user_scripts/histogramQuantile"]
