# Redis per site

Every site can have a Redis of its own, running as the site user. It listens on no TCP port, only on a socket in the site's home. The unit and config stay root-owned, so the site can't change them.

| File | Owner | Holds |
|---|---|---|
| `/etc/systemd/system/eeploi-redis@.service` | root | One template for every site: `redis-server` with the site's config, as `User=%i` and `Group=%i`. Only Unix sockets (`RestrictAddressFamilies=AF_UNIX`), no swap (`MemorySwapMax=0`), only `.redis` writable (`ProtectSystem=strict`), and the kernel, cgroups, clock, devices and hostname out of reach (`Protect*`, `PrivateDevices`, `PrivateTmp`, `NoNewPrivileges`). Starts before Supervisor and stops after it (`Before=supervisor.service`, ordering only: D-50 in `DECISIONS.md`) |
| `/etc/systemd/system/eeploi-redis@<user>.service.d/memory.conf` | root | `MemoryMax`: the size plus 36 MB for Redis itself and its rewrite child |
| `/etc/eeploi/redis/<user>.conf` | root | `port 0`, `unixsocket /srv/eeploi/<user>/.redis/redis.sock` with `unixsocketperm 600`, `dir /srv/eeploi/<user>/.redis`, `appendonly yes`, `maxmemory <mb>mb`, `maxmemory-policy noeviction`, `enable-module-command no` and `enable-debug-command no` (both need Redis 7) |
| `/srv/eeploi/<user>/.redis` | the site user | The socket and the data, mode `700` |

- **`redis-create <user> [<mb>]`:** `<mb>` is a whole number from 32 to 1024, 128 by default (`maxmemory 128mb`, `MemoryMax=164M`). Writes the template (when missing or different), the config and the drop-in, then `systemctl daemon-reload`. The site user makes its own `.redis` folder. It starts nothing. Called again, it rewrites the config and the drop-in, for example with a new size; a running Redis then restarts, and when that fails, the old template, config and drop-in come back. The registry changes only after a good restart, or when Redis wasn't running.
- **`redis-start <user>`:** refused before `redis-create`, and when `redis-server` is not installed. The helper never installs Redis.
- **`redis-stop <user>`:** the data stays in the home, so it is there again after `redis-start`.

| Subcommand | Does |
|---|---|
| `redis-create <user> [<mb>]` | Prepares the site's own Redis, stopped. Deploy user only |
| `redis-start <user>` | Starts the site's Redis and keeps it on after a reboot (`systemctl enable --now`). Deploy user only |
| `redis-stop <user>` | Stops it and keeps it off (`systemctl disable --now`). Its data stays. Deploy user only |
