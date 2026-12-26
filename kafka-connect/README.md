# Kafka Connect

[Strimzi](https://strimzi.io/) Kafka Connect image with connectors to capture MariaDB changes and write Kafka topics to S3-compatible storage.

📦 **Dockerfile** available at: [github.com/tp-open/tp-dockers/kafka-connect](https://github.com/tp-open/tp-dockers/tree/master/kafka-connect)

## Overview

Each connector is an official release archive, checked against its published SHA-256 at build time.

| Component | Version |
|-----------|---------|
| Strimzi Kafka base image | 1.3.1 (Kafka 4.3.2) |
| [Debezium MariaDB source](https://debezium.io/documentation/reference/3.8/connectors/mariadb.html) | 3.8.0.Final |
| [Aiven S3 sink](https://github.com/Aiven-Open/cloud-storage-connectors-for-apache-kafka/tree/v3.4.6/s3-sink-connector) | 3.4.6 |

Supported platforms: `linux/amd64`, `linux/arm64`.

## Usage

Set the image in a Strimzi `KafkaConnect` resource:

```yaml
spec:
  version: 4.3.2
  image: tpopen/kafka-connect:4.3.2-debezium3.8.0
```

Connector classes:

- `io.debezium.connector.mariadb.MariaDbConnector`
- `io.aiven.kafka.connect.s3.AivenKafkaConnectS3SinkConnector`

MariaDB must run with `log_bin` enabled, `binlog_format=ROW` and `binlog_row_image=FULL`.

The S3 sink writes one file per partition at each `offset.flush.interval.ms` (60 seconds by default). To write gzipped JSON lines to S3-compatible storage:

```properties
aws.s3.endpoint=http://<s3-host>:<port>
aws.s3.region=us-east-1
aws.s3.bucket.name=<bucket>
file.name.template={{topic}}/{{partition}}-{{start_offset:padding=true}}.jsonl.gz
file.compression.type=gzip
format.output.type=jsonl
format.output.fields=value,offset,timestamp
format.output.fields.value.encoding=none
```

## Upgrading

- The base image tag must match the Strimzi operator version and the Kafka version in use. It is pinned by digest, and Dependabot opens pull requests when it changes.
- For a new connector version, change the URL and checksum in the `Dockerfile`, the table above and the image tag in `.github/workflows/build-kafka-connect.yml`.

## License
[MIT License](https://github.com/tp-open/tp-dockers/blob/master/LICENSE). Kafka, Strimzi and the connectors keep their own licenses.
