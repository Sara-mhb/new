FROM mysql:9.4

# Modify existing mysql user to use consistent UID/GID
RUN usermod -u 1526 mysql && groupmod -g 1526 mysql

# Let the entrypoint handle directory creation and ownership
# Remove the manual chown as it may conflict with entrypoint logic

# Environment variables for MySQL initialization
ENV MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD:-root}
ENV MYSQL_DATABASE=${MYSQL_DATABASE}
ENV MYSQL_USER=${MYSQL_USER}  
ENV MYSQL_PASSWORD=${MYSQL_PASSWORD}

# Switch to mysql user for security
USER mysql

# Expose MySQL port
EXPOSE 3306

# Default command
CMD ["mysqld"]
