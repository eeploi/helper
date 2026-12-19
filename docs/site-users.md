# Site users

One Linux user per site, named like `shop_example`: a lowercase letter, then `a-z`, `0-9` or `_`, at most 32, with at least one `_` after the first letter. No standard user or group of the system or of a package has one. Never `root`, `eeploi`, the deploy user, `ploi`, `forge`, `ubuntu`, `www-data`, the nginx user and group, `postgres`, `mysql`, `redis`, `nobody` or `nogroup`. Never the name of a standard group that grants root or close to it, whether or not that group exists yet: `admin`, `wheel`, `sudo`, `adm`, `staff`, `shadow`, `disk`, `kmem`, `tty`, `utmp`, `crontab`, `docker`, `lxd`, `incus`, `libvirt`, `kvm`, `video`, `render`, `input`, `sgx`, `lpadmin`, `sambashare`, `operator`, `daemon`, `bin`, `sys`, `backup` and `syslog`. `useradd` makes a group of the user's name, and a package installed later keeps a group that is already there.

**The registry.** `/etc/eeploi/sites/<user>`, one file per site user, owned by root, mode `644`. It holds `DOMAIN=<domain>` and every file and place of the site, one `KEY=value` line each, kept current by the subcommands that write or remove them:

```
DOMAIN=shop.example
HOME=/srv/eeploi/shop_example
VHOST=/etc/nginx/sites-available/shop.example
POOL=/etc/php/8.4/fpm/pool.d/eeploi-shop_example.conf
CRON=/etc/cron.d/eeploi-shop_example
SUPERVISOR=/etc/supervisor/conf.d/eeploi-shop.example-horizon.conf
LOGS=/var/log/supervisor/eeploi/shop_example
REDIS_CONF=/etc/eeploi/redis/shop_example.conf
REDIS_UNIT=eeploi-redis@shop_example.service
REDIS_DROPIN=/etc/systemd/system/eeploi-redis@shop_example.service.d/memory.conf
REDIS_SOCKET=/srv/eeploi/shop_example/.redis/redis.sock
```

The file is read line by line, never run. Only `DOMAIN` is used for checks. A file that is not root-owned, is a link, is writable by others, or has another line, is refused.

**The check.** Every subcommand that takes a site user first checks:

1. the name is valid, has an `_` after the first letter, and is not reserved;
2. its registry file is trusted, and lists the domain when one is given;
3. the user exists with uid 1000 or higher and home `/srv/eeploi/<user>`;
4. it is in no group but its own (`id -G`). A site user later added to `sudo`, `adm`, `docker` or another group is refused.

**`site-user-create <user> <domain>`.** Only for the deploy user itself. The domain must not be listed for another site user. The domain check and the new registry file happen under the registry's lock.

- Listed and there: the home gets `750` and the ACL again, and the answer is `exists: site user <user> for <domain>, nothing changed`.
- Listed, but the user is missing: the user is made.
- Not listed: no user, group or `/srv/eeploi/<user>` of that name may exist (`exists … and is not an eeploi site user`). The helper writes the registry file, makes `/srv/eeploi` (root, `755`) when missing, then runs `useradd --home-dir /srv/eeploi/<user> --create-home --user-group --shell /usr/sbin/nologin <user>`. When `useradd` fails, the registry file goes again.
- Then `chmod 750` on the home and `setfacl -m u:<nginx user>:x` (the `acl` package is installed first when `setfacl` is missing). Root changes the home folder itself, never anything in it.

**`run-as <user>`.** Only for the deploy user itself, with exactly one argument and the script on stdin. Neither stdin nor the output (stdout, stderr) may be a terminal. It runs, in a new session without a controlling terminal:

```
setsid --wait runuser -u <user> -- env -i HOME=/srv/eeploi/<user> USER=<user> LOGNAME=<user> PATH=/usr/local/bin:/usr/bin:/bin LANG=C.UTF-8 /bin/bash -s
```

`--wait` keeps the script's exit code.

The system log gets `run-as <user>`, never the script.

| Subcommand | Does |
|---|---|
| `site-user-create <user> <domain>` | Makes the site user for a domain: the registry file, the user and its group, and its home `/srv/eeploi/<user>` (`750`, the nginx user may pass through). Called again for the same user and domain, it changes nothing. Deploy user only |
| `run-as <user>` | Runs the script from stdin with `bash` as the site user, in a clean environment. Nothing goes on the command line. Deploy user only |
| `releases-own <user>` | Gives the site's `releases` folder, `/srv/eeploi/<user>/<domain>/releases` with the domain from the registry, and every folder and single-link file in it that root or the deploy user owns back to the site user, in one walk (`find -depth … -execdir chown -h`, so links are changed themselves and never followed, a folder's files come before the folder, and other users' files and files with more than one link stay as they are). Runs from inside the site's folder, which may not be a link, and only with `fs.protected_hardlinks` on. Deploy user only |
