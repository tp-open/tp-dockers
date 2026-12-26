# syntax=docker/dockerfile:1

FROM apache/airflow:slim-3.3.2-python3.14@sha256:35528ff18927be9840aff403a1ec445a742ec3fbd9bca04b7a77379d2c782491
LABEL org.opencontainers.image.title="airflow" \
      org.opencontainers.image.description="Apache Airflow with extra providers and Telegram alerts" \
      org.opencontainers.image.source="https://github.com/tp-open/tp-dockers"

USER root
RUN apt-get update \
  && apt-get install -y --no-install-recommends \
         telnet \
  && apt-get autoremove -yqq --purge \
  && apt-get clean \
  && rm -rf /var/lib/apt/lists/*

USER airflow
# Install additional packages
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install --no-cache-dir -r /tmp/requirements.txt
COPY alerts /opt/airflow/alerts
ENV PYTHONPATH=/opt/airflow
