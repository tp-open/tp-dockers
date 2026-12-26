# syntax=docker/dockerfile:1

FROM apache/airflow:slim-3.4.1-python3.14@sha256:bdc8874486b6ebae6c94880511050f095101c0bc9d726796d2b1bd43666b48a0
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
