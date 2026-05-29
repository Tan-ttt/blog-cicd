FROM mysql:8.0

# 设置字符集
ENV MYSQL_ROOT_PASSWORD=Blog@123456
ENV MYSQL_DATABASE=blogdb
ENV MYSQL_USER=bloguser
ENV MYSQL_PASSWORD=Blog@123456
ENV LANG=C.UTF-8

# 复制初始化SQL
COPY init/ /docker-entrypoint-initdb.d/

# 自定义MySQL配置
RUN echo '[mysqld]' >> /etc/mysql/conf.d/custom.cnf && \
    echo 'character-set-server=utf8mb4' >> /etc/mysql/conf.d/custom.cnf && \
    echo 'collation-server=utf8mb4_unicode_ci' >> /etc/mysql/conf.d/custom.cnf

EXPOSE 3306