FROM debian:bookworm

RUN apt-get update && apt-get install -y --no-install-recommends nginx \
    && rm -rf /var/lib/apt/lists/* \
    && rm -f /etc/nginx/sites-enabled/default

COPY conf/site.conf /etc/nginx/conf.d/site.conf
COPY www/ /var/www/static-site/

EXPOSE 8081
ENTRYPOINT ["nginx", "-g", "daemon off;"]