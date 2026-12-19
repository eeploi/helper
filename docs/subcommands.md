# Subcommands

Run as `sudo eeploi-helper <subcommand> [arguments]`. Only a certificate, a worker command, cron lines, a database password and the script for `run-as` come on stdin, and each is checked. Files a root service reads (vhosts, PHP-FPM pools, Supervisor configs, cron files, Redis units and configs) are built by the helper from checked arguments, never taken from the caller. Logs those services open as root go to `/var/log`, never to a folder the caller can write.

Every site runs as its own Linux user, a site user, with its home in `/srv/eeploi/<user>`. See [Site users](site-users.md). `<user>` below is always a site user.

| Subcommand | Does |
|---|---|
| `version` | Prints the helper version. Deprecated: use `eeploi-helper --version`, which anyone may run without sudo. Removed in 1.8.0 |
| `nginx-test` | `nginx -t` |
| `nginx-reload` | Reloads nginx |
| `php-fpm-reload <version>` | Reloads PHP-FPM for that version, like `8.4` |
| `site-user-create <user> <domain>` | Makes the site user for a domain: the registry file, the user and its group, and its home `/srv/eeploi/<user>` (`750`, the nginx user may pass through). Called again for the same user and domain, it changes nothing. Deploy user only |
| `run-as <user>` | Runs the script from stdin with `bash` as the site user, in a clean environment. Nothing goes on the command line. Deploy user only |
| `releases-own <user>` | Gives the site's `releases` folder, `/srv/eeploi/<user>/<domain>/releases` with the domain from the registry, and every folder and single-link file in it that root or the deploy user owns back to the site user, in one walk (`find -depth … -execdir chown -h`, so links are changed themselves and never followed, a folder's files come before the folder, and other users' files and files with more than one link stay as they are). Runs from inside the site's folder, which may not be a link, and only with `fs.protected_hardlinks` on. Deploy user only |
| `php-pool-write <version> <user>` | Writes the site's PHP-FPM pool (`/etc/php/<version>/fpm/pool.d/eeploi-<user>.conf`), runs as the site user, socket `/run/php/php<version>-fpm-<user>.sock` owned by the nginx user with mode `0600`, so only that user may open it, not its group. Session upload progress is locked off (`php_admin_flag[session.upload_progress.enabled] = off`), so the site's `.user.ini` or `ini_set()` can't turn it on. Also writes `conf.d/90-eeploi.ini` with `opcache.validate_permission = 1`. Tests the config with `php-fpm<version> -t` before the reload; on failure the old files come back. One pool per site: when the registry lists the site's pool for another PHP version, that pool goes once the new one passes its test, the old version is tested and reloaded too, and on a failed test both pools come back. Pools of other panels are never touched |
| `redis-create <user> [<mb>]` | Prepares the site's own Redis, stopped: see [Redis per site](redis.md). Deploy user only |
| `redis-start <user>` | Starts the site's Redis and keeps it on after a reboot (`systemctl enable --now`). Deploy user only |
| `redis-stop <user>` | Stops it and keeps it off (`systemctl disable --now`). Its data stays. Deploy user only |
| `vhost-write <domain> <user> <php-version>` | Writes eeploi's vhost for the domain of that site user: HTTPS only, root `/srv/eeploi/<user>/<domain>/current/public`, certificate `/etc/nginx/ssl/<domain>.crt`, logs in `/var/log/nginx`, PHP through the site's own socket. nginx follows a link in the site only when the link and its target have the same owner (`disable_symlinks if_not_owner from=/srv/eeploi/<user>`) |
| `vhost-backup <domain>` | Copies the vhost and its SSL include to `/var/lib/eeploi/nginx/<domain>` (root only), before a take-over changes them |
| `vhost-restore <domain>` | Puts that copy back |
| `vhost-enable <domain>` | Links the vhost into `sites-enabled` |
| `vhost-disable <domain>` | Removes the link from `sites-enabled` |
| `vhost-remove <domain>` | Removes the vhost and its link. Every check runs before anything is removed |
| `vhost-set-root <domain> <old> <new>` | Changes the vhost's one `root <old>;` line to `root <new>;`. Both must be inside an allowed home folder. A root in a site user's home must be in the folder of that user's own domain, `/srv/eeploi/<user>/<domain>/`, and gets `disable_symlinks if_not_owner from=/srv/eeploi/<user>;` right after it, once. That root line must sit at the top level of a server block that listens on port 443 (not inside a `location` or `if`), the vhost may have no `disable_symlinks` line of its own, and no line may combine a quote with `{`, `}` or `#`; otherwise it is refused. Moved back to a panel home, eeploi's `disable_symlinks` line goes. Every `include` in the vhost, and in what it includes, must be in `/etc/nginx` (a relative one counts from there), and so must every file an `ssl_` or `auth_` directive names, matched by pattern so the `proxy_`, `grpc_` and `uwsgi_` ones and later ones count too (certificates, keys, `ssl_crl`, `ssl_dhparam`, `ssl_key_log`, every `…ssl_…_file` and `auth_…_file`); every `access_log` and `error_log` must be in `/var/log/nginx`. Each of those files and every folder up to there must be root-owned and not writable by group or others, and a log may not be a link; otherwise it is refused. A temp or cache path (any `…_temp_path` or `…_cache_path`) and any njs, Perl, XSLT, GeoIP or Lua directive is refused. A path in one pair of quotes is read without them. A line with a quote and a `#`, an open quote, or a `#` inside a word is refused. Words split on a carriage return too, as in nginx. Runs `nginx -t`; on failure the old vhost comes back |
| `vhost-set-socket <domain> <from> <to>` | Changes the exact line `fastcgi_pass unix:<from>;` to `unix:<to>;`. Only PHP-FPM sockets in `/run/php` or `/var/run/php`. `<to>` is the pool of the site user listed for that domain. `<from>` may also be a socket the vhost still uses: the default one per version, `php<version>-fpm-eeploi.sock` from 1.0.1, or a panel's pool per user; never another site user's. The vhost's includes, logs and files are checked as for `vhost-set-root`. Runs `nginx -t`; on failure the old vhost comes back. It doesn't reload nginx: the caller runs `nginx-reload` once, after the whole swap. Going back to a panel's socket is `vhost-restore` |
| `vhost-set-cert <domain>` | Points the vhost's certificate lines to `/etc/nginx/ssl/eeploi-<domain>.crt` and `.key` |
| `ssl-csr <name>` | Makes a private key (once, mode `600` from the start) and prints a certificate request |
| `ssl-write <name>` | Writes a certificate from stdin. Only one PEM certificate is accepted |
| `ssl-remove <name>` | Removes a certificate and its key |
| `supervisor-write <program> <user> <directory> <processes>` | Writes a Supervisor program `eeploi-<domain>-<name>` with the one-line command from stdin. `<name>` is `a-z`, `0-9` and `-`, so no dot; a name that also fits another listed domain is refused. Runs as the site user, in a folder under `/srv/eeploi/<user>/<domain>/`, 1 to 32 processes. The log goes to `/var/log/supervisor/eeploi/<user>/`, a folder owned by root with group `<user>` (`750`), so a site reads only its own worker logs. A `%` in the command is refused |
| `supervisor-remove <program>` | Removes a Supervisor program `eeploi-*` |
| `supervisor-remove-site <domain>` | Removes the Supervisor programs the site's registry lists, and their `.paused` copies |
| `supervisor-pause <config>` | Renames a Supervisor config to `.paused` |
| `supervisor-resume <config>` | Renames it back |
| `supervisor-update` | `supervisorctl reread` and `update` |
| `cron-write <user>` | Writes one line to `/etc/cron.d/eeploi-<user>`: `* * * * * <user> php[<version>] /srv/eeploi/<user>/<domain>/current/artisan schedule:run > /dev/null 2>&1`. Nothing else is allowed |
| `cron-remove <user>` | Removes that cron file |
| `crontab-remove-lines <domain>` | Removes the exact lines from stdin from `/etc/crontab` and keeps them in `/var/lib/eeploi/crontab/<domain>`. Only jobs that run as `ploi` or `forge` on a path in their home |
| `crontab-restore <domain>` | Adds those lines back, once each. Other changes to `/etc/crontab` stay |
| `env-install <from> <to> <owner>` | Copies a `.env` from `/home/ploi` or `/home/forge` (the source must end in `/.env`, also after resolving links) into the home of the site user `<owner>`, mode `640`. `ploi` or `forge` reads the source, the site user writes the copy; root opens neither |
| `storage-copy <from> <to> <owner>` | Copies a `storage` folder from `/home/ploi` or `/home/forge` (the source must end in `/storage`, also after resolving links) into the home of the site user `<owner>`. `ploi` or `forge` reads the source, the site user unpacks it; root opens neither |
| `db-create <engine> <name> <user> <socket\|password>` | Creates a database and its user on the local MySQL, MariaDB or Postgres. `socket`: the user logs in over the socket as the site user of the same name, with no password. `password`: password login, with the password from stdin. The user gets that one database, nothing else. See [Databases](databases.md) |
| `firewall-close-22` | Closes port 22 in UFW. Only on a server eeploi created (see [Settings on the server](settings.md)) |
| `self-update <version>` | Installs a signed release (see [Self-update](self-update.md)). Only a newer one |
| `recipe-run <version> <provider>` | Runs the `always` steps of a signed [eeploi recipes](https://github.com/eeploi/recipes) release that are new or changed on this server, then every check. See [Recipes](recipes.md). Deploy user only |
| `first-boot <version> <provider>` | Builds a new server at its first boot from a signed recipes release: every step, whatever its marker, then every check. Root itself only, never through sudo, and only before a good run here. See [First boot](first-boot.md) |
| `server-report` | Shows what eeploi did, whether every kept check passes, and how the server is set up now, as JSON. Reads only. See [Server report](server-report.md) |
| `server-usage` | Shows how full the server is: each disk, memory and swap, in bytes, as JSON. Reads only, answers within a second. See [Server usage](server-usage.md) |
| `server-reboot` | Reboots the server about 5 seconds after it answers, never in the middle of a `recipe-run`. See [Reboot](reboot.md). Deploy user only |

Allowed home folders: `/home/ploi`, `/home/forge`, `/home/eeploi`, the deploy user's, and `/srv/eeploi/<user>` of a site user.

Only the deploy user may call the helper, through sudo. `ploi`, `forge` and every other user are refused, for every subcommand. Since 1.0.2; before, `ploi` and `forge` could call the subcommands that take no site user. A caller that isn't root is told so before anything is read (since 1.7.0). `--version` and `--help` are no subcommands: they run for anyone.
