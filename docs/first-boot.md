# First boot

A new server is built at its first boot from a signed recipes release. Its user data runs, as root:

```bash
eeploi-helper first-boot 0.13.0 hetzner
```

1. Refuses a call through sudo, from any user, and a caller that is not root (exit `64`). Every other subcommand stays for the deploy user only.
2. Refuses a server where a good run already happened: once `/var/lib/eeploi/recipes/state` is there (also a link), checked under `recipe-run`'s lock, `first-boot` never runs again. Then only `recipe-run` updates the server.
3. Checks, downloads and verifies as `recipe-run` does (steps 1 to 5 of [Recipes](recipes.md)), and refuses what it refuses. The manifest must also list `first-boot/start.sh` as a file.
4. Runs every step in manifest order, whatever its marker (`first-boot`, `always` or `window`), each as `stack/start.sh`, `stack/values.sh`, `first-boot/start.sh` and the step under `set -euo pipefail`, with the same values filled in. The placeholder check covers every file it runs. A failed step stops the steps after it; the helper reports nothing itself.
5. Then every check, the state and the kept set, as `recipe-run`. The state lists the `always` steps only, so a later `recipe-run` of the same release finds them unchanged.

It reads none of the first boot's own values: the steps read them. The output, the system log and the exit codes are those of `recipe-run`, with `first-boot` in place of `recipe-run` and `root` as the caller. As with `recipe-run`, a failed step leaves no state, and a failed check alone leaves one; `first-boot` exits `1` either way, and eeploi builds such a server again.

The recipes' first-boot failure report reads this output, so it is a contract, pinned by the tests' "first-boot: the output contract" cases:

- On stdout, in order: `first-boot <version> <provider> <os>`, then a `step ran|same|failed|skipped <path>` line per step, a `check ok|failed <path>` line per check, and `result ok|failed`.
- Each step runs as `stack/start.sh`, `stack/values.sh`, `first-boot/start.sh`, `set -euo pipefail` and the step, in that order. Every step runs, whatever its marker.
- Exit `0` means `result ok`, and `1` means a step or check failed. `64` means it was refused before any step ran, with no result line.
