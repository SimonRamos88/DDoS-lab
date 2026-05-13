FROM ubuntu:20.04
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y apache2 && \
    echo "<h1>Servidor Victima - Online</h1>" > /var/www/html/index.html

EXPOSE 80
CMD ["apachectl", "-D", "FOREGROUND"]