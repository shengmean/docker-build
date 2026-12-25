FROM serversideup/php:8.4-fpm-nginx-alpine

USER root
RUN install-php-extensions sodium pdo_sqlite

WORKDIR /var/www/html
# 从构建上下文中的 src/ 复制上游源码
COPY --chown=www-data:www-data src/ /var/www/html/
COPY nginx.conf /etc/nginx/site-opts.d/http.conf

# 配置 PHP 内存与上传限制（防止索引大体积 SPK 超时或溢出）
RUN echo "memory_limit = 1024M" > /usr/local/etc/php/conf.d/sspks.ini \
    && echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/sspks.ini \
    && echo "upload_max_filesize = 2048M" >> /usr/local/etc/php/conf.d/sspks.ini \
    && echo "post_max_size = 2048M" >> /usr/local/etc/php/conf.d/sspks.ini

USER www-data
