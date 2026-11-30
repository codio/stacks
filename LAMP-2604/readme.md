# LAMP on Ubuntu 26.04, rebuilt from the old 18.04 VM

`playbook.yaml` installs Apache, MySQL and PHP on a Codio Ubuntu 26.04 box and reproduces the configuration of the old Ubuntu 18.04 LAMP VM. The inventory of the old VM is in `old-data/` (`stepN.sh` is the command, `stepN.txt` its output; `lamp-config.tgz`, `www.tgz`, `databases.sql`, `users.sql` are the backups).

Run inside the VM:
```
sudo ansible-playbook playbook.yaml > ansible.log 2>&1
```

The play ends with checks: Apache config test, mod_php on mpm_prefork with mod_rewrite, every PHP module from `old-data/php-modules.txt` (minus known removals), codio's MySQL login through `~/.my.cnf`, and `innodb_flush_method = fsync`.

## Old → new

| Component | Ubuntu 18.04 (old) | Ubuntu 26.04 |
|---|---|---|
| Apache | 2.4.29, mod_php, mpm_prefork | 2.4.x, mod_php, mpm_prefork |
| PHP | 7.2 | 8.5 |
| MySQL | 5.7 | 8.4 |

Kept as on the old VM:
- Apache listens on 3000 and 9500 (`files/ports.conf`), DocumentRoot `/home/codio/workspace` with `AllowOverride all` (`files/vhost.conf`), extra modules `rewrite`, `status`, `deflate`.
- Stock `php.ini` (the old one had no custom settings).
- MySQL datadir `/var/lib/mysql`, stock `mysql.service`, root password `codio`, `~/.my.cnf` for codio.

Changed or dropped:
- `php-json`: JSON is part of PHP core since 8.0.
- `wddx`: removed in PHP 7.4.
- `php-xmlrpc`: xmlrpc left PHP core in 8.0. The playbook installs the PECL package only if apt has it, otherwise it prints a message. Alternative: `composer require phpxmlrpc/phpxmlrpc` in the workspace.
- `php-opcache`: installed only if apt has it (OPcache is built in since PHP 8.5).
- `python-mysqldb` → `python3-mysqldb`.
- MySQL root uses `caching_sha2_password`: `mysql_native_password` is disabled by default in 8.4.
- `query_cache_*` settings are gone (removed in MySQL 8.0).

## Why `innodb_flush_method = fsync`

The box rootfs is overlayfs on EFS. MySQL 8.4 defaults to `O_DIRECT`, which fails there with EINVAL, reported by InnoDB as "OS error 122" (100 + errno). MySQL 5.7 on the old VM used fsync with the same datadir and worked, so `files/mysql-codio.cnf` restores fsync and turns off native AIO. The file is installed before `mysql-server`, because the package's postinst initializes the datadir and starts the server.

If MySQL still fails to start, the playbook prints `/var/log/mysql/error.log` and the `mysql.service` journal. If they show "OS error 122", the rootfs can't hold the datadir even with fsync. Then use the workspace-datadir approach from `LAMP-2604/`.
