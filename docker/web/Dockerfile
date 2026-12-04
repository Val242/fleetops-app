FROM nginx
LABEL "Project"="FleetOps"
LABEL "Author"="Ebong Valentine"

RUN rm -rf /etc/nginx/conf.d/default.conf
COPY fleetops-nginx.conf /etc/nginx/conf.d/fleetops.conf