# syntax=docker/dockerfile:1

# postgis/postgis publishes amd64-only images. Build the same PGDG packages on the
# official multi-architecture PostgreSQL base so OCI Ampere A1 runs PostGIS natively.
FROM postgres:16.16-bookworm@sha256:ce3efec6bc404f6b15ebf5d9bed6b45a9d4655aea238d7dacc3467ccb05a1175

LABEL org.opencontainers.image.source="https://github.com/ghdtjdwn/geuneul" \
      org.opencontainers.image.description="PostgreSQL 16 with PostGIS for Geuneul on OCI ARM64"

ARG POSTGIS_VERSION=3.6.4+dfsg-2.pgdg12+1

# PGDG drops superseded versions from the main repository; its signed archive keeps the pinned one.
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends ca-certificates; \
    . /etc/os-release; \
    echo "deb [signed-by=/usr/local/share/keyrings/postgres.gpg.asc] https://apt-archive.postgresql.org/pub/repos/apt ${VERSION_CODENAME}-pgdg-archive main" \
      > /etc/apt/sources.list.d/pgdg-archive.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      "postgresql-${PG_MAJOR}-postgis-3=${POSTGIS_VERSION}" \
      "postgresql-${PG_MAJOR}-postgis-3-scripts=${POSTGIS_VERSION}"; \
    rm -rf /var/lib/apt/lists/*

COPY --chmod=0755 init-app-database.sh /docker-entrypoint-initdb.d/10-geuneul-app-role.sh

