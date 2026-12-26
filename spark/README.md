# Spark

[Apache Spark](https://spark.apache.org/) image with the jars needed to read MariaDB and to read and write [Apache Iceberg](https://iceberg.apache.org/) tables on S3-compatible storage.

📦 **Dockerfile** available at: [github.com/tp-open/tp-dockers/spark](https://github.com/tp-open/tp-dockers/tree/master/spark)

## Overview

The jars are in `/opt/spark/jars`, so jobs start without downloading packages. Maven resolves them, with their dependencies, from `pom.xml` at build time.

| Component | Version |
|-----------|---------|
| Spark (Scala 2.13, Java 21, Python 3) | 4.1.4 |
| `iceberg-spark-runtime-4.1_2.13` | 1.12.0 |
| `hadoop-aws` (brings AWS SDK 2.29.52) | 3.4.2 |
| `mariadb-java-client` | 3.5.11 |
| `postgresql` (Iceberg JDBC catalog) | 42.7.15 |

Supported platforms: `linux/amd64`, `linux/arm64`.

## Usage

### Iceberg on S3-compatible storage

The catalog is in PostgreSQL. S3 credentials come from `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`:

```properties
spark.sql.extensions                         org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions
spark.sql.catalog.lake                       org.apache.iceberg.spark.SparkCatalog
spark.sql.catalog.lake.type                  jdbc
spark.sql.catalog.lake.uri                   jdbc:postgresql://<host>:5432/<database>
spark.sql.catalog.lake.jdbc.user             <user>
spark.sql.catalog.lake.jdbc.password         <password>
spark.sql.catalog.lake.jdbc.schema-version   V1
spark.sql.catalog.lake.warehouse             s3a://<bucket>/
spark.hadoop.fs.s3a.endpoint                 http://<s3-host>:<port>
spark.hadoop.fs.s3a.endpoint.region          us-east-1
spark.hadoop.fs.s3a.path.style.access        true
```

### MariaDB

Use a `jdbc:mysql:` URL with `permitMysqlScheme=true`. **Do not use `jdbc:mariadb:`**: Spark then quotes column names as string literals, so filters can silently return no rows.

```python
df = (
    spark.read.format("jdbc")
    .option("url", "jdbc:mysql://<host>:3306/<database>?permitMysqlScheme=true")
    .option("driver", "org.mariadb.jdbc.Driver")
    .option("dbtable", "<table>")
    .option("user", user)
    .option("password", password)
    .load()
)
```

## Upgrading

- Change versions in `pom.xml`, the base image in the `Dockerfile`, the table above and the image tag in `.github/workflows/build-spark.yml`.
- The base images are pinned by digest. Dependabot opens pull requests when they change.
- `hadoop-aws` must match the `hadoop-client-*` jars in the Spark base image.
- The Iceberg runtime must match Spark's minor version and Scala version. Check [Iceberg's supported Spark versions](https://iceberg.apache.org/multi-engine-support/) first.

## License
[MIT License](https://github.com/tp-open/tp-dockers/blob/master/LICENSE). Spark and the bundled jars keep their own licenses.
