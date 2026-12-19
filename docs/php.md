# PHP-FPM

| Subcommand | Does |
|---|---|
| `php-fpm-reload <version>` | Reloads PHP-FPM for that version, like `8.4` |
| `php-pool-write <version> <user>` | Writes the site's PHP-FPM pool (`/etc/php/<version>/fpm/pool.d/eeploi-<user>.conf`), runs as the site user, socket `/run/php/php<version>-fpm-<user>.sock` owned by the nginx user with mode `0600`, so only that user may open it, not its group. Session upload progress is locked off (`php_admin_flag[session.upload_progress.enabled] = off`), so the site's `.user.ini` or `ini_set()` can't turn it on. Also writes `conf.d/90-eeploi.ini` with `opcache.validate_permission = 1`. Tests the config with `php-fpm<version> -t` before the reload; on failure the old files come back. One pool per site: when the registry lists the site's pool for another PHP version, that pool goes once the new one passes its test, the old version is tested and reloaded too, and on a failed test both pools come back. Pools of other panels are never touched |
