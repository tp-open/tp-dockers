# syntax=docker/dockerfile:1

FROM quay.io/strimzi/kafka:1.3.1-kafka-4.3.2@sha256:bc23e15a057a5e26e19b10eaa5be4d727b2483a1fe63f9645dcbeca4116d1013
LABEL org.opencontainers.image.title="kafka-connect" \
      org.opencontainers.image.description="Strimzi Kafka Connect with the Debezium MariaDB source and Aiven S3 sink connectors" \
      org.opencontainers.image.source="https://github.com/tp-open/tp-dockers"
# Root-owned and read-only for the base image's non-root user (kafka). Each plugin is an official
# release archive with all its dependencies, in its own directory so Connect isolates its classes.
ADD --unpack=true --checksum=sha256:db49140030f4b0e3b01c94ecb51ed549e184ad0d2d3720ab95cc8cf9c1f562ed \
  https://repo1.maven.org/maven2/io/debezium/debezium-connector-mariadb/3.8.0.Final/debezium-connector-mariadb-3.8.0.Final-plugin.tar.gz \
  /opt/kafka/plugins/
ADD --unpack=true --checksum=sha256:8264faba52cbac9f7703112448daf705cf8217ebc5b5a1d1a5d0603de129f828 \
  https://github.com/Aiven-Open/cloud-storage-connectors-for-apache-kafka/releases/download/v3.4.6/s3-sink-connector-for-apache-kafka-3.4.6.tar \
  /opt/kafka/plugins/aiven-s3-sink/
