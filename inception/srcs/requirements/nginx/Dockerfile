FROM debian:bookworm

RUN apt-get update && apt-get install nginx openssl -y

COPY conf/nginx.conf /etc/nginx/conf.d/default.conf

COPY tools/nginx.sh /nginx.sh
RUN chmod +x /nginx.sh

ENTRYPOINT ["/nginx.sh"]