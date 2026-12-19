# Settings on the server

Two optional files, both owned by root and not writable by anyone else. The helper refuses to run when they are not.

| File | Does |
|---|---|
| `/etc/eeploi/helper.conf` | `DEPLOY_USER=<user>`, when the deploy user is not `eeploi`. Only that line and comments are allowed. The file is read, never run |
| `/etc/eeploi/new-server` | Marker written when eeploi created the server. Without it, `firewall-close-22` refuses. On a server you bring yourself, eeploi never touches the SSH port or the firewall |
| `/etc/eeploi/recipes.conf` | The values the recipes use, written at the first boot: `DEPLOY_USER=<user>` (the same as the helper's), `SSH_PORT=<port>` (`22`, or `10000` to `32767`), `PHP=<version>` (`N.N`) and `PROVIDER=<name>` (the server's provider, `a-z`, `0-9` and `-`), each once, and comments. Read line by line, never run. Without it, `recipe-run` refuses |

The helper writes two folders there itself: `/etc/eeploi/sites` (the registry, see [Site users](site-users.md)) and `/etc/eeploi/redis`. The same rules apply to them.

The nginx user is read from the `user` line in `/etc/nginx/nginx.conf`. Without one it is `www-data`. A line the helper cannot read, two `user` lines or `root` are refused.
