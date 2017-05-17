## MySQL

Official Image: [https://hub.docker.com/_/mysql/](https://hub.docker.com/_/mysql/)

### Custom conf

```ini
[mysqld]

# By default we only accept connections from localhost
bind-address   = 0.0.0.0

# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0

# Enable binlog (if needed)
log-bin          = /var/lib/mysql/binlog
expire-logs-days = 30
max-binlog-size  = 1024M
server-id        = 1
```

### Docker Run Args

- `--name mysql`
- `-v /home/jk/data:/var/lib/mysql` (Default data dir)
- `-v /home/jk/mysql-confs:/etc/mysql/conf.d` (Default conf dir)
- `-p 3306:3306` (Default port. Make sure the 3306 of the host is accessible)
- `-e MYSQL_ROOT_PASSWORD=my-secret-pw` (If data dir contains files of an existing database instance, root password will be omitted anyway.)
- `mysql:5.7`

`$ docker run --name mysql -v /home/jk/data:/var/lib/mysql -v /home/jk/mysql-confs:/etc/mysql/conf.d -p 3306:3306 -d mysql:5.7`

Use `netstat -tulpen` to list host port usage to check the running status of MySQL.

### MySQL CLI

`$ docker run -it --link mysql:mysql --rm mysql sh -c 'exec mysql -h "$MYSQL_PORT_3306_TCP_ADDR" -P "$MYSQL_PORT_3306_TCP_PORT" -u root -p "$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'`