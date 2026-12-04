FROM postgres:16-alpine

LABEL "Project"="FleetOps"
LABEL "Author"="Ebong Valentine"

ENV POSTGRES_DB=fleetops
ENV POSTGRES_USER=postgres

ADD fleetops-data.sql /docker-entrypoint-initdb.d/fleetops-data.sql

VOLUME ["/var/lib/postgresql/data"]

EXPOSE 5432