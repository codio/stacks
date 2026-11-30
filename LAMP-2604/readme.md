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

If MySQL fails to start during the playbook, the playbook prints `/var/log/mysql/error.log` and the `mysql.service` journal.

## Why the mysql.service drop-in

On a box created from this stack (Codio "create stack"), the rootfs is an overlay. The stack image is the read-only lower layer (`/mnt/stacks/storage/<stack>/rootfs`), and the box's changes go to an upper layer on EFS. So `/var/lib/mysql` starts in the lower layer. There, `close()` of a read-only file descriptor on InnoDB files returns EINVAL. MySQL 8.4 opens `mysql.ibd` read-only at startup, so InnoDB aborts with:

```
[ERROR] [MY-012646] [InnoDB] File (unknown): 'close' returned OS error 122. Cannot continue operation
```

strace shows `openat("./mysql.ibd", O_RDONLY) = 6` and then `close(6) = -1 EINVAL`. Ordinary files in the image are not affected (`close()` on `/etc/os-release` works). MySQL 5.7 on the 18.04 stack was not affected because it opens `ibdata1` and `ib_logfile*` read-write first, which copies them to the upper layer.

`files/mysql-copy-up.conf` is installed as `/etc/systemd/system/mysql.service.d/codio.conf`. Before mysqld starts, it runs `touch -c` on everything in `/var/lib/mysql` as root. Changing a file's metadata copies the whole file up to the EFS layer, where `close()` works. After the first start this step changes nothing, and if the platform fixes the overlay it becomes a no-op. The platform side (EINVAL from `close()` on lower-layer files) should be reported to the platform team.
