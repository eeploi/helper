# Workers and cron

| Subcommand | Does |
|---|---|
| `supervisor-write <program> <user> <directory> <processes>` | Writes a Supervisor program `eeploi-<domain>-<name>` with the one-line command from stdin. `<name>` is `a-z`, `0-9` and `-`, so no dot; a name that also fits another listed domain is refused. Runs as the site user, in a folder under `/srv/eeploi/<user>/<domain>/`, 1 to 32 processes. The log goes to `/var/log/supervisor/eeploi/<user>/`, a folder owned by root with group `<user>` (`750`), so a site reads only its own worker logs. A `%` in the command is refused. A stop, and the kill after `stopwaitsecs=3600`, reach the worker's whole process group (`stopasgroup`, `killasgroup`: D-51 in `DECISIONS.md`); a config written before changes only when it is written again |
| `supervisor-remove <program>` | Removes a Supervisor program `eeploi-*` |
| `supervisor-remove-site <domain>` | Removes the Supervisor programs the site's registry lists, and their `.paused` copies |
| `supervisor-pause <config>` | Renames a Supervisor config to `.paused` |
| `supervisor-resume <config>` | Renames it back |
| `supervisor-update` | `supervisorctl reread` and `update` |
| `cron-write <user>` | Writes one line to `/etc/cron.d/eeploi-<user>`: `* * * * * <user> php[<version>] /srv/eeploi/<user>/<domain>/current/artisan schedule:run > /dev/null 2>&1`. Nothing else is allowed |
| `cron-remove <user>` | Removes that cron file |
