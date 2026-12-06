<p align="center">
<a href="https://github.com/eeploi/helper/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://github.com/eeploi/helper/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
<a href="https://github.com/eeploi/helper/releases/latest"><img src="https://img.shields.io/github/v/release/eeploi/helper" alt="Latest release"></a>
<a href="LICENSE.md"><img src="https://img.shields.io/github/license/eeploi/helper" alt="License"></a>
</p>

# eeploi-helper

## About

The only command [eeploi](https://eeploi.com) may run as root on your server.

eeploi connects to your server as a normal user, `eeploi`. That user has no root access, except for this one file. One sudo rule allows it:

```
eeploi ALL=(root) NOPASSWD: /usr/local/sbin/eeploi-helper
```

The helper has a fixed list of subcommands. Each one checks its arguments and does one fixed thing. Anything else is refused. You can read every line that runs as root right here.

One subcommand is not for that user: `first-boot`, which root runs itself, once, at a new server's first boot. Through sudo it is refused.

## Subcommands

Run as `sudo eeploi-helper <subcommand> [arguments]`. Only a certificate, a worker command, cron lines, a database password and the script for `run-as` come on stdin, and each is checked. Files a root service reads (vhosts, PHP-FPM pools, Supervisor configs, cron files, Redis units and configs) are built by the helper from checked arguments, never taken from the caller. Logs those services open as root go to `/var/log`, never to a folder the caller can write.

Every site runs as its own Linux user, a site user, with its home in `/srv/eeploi/<user>`. See [Site users](#site-users). `<user>` below is always a site user.

| Subcommand | Does |
|---|---|
| `version` | Prints the helper version |
| `nginx-test` | `nginx -t` |
| `nginx-reload` | Reloads nginx |
| `php-fpm-reload <version>` | Reloads PHP-FPM for that version, like `8.4` |
| `site-user-create <user> <domain>` | Makes the site user for a domain: the registry file, the user and its group, and its home `/srv/eeploi/<user>` (`750`, the nginx user may pass through). Called again for the same user and domain, it changes nothing. Deploy user only |
| `run-as <user>` | Runs the script from stdin with `bash` as the site user, in a clean environment. Nothing goes on the command line. Deploy user only |
| `releases-own <user>` | Gives the site's `releases` folder, `/srv/eeploi/<user>/<domain>/releases` with the domain from the registry, and every folder and single-link file in it that root or the deploy user owns back to the site user, in one walk (`find -depth … -execdir chown -h`, so links are changed themselves and never followed, a folder's files come before the folder, and other users' files and files with more than one link stay as they are). Runs from inside the site's folder, which may not be a link, and only with `fs.protected_hardlinks` on. Deploy user only |
| `php-pool-write <version> <user>` | Writes the site's PHP-FPM pool (`/etc/php/<version>/fpm/pool.d/eeploi-<user>.conf`), runs as the site user, socket `/run/php/php<version>-fpm-<user>.sock` owned by the nginx user with mode `0600`, so only that user may open it, not its group. Session upload progress is locked off (`php_admin_flag[session.upload_progress.enabled] = off`), so the site's `.user.ini` or `ini_set()` can't turn it on. Also writes `conf.d/90-eeploi.ini` with `opcache.validate_permission = 1`. Tests the config with `php-fpm<version> -t` before the reload; on failure the old files come back. One pool per site: when the registry lists the site's pool for another PHP version, that pool goes once the new one passes its test, the old version is tested and reloaded too, and on a failed test both pools come back. Pools of other panels are never touched |
| `redis-create <user> [<mb>]` | Prepares the site's own Redis, stopped: see [Redis per site](#redis-per-site). Deploy user only |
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
| `db-create <engine> <name> <user> <socket\|password>` | Creates a database and its user on the local MySQL, MariaDB or Postgres. `socket`: the user logs in over the socket as the site user of the same name, with no password. `password`: password login, with the password from stdin. The user gets that one database, nothing else. See [Databases](#databases) |
| `firewall-close-22` | Closes port 22 in UFW. Only on a server eeploi created (see below) |
| `self-update <version>` | Installs a signed release (see below). Only a newer one |
| `recipe-run <version> <provider>` | Runs the `always` steps of a signed [eeploi recipes](https://github.com/eeploi/recipes) release that are new or changed on this server, then every check. See [Recipes](#recipes). Deploy user only |
| `first-boot <version> <provider>` | Builds a new server at its first boot from a signed recipes release: every step, whatever its marker, then every check. Root itself only, never through sudo, and only before a good run here. See [First boot](#first-boot) |
| `server-report` | Shows what eeploi did, whether every kept check passes, and how the server is set up now, as JSON. Reads only. See [Server report](#server-report) |
| `server-usage` | Shows how full the server is: each disk, memory and swap, in bytes, as JSON. Reads only, answers within a second. See [Server usage](#server-usage) |
| `server-reboot` | Reboots the server about 5 seconds after it answers, never in the middle of a `recipe-run`. See [Reboot](#reboot). Deploy user only |

Allowed home folders: `/home/ploi`, `/home/forge`, `/home/eeploi`, the deploy user's, and `/srv/eeploi/<user>` of a site user.

Only the deploy user may call the helper, through sudo. `ploi`, `forge` and every other user are refused, for every subcommand. Since 1.0.2; before, `ploi` and `forge` could call the subcommands that take no site user.

## Site users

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

## Redis per site

Every site can have a Redis of its own, running as the site user. It listens on no TCP port, only on a socket in the site's home. The unit and config stay root-owned, so the site can't change them.

| File | Owner | Holds |
|---|---|---|
| `/etc/systemd/system/eeploi-redis@.service` | root | One template for every site: `redis-server` with the site's config, as `User=%i` and `Group=%i`. Only Unix sockets (`RestrictAddressFamilies=AF_UNIX`), no swap (`MemorySwapMax=0`), only `.redis` writable (`ProtectSystem=strict`), and the kernel, cgroups, clock, devices and hostname out of reach (`Protect*`, `PrivateDevices`, `PrivateTmp`, `NoNewPrivileges`) |
| `/etc/systemd/system/eeploi-redis@<user>.service.d/memory.conf` | root | `MemoryMax`: the size plus 36 MB for Redis itself and its rewrite child |
| `/etc/eeploi/redis/<user>.conf` | root | `port 0`, `unixsocket /srv/eeploi/<user>/.redis/redis.sock` with `unixsocketperm 600`, `dir /srv/eeploi/<user>/.redis`, `appendonly yes`, `maxmemory <mb>mb`, `maxmemory-policy noeviction`, `enable-module-command no` and `enable-debug-command no` (both need Redis 7) |
| `/srv/eeploi/<user>/.redis` | the site user | The socket and the data, mode `700` |

- **`redis-create <user> [<mb>]`:** `<mb>` is a whole number from 32 to 1024, 128 by default (`maxmemory 128mb`, `MemoryMax=164M`). Writes the template (when missing or different), the config and the drop-in, then `systemctl daemon-reload`. The site user makes its own `.redis` folder. It starts nothing. Called again, it rewrites the config and the drop-in, for example with a new size; a running Redis then restarts, and when that fails, the old template, config and drop-in come back. The registry changes only after a good restart, or when Redis wasn't running.
- **`redis-start <user>`:** refused before `redis-create`, and when `redis-server` is not installed. The helper never installs Redis.
- **`redis-stop <user>`:** the data stays in the home, so it is there again after `redis-start`.

## Settings on the server

Two optional files, both owned by root and not writable by anyone else. The helper refuses to run when they are not.

| File | Does |
|---|---|
| `/etc/eeploi/helper.conf` | `DEPLOY_USER=<user>`, when the deploy user is not `eeploi`. Only that line and comments are allowed. The file is read, never run |
| `/etc/eeploi/new-server` | Marker written when eeploi created the server. Without it, `firewall-close-22` refuses. On a server you bring yourself, eeploi never touches the SSH port or the firewall |
| `/etc/eeploi/recipes.conf` | The values the recipes use, written at the first boot: `DEPLOY_USER=<user>` (the same as the helper's), `SSH_PORT=<port>` (`22`, or `10000` to `32767`), `PHP=<version>` (`N.N`) and `PROVIDER=<name>` (the server's provider, `a-z`, `0-9` and `-`), each once, and comments. Read line by line, never run. Without it, `recipe-run` refuses |

The helper writes two folders there itself: `/etc/eeploi/sites` (the registry, see [Site users](#site-users)) and `/etc/eeploi/redis`. The same rules apply to them.

The nginx user is read from the `user` line in `/etc/nginx/nginx.conf`. Without one it is `www-data`. A line the helper cannot read, two `user` lines or `root` are refused.

## Databases

```bash
sudo eeploi-helper db-create pgsql shop_example shop_example socket
echo "$password" | sudo eeploi-helper db-create pgsql shop_example shop_example password
```

- **Engine:** `mysql`, `mariadb` or `pgsql`. The helper checks the server runs the one you name.
- **Names:** database and user are a lowercase letter, then `a-z`, `0-9` or `_`, at most 32. No hyphens: a name never needs quoting. eeploi names a site's Unix user after its domain, every other character as `_` (`shop.example` gives `shop_example`), and uses that name for the database user and the database too. `mysql`, `information_schema`, `performance_schema`, `sys`, `postgres`, `template0`, `template1`, `root` and anything starting with `pg_` are refused.
- **Two ways in,** named by the fourth argument, which is required. Anything else is refused.
  - **`socket`:** the user has no password at all. Only processes running as the Unix user of the same name get in, over the local socket. Postgres: a role without a password (peer auth). MariaDB: `IDENTIFIED VIA unix_socket`. MySQL: `IDENTIFIED WITH auth_socket`. The default for every site eeploi creates; nothing is stored, and the site's `.env` has no `DB_PASSWORD`. Stdin is ignored: it is never read, so an open stdin can't make the helper wait.
  - **`password`:** the password comes on stdin. For a site that already has a password, or a database reached over TCP. Nothing on stdin, a lone newline, a terminal or an invalid password is refused: it never falls back to socket login.
- **The Unix user (socket login):** must pass the [site user check](#site-users): socket login is only for a user the helper made, never a system user or one that runs more than one site (the deploy user, `eeploi`, `ploi`, `forge`).
- **The auth_socket plugin (MySQL, socket login):** Ubuntu's MySQL installs it when root has no password. When it is not active, the helper installs it first (`INSTALL PLUGIN auth_socket SONAME 'auth_socket.so'`), the one plugin shipped with MySQL for this. MariaDB has `unix_socket` built in and on; when it is not active, the helper refuses.
- **Password:** on stdin only, 16 to 128 of `A-Z a-z 0-9 . _ ~ + / = -`. Never an argument, never in the system log, never in a file, never printed. The SQL goes to the client on stdin, so it is on no command line. The session turns off the server's statement logs first (`sql_log_off`; for Postgres `log_statement`, `log_min_error_statement`, `log_min_duration_statement`, `pg_stat_statements.track_utility`). On an error only the error lines are shown, without the password.
- **How:** MySQL and MariaDB as root through the local socket. Postgres as the `postgres` user (`runuser -u postgres -- psql`). Both with a clean environment, so no option file or variable from the caller counts.
- **What it makes:** MySQL and MariaDB: the user `'<user>'@'localhost'`, the database (`utf8mb4`, `utf8mb4_unicode_ci`) and `ALL PRIVILEGES` on that database only. With password login the same user on `127.0.0.1` too, with the same password and grant, so Laravel's default `DB_HOST=127.0.0.1` works without a name lookup. Socket login stays on `localhost` only: a socket has no IP. Postgres: a login role without any other rights (`NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS`), the database owned by it (`UTF8`), closed to `PUBLIC`.
- **Already there:** both there with that grant (Postgres: that owner) and the same way in is a success that changes nothing: `exists: …, nothing changed (socket login)`. A user that exists keeps its password: `created: … (password login, the user existed, its password is unchanged)`. A user that exists never gets a `127.0.0.1` user: the password on stdin could be anyone's. So a password user from 1.0.0 stays on `localhost` only: `created: … (password login, the user existed on localhost only, its password is unchanged)`.
- **Refused:** a database another user has rights on, a database that exists but is not the user's, a user with global rights (Postgres: role attributes or role memberships), a user with rights on another database, a user that exists with the other way in (`user … exists with password login, not socket login`): it is never switched, a user on `127.0.0.1` for socket login, and a user on `127.0.0.1` without one on `localhost`.

Every refusal and error exits with `64` and one line on stderr, like the other subcommands.

## Install by hand

You need `curl` and `minisign` (`apt install minisign`).

```bash
VERSION=1.0.2
curl -fLO https://github.com/eeploi/helper/releases/download/v$VERSION/eeploi-helper
curl -fLO https://github.com/eeploi/helper/releases/download/v$VERSION/eeploi-helper.minisig
minisign -VHm eeploi-helper -P RWSoGWKrJHDJoknVaEcX3dz5ew9zWZPqae2Qn2d3M+SGxNBT99NZGiLA
sudo install -o root -g root -m 755 eeploi-helper /usr/local/sbin/eeploi-helper
```

Then the sudo rule, checked by `visudo` before it goes live:

```bash
echo 'eeploi ALL=(root) NOPASSWD: /usr/local/sbin/eeploi-helper' | sudo tee /etc/sudoers.d/.eeploi > /dev/null
sudo chmod 440 /etc/sudoers.d/.eeploi
sudo visudo -cf /etc/sudoers.d/.eeploi && sudo mv /etc/sudoers.d/.eeploi /etc/sudoers.d/eeploi
```

The release key is also in `eeploi-helper` itself (`PUBKEY`). Check that both match.

## Self-update

```bash
sudo eeploi-helper self-update 1.1.0
```

1. Checks the version is a plain `x.y.z`, and newer than the installed one (compared by number: `1.0.10` is newer than `1.0.9`). The same or an older version is refused.
2. Downloads `eeploi-helper` and `eeploi-helper.minisig` of that release from GitHub.
3. Checks the signature with the key built into the running helper. Only a prehashed signature is accepted (`minisign -V -H`), a legacy one is refused. A bad signature changes nothing.
4. Checks the new file with `bash -n`, and that its `version` is the one you asked for.
5. Installs it as root, mode `755`, in one move.

Going back, or installing the same version again, is not possible: an older release may still have a bug a newer one fixed. The sudo rule never changes: it names the path, not the content.

## Recipes

A server eeploi creates is built at its first boot by the steps of an [eeploi recipes](https://github.com/eeploi/recipes) release. `recipe-run` updates that server to a newer release:

```bash
sudo eeploi-helper recipe-run 0.4.0 hetzner
```

1. Checks the version (`x.y.z`) and the provider (`a-z`, `0-9` and `-`), reads `/etc/eeploi/recipes.conf` (see [Settings on the server](#settings-on-the-server)), refuses a provider that differs from its `PROVIDER`, and reads this server's OS from `/etc/os-release` (`ID` and `VERSION_ID`, read line by line, never run), such as `ubuntu-26.04`.
2. Refuses a release older than the last one that ran well here. The same release may run again.
3. Downloads the release's manifest for that provider and OS, `recipes-<version>-<provider>-<os>.manifest`, and its `.minisig` from GitHub, and checks the signature with the recipes key built into the helper (`RECIPES_PUBKEY`, a key of its own, apart from the helper's). Only a prehashed signature is accepted, a legacy one is refused. A bad signature stops it: nothing else is downloaded, nothing runs.
4. Reads the manifest line by line: `format 1`, the `release` asked for, the `target` `<provider> <os>` of this server, a `min-helper` no newer than this helper, then a `step` line per step in run order (its SHA-256, its marker `first-boot`, `always` or `window`, and its path) and a `file` line per other file. A path that is absolute, has an empty part or a part that starts with `.` or `-` (so no `.` or `..`), or appears twice is refused.
5. Downloads the package `recipes-<version>.tar.gz` (4 MB at most, 8 MB unzipped, at most 200 files in the manifest). A package with a link or any other file that is not a plain file or folder is refused. Reads every file the manifest lists out of it, one by one, into a folder of its own; the package is never unpacked as it is. Each file must match its SHA-256, so a changed or a missing file is refused before anything runs. The files a run uses may hold no placeholder but `{user}`, `{port}`, `{php}`, `{version}` and `{name}`, and those never in bash's own braces (`${user}`).
6. Runs the `always` steps in order, each as `stack/start.sh`, `stack/values.sh` and the step under `set -euo pipefail`, with the values from `recipes.conf` and the OS filled in: a step that is new or changed since the last good run here, and an unchanged one whose check fails now. `first-boot` and `window` steps never run. A failed step stops the steps after it.
7. Runs every check of the release, each on its own after the values, under `set -euo pipefail`. Checks only read.
8. After every step went well, writes `/var/lib/eeploi/recipes/state` (root-owned): when the first good run here was (`first`, never written for a server whose state is from before 1.2.0), when this one ran (`ran`, UTC), the release and the SHA-256 of each step. Then keeps the release's checks, probes and `stack/values.sh` for [the server report](#server-report) in `/var/lib/eeploi/recipes/kept` (root-owned, swapped in whole; the same or a newer release replaces them, never an older one).

Steps and checks run as root, from `/`, with a clean environment and no stdin. What they print goes to stderr. One `recipe-run` at a time. stdout has only these lines, and a line per step and per run goes to the system log:

```
recipe-run 0.4.0 hetzner ubuntu-26.04
step same stack/06-fail2ban.sh
step ran stack/07-updates.sh
step failed stack/09-logs.sh
step skipped <each step after a failed one>
check ok stack/07-updates.check.sh
check failed stack/09-logs.check.sh
result failed
```

Exit `0`: every step and check went well. `1`: a step or check failed, or the run stopped after its steps started (then there may be no `result` line). `64`: refused, nothing ran. A server built before the recipes wrote `recipes.conf`, or one eeploi took over, has no such file and is refused.

## First boot

A new server is built at its first boot from a signed recipes release. Its user data runs, as root:

```bash
eeploi-helper first-boot 0.13.0 hetzner
```

1. Refuses a call through sudo, from any user, and a caller that is not root (exit `64`). Every other subcommand stays for the deploy user only.
2. Refuses a server where a good run already happened: once `/var/lib/eeploi/recipes/state` is there (also a link), checked under `recipe-run`'s lock, `first-boot` never runs again. Then only `recipe-run` updates the server.
3. Checks, downloads and verifies as `recipe-run` does (steps 1 to 5 of [Recipes](#recipes)), and refuses what it refuses. The manifest must also list `first-boot/start.sh` as a file.
4. Runs every step in manifest order, whatever its marker (`first-boot`, `always` or `window`), each as `stack/start.sh`, `stack/values.sh`, `first-boot/start.sh` and the step under `set -euo pipefail`, with the same values filled in. The placeholder check covers every file it runs. A failed step stops the steps after it; the helper reports nothing itself.
5. Then every check, the state and the kept set, as `recipe-run`. The state lists the `always` steps only, so a later `recipe-run` of the same release finds them unchanged.

It reads none of the first boot's own values: the steps read them. The output, the system log and the exit codes are those of `recipe-run`, with `first-boot` in place of `recipe-run` and `root` as the caller. As with `recipe-run`, a failed step leaves no state, and a failed check alone leaves one; `first-boot` exits `1` either way, and eeploi builds such a server again.

The recipes' first-boot failure report reads this output, so it is a contract, pinned by the tests' "first-boot: the output contract" cases:

- On stdout, in order: `first-boot <version> <provider> <os>`, then a `step ran|same|failed|skipped <path>` line per step, a `check ok|failed <path>` line per check, and `result ok|failed`.
- Each step runs as `stack/start.sh`, `stack/values.sh`, `first-boot/start.sh`, `set -euo pipefail` and the step, in that order. Every step runs, whatever its marker.
- Exit `0` means `result ok`, and `1` means a step or check failed. `64` means it was refused before any step ran, with no result line.

## Server report

```bash
sudo eeploi-helper server-report
```

One call shows how a server eeploi built is set up, as JSON. It takes no argument (`--json` is gone since 1.4.0: the output is always JSON). Errors and the `usage:` line are plain text on stderr. It reads only: it writes nothing (but a work folder in `/tmp`, removed on exit), restarts nothing and downloads nothing. It waits while a `recipe-run` runs.

1. **What eeploi did:** the helper's version; the recipes release of the last good `recipe-run`, when it ran and when the first good one was (`not-recorded` for a state from before 1.2.0); the steps it ran, with their marker; the OS (`ID` and `VERSION_ID` from `/etc/os-release`), kernel and uptime; the values from `/etc/eeploi/recipes.conf`, the provider among them.
2. **Is it right:** every check `recipe-run` kept, run as `recipe-run` runs it, `ok` or `failed`, with what it printed as notes.
3. **How it is set up now:** the failed units (`systemctl --failed`, names only), the listening TCP ports with their process names (`ss -tlnpH`, never an address or a process id), then every kept probe of the recipes (eeploi/recipes `PROBES.md`), in manifest order, under its name: `ok` with its lines, `failed` ("probe failed": it exited non-zero, and shows no lines) or `not-installed` (no lines: its software isn't there). A probe runs as `bash <probe>` as root, from `/`, with only `PATH=/usr/sbin:/usr/bin:/sbin:/bin HOME=/root LC_ALL=C TMPDIR=/tmp`. Only its lines that match `^[a-z][a-z0-9_-]* [[:print:]]*[^[:space:]]$` are shown, the others counted; its stderr never.

A check or probe is stopped after 60 seconds and fails past 64 KB of output. Before anything runs, every folder and file of the kept set must be root-owned and not writable by others, and every file must match the SHA-256 in the set's list.

Each part has a `state`: the checks and probes `ran`, `none` or `not-run`; each check `ok` or `failed`; each probe `ok`, `failed` or `not-installed`; the values `ok`, `none` or `unreadable`; failed units and ports `ok` or `unknown`. The checks, for example:

```json
"checks":{"state":"ran","reason":"","release":"0.4.0","target":"hetzner ubuntu-26.04","results":[
  {"state":"ok","path":"stack/04-ssh.check.sh","notes":[]},
  {"state":"failed","path":"first-boot/00-lock-root.check.sh","notes":["root has a password (set after the first boot)"]}]}
```

- A server without `recipe-run` state shows `"setup":"not-eeploi"`, what eeploi did and the base: no checks and no probes.
- A server whose last good `recipe-run` was before 1.2.0 has no kept set yet: "none kept".
- A kept set that fails its checks, is of another release than the last good run, was kept for another OS than `os-release` names, or for another provider than `recipes.conf` names: what eeploi did and the base, and the checks and probes are `not-run`, with the reason. Exit `1`.
- A `recipes.conf` that can't be used: the same for the checks only; the probes take no values and still run, and their provider can't be checked.

Exit `0`: the report is whole, whether the checks pass or not. `1`: the checks or probes could not run. `64`: refused (an argument, a state or lock it can't trust, a `recipe-run` that keeps running).

## Server usage

```bash
sudo eeploi-helper server-usage
```

```json
{"disks":{"state":"ok","disks":[
  {"mount":"/","total":40000000000,"used":10000000000,"free":28000000000,"inodes_used":120000,"inodes_free":2500000},
  {"mount":"/boot/efi","total":109422592,"used":6291456,"free":103131136,"inodes_used":null,"inodes_free":null}]},
 "memory":{"state":"ok","total":4000526336,"used":1030926336,"available":2969600000},
 "swap":{"state":"ok","total":2147479552,"used":1048576,"available":2146430976}}
```

How full the server is, in bytes. It reads only: no `du`, no lock, nothing written, so it answers within a second.

- **Disks:** each local filesystem of a disk type (`df -l -t`: ext2, ext3, ext4, xfs, btrfs, zfs, vfat; never a loop device, so no tmpfs, overlay, snap or FUSE mount), with its mount, `total`, `used`, `free` (what `df` calls available: the reserved blocks are left out) and inodes used and free (`null` on a filesystem without inodes, such as the EFI partition or ZFS). A mount with a byte that isn't printable ASCII is left out; `df` itself shows a control character as `?`. When `df` fails or takes more than 5 seconds, the state is `unknown` and the list empty.
- **Memory and swap:** from `/proc/meminfo`. Memory: `MemTotal`, `MemAvailable`, and used is the total less what is available. Swap: `SwapTotal`, `SwapFree`; a server without swap shows zeros. A value it can't read: `unknown` and `null`.

Exit `0`: the usage, whatever it could read. `64`: refused (an argument).

## Reboot

```bash
sudo eeploi-helper server-reboot
```

```
reboot due 2026-11-22T19:00:05Z
reboot-required yes
boot-id 3f2b8c1e-7d4a-4e9b-a6c5-0d1e2f3a4b5c
```

It starts a transient systemd timer and service, `eeploi-reboot`, and answers at once, so the answer reaches the caller before the connection drops. About 5 seconds later the service runs `systemctl reboot`. `reboot-required` says whether `/var/run/reboot-required` is there; the server reboots either way. `boot-id` is the kernel's id of this boot (`/proc/sys/kernel/random/boot_id`, `unknown` when it can't be read): the reboot is done when a later call shows another one, not when the time has passed, since a reboot that waits for a `recipe-run` comes later.

- When the service starts and `recipe-run`'s lock (`/var/lib/eeploi/recipes/.lock`) is there, it first takes it, so a `recipe-run` or `server-report` that runs, or started in those seconds, finishes first, and holds it until the system stops the service. It waits 30 minutes at most: then it doesn't reboot, and says why in the system log, as it does when the lock can't be opened or `systemctl reboot` fails. Without the lock, no `recipe-run` ever ran here, and it doesn't wait.
- At most one reboot per 15 minutes, so a caller in a loop can't keep a server rebooting. Right before `systemctl reboot`, the service writes the time to `/var/lib/eeploi/reboot`; a call within 15 minutes of it is refused and says from when a reboot is allowed again. A reboot that didn't happen writes no time. A file that isn't root's alone is refused; a time more than 15 minutes ahead, or a file it can't read, is ignored and logged.
- While a reboot is pending, a second call starts nothing and prints `reboot pending <time>` (`unknown` when it can't tell), `reboot-required` and `boot-id`.

Exit `0`: the reboot is due or pending. `64`: refused (an argument, a lock it can't trust, a reboot within 15 minutes of the last, a reboot time it can't trust, a reboot it could not schedule).

## Dry run

`EEPLOI_HELPER_DRY_RUN=1` checks every argument and prints what the helper would run or write. It changes nothing. sudo drops the variable, so it is for tests only.

```bash
EEPLOI_HELPER_DRY_RUN=1 SUDO_USER=eeploi bash eeploi-helper php-fpm-reload 8.4
```

In dry-run mode only, `EEPLOI_HELPER_ETC` and `EEPLOI_HELPER_NGINX_CONF` point to test copies of `/etc/eeploi` and `nginx.conf`, and `EEPLOI_HELPER_DB_STATE` to a file with what `db-create`'s checks would find (`key=count` lines). A dry run of `db-create` prints the SQL with `<password>` in place of the password. `EEPLOI_HELPER_VHOST` points to a vhost for `vhost-set-root`, which then prints the vhost it would write, and for the include and log check of `vhost-set-socket`. Their includes count from the folder of `EEPLOI_HELPER_NGINX_CONF`, and `EEPLOI_HELPER_NGINX_LOGS` points to a test copy of `/var/log/nginx`.

`EEPLOI_HELPER_SYSTEM` points to a file with what the site-user checks would find on the server: `passwd <getent passwd line>`, `group <getent group line>`, `id <user>:<id -G output>`, `path <path that exists>`, `active <running unit>` and `description <unit> <text>` (what `systemctl show` gives as its description, for `server-reboot`). Without it, none of them exist. A dry run prints every file it would write, the registry included.

For `recipe-run`: `EEPLOI_HELPER_OS_RELEASE` points to a test `os-release`, `EEPLOI_HELPER_RECIPES_STATE` to a test state folder, `EEPLOI_HELPER_RECIPES_DOWNLOAD` to a folder with the release's files (copied in place of the download, then checked as usual), `EEPLOI_HELPER_RECIPES_RESULTS` to a file of `fail <path>` lines for the steps and checks that fail (and a `locked` line when another run holds the lock), and `EEPLOI_HELPER_MINISIGN` to a `minisign` outside `PATH`, and `EEPLOI_HELPER_NOW` sets the time written in the state. A dry run never runs a step or check: it prints each script.

For `server-report` and `server-usage`: `EEPLOI_HELPER_REPORT` points to a folder with what the system would show: `kernel` (`uname -r`), `uptime` (`/proc/uptime`), `failed` (`systemctl --failed`), `ss` (`ss -tlnpH`), `df` (`df`'s output) and `meminfo` (`/proc/meminfo`); a file that is not there reads as unknown. Unlike `recipe-run`'s, a dry run of `server-report` runs the kept checks and probes in the test state folder, so the tests see what the report makes of their output.

For `first-boot`: as for `recipe-run`, and `EEPLOI_HELPER_UID` stands in for the user id it checks (the tests never run as root).

For `server-reboot`: `EEPLOI_HELPER_REBOOT_STATE` points to a test file with the last reboot's time, and `EEPLOI_HELPER_NOW` sets the time now.

## Tests

```bash
bash tests/run.sh
```

Plain bash and `minisign`: the `recipe-run` cases sign test releases with a key pair made for the run. Runs `bash -n`, `shellcheck` when installed, `tests/decisions.sh` (see [Decisions](#decisions)) and the dry-run cases. CI runs it on every push.

## Security model

- **Fixed actions.** Each subcommand does one thing. There is no way to pass a command.
- **Checked input.** Domains, paths, versions, sockets and configs are checked against strict patterns. Paths must stay inside the allowed home folders, also after resolving links.
- **One user per site.** Each site runs as its own Linux user, listed in a root-owned registry. The helper acts as a site user only after the site user check, and root writes nothing inside a site's home. The one exception, `releases-own`, only hands the site's releases back to the site user.
- **Called through sudo.** The helper refuses to run unless `SUDO_USER` is an allowed user. The one exception is `first-boot`, which runs only as root itself (user id 0, no `SUDO_USER`) and only before a good run here.
- **Fixed environment.** The first line is `#!/bin/bash`, never a `bash` found on `PATH`. `PATH`, `TMPDIR`, `HOME` (`/root`), the locale (`LC_ALL=C`) and the umask are set by the helper, not taken from the caller. `curl` reads no curlrc.
- **Signed releases.** Every release is signed with minisign. The helper only installs a release signed with the key built into it.
- **Signed recipes.** `recipe-run` runs only steps from a recipes release signed with the recipes key built into the helper, each file checked against the signed manifest. The values come from a root-owned file on the server, never from the caller.
- **The signing key is offline.** It never touches GitHub or eeploi.com. A hacked eeploi.com or GitHub account still cannot ship a helper your server accepts.

## Decisions

[DECISIONS.md](DECISIONS.md) records what was chosen on purpose, and the risks and limits accepted with it, each as `D-n`. A line that a decision shapes says so in a comment (`# D-13: …`). Audits read it first: a finding against an entry is reported as "challenges D-n".

## Contributing

Thank you for considering a contribution. The [contribution guide](.github/CONTRIBUTING.md) says how.

## Security Vulnerabilities

Please report a security problem privately, as the [security policy](.github/SECURITY.md) describes, never in a public issue.

## License

eeploi-helper is open-sourced software licensed under the [MIT license](LICENSE.md).
