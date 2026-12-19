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

Anyone can run `eeploi-helper --version` and `eeploi-helper --help`, without sudo: they read nothing and change nothing.

## Documentation

- [Subcommands](SUBCOMMANDS.md): each one with its arguments and what it does, as `--help` gives them
- [Calling the helper](docs/calling.md)
- [nginx, vhosts and certificates](docs/vhosts.md)
- [PHP-FPM](docs/php.md)
- [Site users](docs/site-users.md)
- [Redis per site](docs/redis.md)
- [Workers and cron](docs/workers.md)
- [Take-over](docs/take-over.md)
- [Settings on the server](docs/settings.md)
- [Databases](docs/databases.md)
- [Self-update](docs/self-update.md)
- [Recipes](docs/recipes.md)
- [First boot](docs/first-boot.md)
- [Server report](docs/server-report.md)
- [Server usage](docs/server-usage.md)
- [Reboot](docs/reboot.md)
- [Dry run](docs/dry-run.md)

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

## Tests

```bash
bash tests/run.sh
```

Plain bash and `minisign`: the `recipe-run` cases sign test releases with a key pair made for the run. Runs `bash -n`, `shellcheck` when installed, `tests/decisions.sh` (see [Decisions](#decisions)) and the dry-run cases. CI runs it on every push.

## Security model

- **Fixed actions.** Each subcommand does one thing. There is no way to pass a command.
- **Checked input.** Domains, paths, versions, sockets and configs are checked against strict patterns. Paths must stay inside the allowed home folders, also after resolving links.
- **One user per site.** Each site runs as its own Linux user, listed in a root-owned registry. The helper acts as a site user only after the site user check, and root writes nothing inside a site's home. The one exception, `releases-own`, only hands the site's releases back to the site user.
- **Called through sudo.** The helper refuses to run unless `SUDO_USER` is an allowed user. The one exception is `first-boot`, which runs only as root itself (user id 0, no `SUDO_USER`) and only before a good run here. `--version` and `--help` are no subcommands: they run for anyone, before every check, and read nothing.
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
