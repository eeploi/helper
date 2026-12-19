# Dry run

`EEPLOI_HELPER_DRY_RUN=1` checks every argument and prints what the helper would run or write. It changes nothing. sudo drops the variable, so it is for tests only.

```bash
EEPLOI_HELPER_DRY_RUN=1 EEPLOI_HELPER_UID=0 SUDO_USER=eeploi bash eeploi-helper php-fpm-reload 8.4
```

In dry-run mode only, `EEPLOI_HELPER_ETC` and `EEPLOI_HELPER_NGINX_CONF` point to test copies of `/etc/eeploi` and `nginx.conf`, and `EEPLOI_HELPER_DB_STATE` to a file with what `db-create`'s checks would find (`key=count` lines). A dry run of `db-create` prints the SQL with `<password>` in place of the password. `EEPLOI_HELPER_VHOST` points to a vhost for `vhost-set-root`, which then prints the vhost it would write, and for the include and log check of `vhost-set-socket`. Their includes count from the folder of `EEPLOI_HELPER_NGINX_CONF`, and `EEPLOI_HELPER_NGINX_LOGS` points to a test copy of `/var/log/nginx`.

`EEPLOI_HELPER_SYSTEM` points to a file with what the site-user checks would find on the server: `passwd <getent passwd line>`, `group <getent group line>`, `id <user>:<id -G output>`, `path <path that exists>`, `active <running unit>` and `description <unit> <text>` (what `systemctl show` gives as its description, for `server-reboot`). Without it, none of them exist. A dry run prints every file it would write, the registry included.

For `recipe-run`: `EEPLOI_HELPER_OS_RELEASE` points to a test `os-release`, `EEPLOI_HELPER_RECIPES_STATE` to a test state folder, `EEPLOI_HELPER_RECIPES_DOWNLOAD` to a folder with the release's files (copied in place of the download, then checked as usual), `EEPLOI_HELPER_RECIPES_RESULTS` to a file of `fail <path>` lines for the steps and checks that fail (and a `locked` line when another run holds the lock), and `EEPLOI_HELPER_MINISIGN` to a `minisign` outside `PATH`, and `EEPLOI_HELPER_NOW` sets the time written in the state. A dry run never runs a step or check: it prints each script.

For `server-report` and `server-usage`: `EEPLOI_HELPER_REPORT` points to a folder with what the system would show: `kernel` (`uname -r`), `uptime` (`/proc/uptime`), `failed` (`systemctl --failed`), `ss` (`ss -tlnpH`), `df` (`df`'s output) and `meminfo` (`/proc/meminfo`); a file that is not there reads as unknown. Unlike `recipe-run`'s, a dry run of `server-report` runs the kept checks and probes in the test state folder, so the tests see what the report makes of their output.

`EEPLOI_HELPER_UID` stands in for the user id the helper checks, since the tests never run as root: a call that isn't `--version` or `--help` is refused unless it is `0`. For `first-boot`: as for `recipe-run`.

For `server-reboot`: `EEPLOI_HELPER_REBOOT_STATE` points to a test file with the last reboot's time, and `EEPLOI_HELPER_NOW` sets the time now.
