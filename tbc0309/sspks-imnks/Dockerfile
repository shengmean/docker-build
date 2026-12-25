FROM serversideup/php:8.4-fpm-nginx-alpine

ENV NGINX_WEBROOT=/var/www/html

USER root
RUN install-php-extensions sodium pdo_sqlite

# 彻底将镜像内置 Nginx 模板的默认根目录从 /public 改为 /var/www/html
RUN sed -i 's|/var/www/html/public|/var/www/html|g' /etc/nginx/site-opts.d/*.template /etc/nginx/sites-available/* 2>/dev/null || true

WORKDIR /var/www/html
COPY --chown=www-data:www-data src/ /var/www/html/
COPY nginx.conf /etc/nginx/server-opts.d/sspks.conf

RUN mkdir -p /var/www/html/runtime/cache \
             /var/www/html/cache \
             /var/www/html/packages \
    && chown -R www-data:www-data /var/www/html \
    && chmod -R 777 /var/www/html/runtime /var/www/html/cache /var/www/html/packages

RUN echo "memory_limit = 1024M" > /usr/local/etc/php/conf.d/sspks.ini \
    && echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/sspks.ini \
    && echo "upload_max_filesize = 2048M" >> /usr/local/etc/php/conf.d/sspks.ini \
    && echo "post_max_size = 2048M" >> /usr/local/etc/php/conf.d/sspks.ini

USER www-data
