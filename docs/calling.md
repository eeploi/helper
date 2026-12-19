# Calling the helper

Run as `sudo eeploi-helper <subcommand> [arguments]`. Only a certificate, a worker command, cron lines, a database password and the script for `run-as` come on stdin, and each is checked. Files a root service reads (vhosts, PHP-FPM pools, Supervisor configs, cron files, Redis units and configs) are built by the helper from checked arguments, never taken from the caller. Logs those services open as root go to `/var/log`, never to a folder the caller can write. [SUBCOMMANDS.md](../SUBCOMMANDS.md) lists every subcommand, from `eeploi-helper --help`.

Every site runs as its own Linux user, a site user, with its home in `/srv/eeploi/<user>`. See [Site users](site-users.md). `<user>` in `--help` and in these pages is always a site user.

Allowed home folders: `/home/ploi`, `/home/forge`, `/home/eeploi`, the deploy user's, and `/srv/eeploi/<user>` of a site user.

Only the deploy user may call the helper, through sudo. `ploi`, `forge` and every other user are refused, for every subcommand. Since 1.0.2; before, `ploi` and `forge` could call the subcommands that take no site user. A caller that isn't root is told so before anything is read (since 1.7.0). `--version` and `--help` are no subcommands: they run for anyone.
