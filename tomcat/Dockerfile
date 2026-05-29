FROM tomcat:10.1-jdk11

# 删除默认应用
RUN rm -rf /usr/local/tomcat/webapps/*

# 复制你的博客war包
COPY app/*.war /usr/local/tomcat/webapps/ROOT.war

# 优化JVM参数
ENV JAVA_OPTS="-Xms256m -Xmx512m -XX:+UseG1GC"

# 设置时区
RUN ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime

EXPOSE 8080

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD curl -f http://localhost:8080/ || exit 1