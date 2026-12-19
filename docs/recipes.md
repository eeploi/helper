# Recipes

A server eeploi creates is built at its first boot by the steps of an [eeploi recipes](https://github.com/eeploi/recipes) release. `recipe-run` updates that server to a newer release:

```bash
sudo eeploi-helper recipe-run 0.4.0 hetzner
```

1. Checks the version (`x.y.z`) and the provider (`a-z`, `0-9` and `-`), reads `/etc/eeploi/recipes.conf` (see [Settings on the server](settings.md)), refuses a provider that differs from its `PROVIDER`, and reads this server's OS from `/etc/os-release` (`ID` and `VERSION_ID`, read line by line, never run), such as `ubuntu-26.04`.
2. Refuses a release older than the last one that ran well here. The same release may run again.
3. Downloads the release's manifest for that provider and OS, `recipes-<version>-<provider>-<os>.manifest`, and its `.minisig` from GitHub, and checks the signature with the recipes key built into the helper (`RECIPES_PUBKEY`, a key of its own, apart from the helper's). Only a prehashed signature is accepted, a legacy one is refused. A bad signature stops it: nothing else is downloaded, nothing runs.
4. Reads the manifest line by line: `format 1`, the `release` asked for, the `target` `<provider> <os>` of this server, a `min-helper` no newer than this helper, then a `step` line per step in run order (its SHA-256, its marker `first-boot`, `always` or `window`, and its path) and a `file` line per other file. A path that is absolute, has an empty part or a part that starts with `.` or `-` (so no `.` or `..`), or appears twice is refused.
5. Downloads the package `recipes-<version>.tar.gz` (4 MB at most, 8 MB unzipped, at most 200 files in the manifest). A package with a link or any other file that is not a plain file or folder is refused. Reads every file the manifest lists out of it, one by one, into a folder of its own; the package is never unpacked as it is. Each file must match its SHA-256, so a changed or a missing file is refused before anything runs. The files a run uses may hold no placeholder but `{user}`, `{port}`, `{php}`, `{version}` and `{name}`, and those never in bash's own braces (`${user}`).
6. Runs the `always` steps in order, each as `stack/start.sh`, `stack/values.sh` and the step under `set -euo pipefail`, with the values from `recipes.conf` and the OS filled in: a step that is new or changed since the last good run here, and an unchanged one whose check fails now. `first-boot` and `window` steps never run. A failed step stops the steps after it.
7. Runs every check of the release, each on its own after the values, under `set -euo pipefail`. Checks only read.
8. After every step went well, writes `/var/lib/eeploi/recipes/state` (root-owned): when the first good run here was (`first`, never written for a server whose state is from before 1.2.0), when this one ran (`ran`, UTC), the release and the SHA-256 of each step. Then keeps the release's checks, probes and `stack/values.sh` for [the server report](server-report.md) in `/var/lib/eeploi/recipes/kept` (root-owned, swapped in whole; the same or a newer release replaces them, never an older one).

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
