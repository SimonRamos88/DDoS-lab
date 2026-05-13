FROM ubuntu:20.04
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y apache2

RUN echo '<IfModule mpm_prefork_module>\n\
    StartServers 2\n\
    MinSpareServers 2\n\
    MaxSpareServers 2\n\
    MaxRequestWorkers 10\n\
    MaxConnectionsPerChild 0\n\
</IfModule>' > /etc/apache2/mods-available/mpm_prefork.conf

RUN echo "<h1>Servidor Victima - Online</h1>" > /var/www/html/index.html

EXPOSE 80
CMD ["apachectl", "-D", "FOREGROUND"]