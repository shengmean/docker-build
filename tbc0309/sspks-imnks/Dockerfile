FROM serversideup/php:8.4-fpm-nginx-alpine

USER root
RUN install-php-extensions sodium pdo_sqlite

WORKDIR /var/www/html
COPY --chown=www-data:www-data src/ /var/www/html/

# 修改点：放入 server-opts.d/ 目录，会自动嵌入默认 server 块中
COPY nginx.conf /etc/nginx/server-opts.d/sspks.conf

RUN echo "memory_limit = 1024M" > /usr/local/etc/php/conf.d/sspks.ini \
    && echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/sspks.ini \
    && echo "upload_max_filesize = 2048M" >> /usr/local/etc/php/conf.d/sspks.ini \
    && echo "post_max_size = 2048M" >> /usr/local/etc/php/conf.d/sspks.ini

USER www-data
