# nginx, vhosts and certificates

Paths must be inside an allowed home folder: see [Calling the helper](calling.md).

| Subcommand | Does |
|---|---|
| `nginx-test` | `nginx -t` |
| `nginx-reload` | Reloads nginx |
| `vhost-write <domain> <user> <php-version>` | Writes eeploi's vhost for the domain of that site user: HTTPS only, root `/srv/eeploi/<user>/<domain>/current/public`, certificate `/etc/nginx/ssl/<domain>.crt`, logs in `/var/log/nginx`, PHP through the site's own socket for `index.php` only: every other address ending in `.php` answers 404 (D-49 in `DECISIONS.md`). A vhost written before changes only when it is written again. nginx follows a link in the site only when the link and its target have the same owner (`disable_symlinks if_not_owner from=/srv/eeploi/<user>`) |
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
