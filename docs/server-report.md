# Server report

```bash
sudo eeploi-helper server-report
```

One call shows how a server eeploi built is set up, as JSON. It takes no argument (`--json` is gone since 1.4.0: the output is always JSON). Errors and the `usage:` line are plain text on stderr. It reads only: it writes nothing (but a work folder in `/tmp`, removed on exit), restarts nothing and downloads nothing. It waits while a `recipe-run` runs.

1. **What eeploi did:** the helper's version; the recipes release of the last good `recipe-run`, when it ran and when the first good one was (`not-recorded` for a state from before 1.2.0); the steps it ran, with their marker; the OS (`ID` and `VERSION_ID` from `/etc/os-release`), kernel and uptime; the values from `/etc/eeploi/recipes.conf`, the provider among them.
2. **Is it right:** every check `recipe-run` kept, run as `recipe-run` runs it, `ok` or `failed`, with what it printed as notes.
3. **How it is set up now:** the failed units (`systemctl --failed`, names only), the listening TCP ports with their process names (`ss -tlnpH`, never an address or a process id), then every kept probe of the recipes (eeploi/recipes `PROBES.md`), in manifest order, under its name: `ok` with its lines, `failed` ("probe failed": it exited non-zero, and shows no lines) or `not-installed` (no lines: its software isn't there). A probe runs as `bash <probe>` as root, from `/`, with only `PATH=/usr/sbin:/usr/bin:/sbin:/bin HOME=/root LC_ALL=C TMPDIR=/tmp`. Only its lines that match `^[a-z][a-z0-9_-]* [[:print:]]*[^[:space:]]$` are shown, the others counted; its stderr never.

A check or probe is stopped after 60 seconds and fails past 64 KB of output. Before anything runs, every folder and file of the kept set must be root-owned and not writable by others, and every file must match the SHA-256 in the set's list.

Each part has a `state`: the checks and probes `ran`, `none` or `not-run`; each check `ok` or `failed`; each probe `ok`, `failed` or `not-installed`; the values `ok`, `none` or `unreadable`; failed units and ports `ok` or `unknown`. The checks, for example:

```json
"checks":{"state":"ran","reason":"","release":"0.4.0","target":"hetzner ubuntu-26.04","results":[
  {"state":"ok","path":"stack/04-ssh.check.sh","notes":[]},
  {"state":"failed","path":"first-boot/00-lock-root.check.sh","notes":["root has a password (set after the first boot)"]}]}
```

- A server without `recipe-run` state shows `"setup":"not-eeploi"`, what eeploi did and the base: no checks and no probes.
- A server whose last good `recipe-run` was before 1.2.0 has no kept set yet: "none kept".
- A kept set that fails its checks, is of another release than the last good run, was kept for another OS than `os-release` names, or for another provider than `recipes.conf` names: what eeploi did and the base, and the checks and probes are `not-run`, with the reason. Exit `1`.
- A `recipes.conf` that can't be used: the same for the checks only; the probes take no values and still run, and their provider can't be checked.

Exit `0`: the report is whole, whether the checks pass or not. `1`: the checks or probes could not run. `64`: refused (an argument, a state or lock it can't trust, a `recipe-run` that keeps running).
