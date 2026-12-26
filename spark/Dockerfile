# syntax=docker/dockerfile:1

FROM --platform=$BUILDPLATFORM maven:3.9.16-eclipse-temurin-21@sha256:99e61abcff91a9b1333463bd8451fb18495d6eba9250ac66a338b518f8278320 AS jars
WORKDIR /build
# -C: fail if a download does not match the repository checksum
RUN --mount=type=bind,source=pom.xml,target=pom.xml \
    --mount=type=cache,target=/root/.m2 \
    mvn -B -q -C org.apache.maven.plugins:maven-dependency-plugin:3.11.0:copy-dependencies \
      -DincludeScope=runtime \
      -DoutputDirectory=/jars

FROM apache/spark:4.1.4-scala2.13-java21-python3-ubuntu@sha256:847f91f8bb2f28d632064dfe632d423020f8fd60b27c7704c0e5bf5b0c6432c7
LABEL org.opencontainers.image.title="spark" \
      org.opencontainers.image.description="Apache Spark with Iceberg, S3A, MariaDB and PostgreSQL JDBC jars" \
      org.opencontainers.image.source="https://github.com/tp-open/tp-dockers"
# Root-owned and read-only for the base image's non-root user (spark)
COPY --from=jars --chmod=644 /jars/ /opt/spark/jars/
