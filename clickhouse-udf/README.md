# ClickHouse UDF

Init container image that installs the SigNoz `histogramQuantile` [user-defined function](https://github.com/SigNoz/signoz/releases/tag/histogram-quantile%2Fv0.0.1) into ClickHouse.

📦 **Dockerfile** available at: [github.com/tp-open/tp-dockers/clickhouse-udf](https://github.com/tp-open/tp-dockers/tree/master/clickhouse-udf)

## Overview

By default, the SigNoz Helm chart downloads this binary from GitHub every time the ClickHouse pod is created. This image already contains it, so the pod needs no internet access. The download is checked against a pinned SHA-256 at build time.

Supported platforms: `linux/amd64`, `linux/arm64`.

## Usage

SigNoz Helm chart values:

```yaml
clickhouse:
  initContainers:
    udf:
      image:
        registry: docker.io
        repository: tpopen/clickhouse-udf
        tag: 0.0.1
      command:
        - cp
        - /udf/histogramQuantile
        - /var/lib/clickhouse/user_scripts/histogramQuantile
```

`command` must be set, because the chart's default command downloads the binary.

## Upgrading

Update `UDF_VERSION` and both checksums in the `Dockerfile` (from the release's `checksums.txt`), and the image tag in `.github/workflows/build-clickhouse-udf.yml`.

## License
[MIT License](https://github.com/tp-open/tp-dockers/blob/master/LICENSE). The bundled binary keeps its own license, included at `/udf/LICENSE`.
