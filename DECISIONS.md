# Decisions

Choices made on purpose, and the risks and limits accepted with them, so an audit can tell a choice from a mistake.

## For reviewers and audits

- Read this file first.
- A finding against an entry here is not a bug. Report it as "challenges D-n", with an argument the entry doesn't already answer.
- A rejected audit finding becomes a new entry, so the next audit doesn't raise it again.
- Anything that could be a vulnerability, an entry here included, goes through the [security policy](.github/SECURITY.md), not a public issue.

## How entries work

- One entry per decision, numbered `D-1`, `D-2` and so on. A number is never reused or renumbered.
- **Kind** is `decision`, `accepted risk` or `known limit`.
- **Accepted**, when present, names what a decision costs.
- **Decided** gives the date and the issue or pull request in this repo.
- **Where** names the files the entry shapes, if any. The line it shapes carries a comment `# D-n: …`. `tests/decisions.sh`, which `tests/run.sh` runs, fails on a `D-n` comment without an entry here or in a file its **Where** doesn't name, on a file in **Where** without its comment, and on a heading or **Where** line out of place, out of order or malformed. **Where** names files in backticks, never Markdown.
- A changed decision is a new entry. The old one stays, with **Replaced by** `D-n`.
- No private details: no server names, addresses or business reasons. Only what explains the code.

## D-1: Fixed subcommands, no free arguments

- **Kind:** decision
- **Decided:** 2026-11-08, 1.0.0
- **What:** the helper has a fixed list of subcommands. Each checks every argument against a strict pattern and does one fixed thing. No subcommand takes a command, a path to run or a config file to install as root. Files a root service reads (vhosts, pools, Supervisor and cron files, Redis units and configs) are built by the helper from checked arguments. Only a certificate, a worker command, a cron line, a database password and the script for `run-as` come on stdin, each checked; the worker command and the script run as a site user, never as root.
- **Why:** every line that runs as root can be read in this repo. The caller is held to what eeploi needs, and anything else is refused.
- **Where:** `eeploi-helper`

## D-2: Only the deploy user, through one sudo rule

- **Kind:** decision
- **Decided:** 2026-11-15, PR #14
- **What:** the helper runs only through sudo, with `SUDO_USER` the deploy user (`eeploi`, or `DEPLOY_USER` in `/etc/eeploi/helper.conf`, never `root`). The sudo rule names the helper's path and nothing else. Other users, the panels' users among them, are refused for every subcommand. One exception since 1.6.0: `first-boot`, for root itself (D-47). Since 1.7.0 `--version` and `--help`, which are no subcommands, run for anyone before this check (D-48).
- **Why:** one caller, one rule. Before 1.0.2 the panels' users could call the subcommands that take no site user; nothing eeploi does needs that.
- **Where:** `eeploi-helper`

## D-3: A fixed environment

- **Kind:** decision
- **Decided:** 2026-11-10, PR #4; 2026-11-17, PR #16
- **What:** the first line is `#!/bin/bash`. The helper sets `PATH`, `HOME` (`/root`), `TMPDIR`, `LC_ALL=C` and the umask itself, and `curl` runs with `-q`, so it reads no curlrc.
- **Why:** nothing the caller sets in its environment or home changes what root runs.
- **Where:** `eeploi-helper`

## D-4: Root reads and runs only files root alone can change

- **Kind:** decision
- **Decided:** 2026-11-17, PR #16
- **What:** a file the helper reads (its config, the site registry, `recipes.conf`, the recipes state, the new-server marker) must be a root-owned file, no link, not writable by group or others, in a folder that is the same. Otherwise the call is refused. `/etc/os-release` is a link on Ubuntu: the helper follows it, and the file it points to must pass the same check.
- **Why:** a file another user can change would let that user steer root.
- **Where:** `eeploi-helper`

## D-5: Files are parsed line by line, never sourced

- **Kind:** decision
- **Decided:** 2026-11-08, 1.0.0; PR #14, PR #19
- **What:** `helper.conf`, the registry, `recipes.conf`, `os-release` and the recipes state are read one line at a time, and nothing in them is run. Each line must match a known form, and a value that may be set once is refused when set twice. In `os-release` only the `ID` and `VERSION_ID` lines are read; the others are skipped.
- **Why:** a sourced file runs as root whatever it holds. A parsed one gives only the values it may give.
- **Where:** `eeploi-helper`

## D-6: What a vhost makes nginx read stays in /etc/nginx, root's alone

- **Kind:** decision
- **Decided:** 2026-11-17, PR #16, PR #17
- **What:** before `vhost-set-root` and `vhost-set-socket` change a vhost, every `include` in it, and in what it includes, and every file an `ssl_` or `auth_` directive names, must be in `/etc/nginx`, and that file and every folder up to there root-owned and not writable by group or others. The directives are matched by pattern, so one nginx adds later counts too. There is no exception for certbot's `/etc/letsencrypt`: eeploi uses its own certificates, in `/etc/nginx/ssl`.
- **Why:** nginx's root process reads these files. One a site user controls can make `nginx -t` fail, and with it every site's reload.
- **Accepted:** a site whose certificate is outside `/etc/nginx` is refused until its certificate moves to `/etc/nginx/ssl` (`ssl-write`, `vhost-set-cert`), so a take-over does that first. A site with basic auth outside `/etc/nginx` is refused.
- **Where:** `eeploi-helper`

## D-7: nginx's log folder stays root's alone

- **Kind:** decision
- **Decided:** 2026-11-17, PR #17
- **What:** every `access_log` and `error_log` in a vhost must be in `/var/log/nginx`, no link, and that folder root-owned and not writable by group or others. A folder owned by nginx's user is refused, also when nobody else can write to it.
- **Why:** the folder's owner can swap a log for a link, and nginx's root process writes where it points on the next reload (CVE-2016-1247). Debian and Ubuntu give the folder to root since that fix.
- **Where:** `eeploi-helper`

## D-8: No temp or cache paths, or script modules, in a vhost

- **Kind:** decision
- **Decided:** 2026-11-17, PR #17
- **What:** a vhost, or a file it includes, with any `*_temp_path` or `*_cache_path`, or with an njs, Perl, XSLT, GeoIP or Lua directive, is refused.
- **Why:** nginx's root process makes the temp and cache folders and gives them to nginx's user, also a folder that is already there, so the root-owned rule can't hold for them. It loads the modules' code and data as root. eeploi needs none of them.
- **Accepted:** a site with a FastCGI cache path in its vhost can't be taken over until that line goes.
- **Where:** `eeploi-helper`

## D-9: A vhost line the check could read otherwise than nginx is refused

- **Kind:** known limit
- **Decided:** 2026-11-17, PR #16, PR #17
- **What:** the vhost check doesn't parse quotes. A line with a quote and a `#`, an open quote, or a `#` inside a word is refused, and so, when `vhost-set-root` places `disable_symlinks`, is a line with a quote and a `{` or `}`. A path in one pair of quotes, with no other quote, is read without them.
- **Why:** a full nginx parser in bash is more code that runs as root. Refusing what it can't read keeps the check from passing a line nginx reads another way. Vhosts eeploi writes or takes over don't need such lines.
- **Where:** `eeploi-helper`

## D-10: releases-own walks once and leaves hard links alone

- **Kind:** decision
- **Decided:** 2026-11-17, PR #17
- **What:** `releases-own` runs one `find -depth … -execdir chown -h` from inside the site's folder, and only with `fs.protected_hardlinks` on. It hands back only folders and single-link files that root or the deploy user owns. A link is changed itself, never followed.
- **Why:** root never follows a path the site user could swap while the walk runs.
- **Accepted:** a few seconds per deploy, with one `chown` per folder that has files to hand back. A hard-linked file in a release stays with root or the deploy user.
- **Where:** `eeploi-helper`

## D-11: Every call goes to the system log, never stdin

- **Kind:** decision
- **Decided:** 2026-11-10, PR #1
- **What:** each call but `version` logs the caller, the subcommand and its arguments. Since 1.7.0 `--version` and `--help` don't log either (D-48). What comes on stdin (a certificate, a command, a password, a script) is never logged.
- **Why:** a record of what root did, without secrets in it. The arguments are checked and hold none.
- **Where:** `eeploi-helper`

## D-12: The dry run is switched on from the environment

- **Kind:** accepted risk
- **Decided:** 2026-11-08, 1.0.0
- **What:** `EEPLOI_HELPER_DRY_RUN` and the test overrides (`EEPLOI_HELPER_ETC` and the others) are read from the environment. The overrides count only in a dry run.
- **Why:** the tests run the real file, not a copy made for them. sudo's default `env_reset` drops these variables, and the sudo rule for the helper keeps that default. `first-boot` is called by root without sudo, so there the environment is root's own (D-47).
- **Where:** `eeploi-helper`

## D-13: Prehashed signatures only

- **Kind:** decision
- **Decided:** 2026-11-21, PR #22
- **What:** `self-update`, `recipe-run` and `bin/release` check signatures with `minisign -V -H`, so only a prehashed signature (`ED`, minisign's default) is accepted. A legacy one (`Ed`) is refused.
- **Why:** one signature format on every server and in every check. The recipes repo applies the same rule.
- **Where:** `eeploi-helper`, `bin/release`

## D-14: Releases are signed in the maintainer's own terminal

- **Kind:** decision
- **Decided:** 2026-11-10, PR #5; 2026-11-20, PR #18
- **What:** `bin/release` signs only in an interactive terminal, where the maintainer types the key's password. CI and scripts never sign. The secret key stays offline, never on GitHub or a server.
- **Why:** a hacked server or GitHub account still can't ship a helper a server accepts. Each release needs a person.
- **Where:** `bin/release`

## D-15: A version tag can move while eeploi is in development

- **Kind:** decision
- **Decided:** 2026-11-10, PR #5
- **What:** when the same version is released again, `bin/release` says so and moves the `v<version>` tag to the checked commit, then replaces the release files.
- **Why:** while eeploi is in development, a release can be signed again with a fix and keep its version. The signature and the SHA-256 that callers pin follow the file, not the tag.
- **Accepted:** a version number alone doesn't name one file; the signature or SHA-256 does.
- **Replaced by:** D-26

## D-16: self-update installs only a newer version

- **Kind:** decision
- **Decided:** 2026-11-10, PR #4
- **What:** `self-update` refuses the installed version and any older one, compared by number (`1.0.10` is newer than `1.0.9`).
- **Why:** an older release may have a bug a newer one fixed, and going back would bring it again.
- **Accepted:** the same version again is installed by hand, as in the README's Install by hand.
- **Where:** `eeploi-helper`

## D-17: The recipes key is its own

- **Kind:** decision
- **Decided:** 2026-11-20, PR #19
- **What:** recipes releases are checked with `RECIPES_PUBKEY`, built into the helper and apart from the helper's own release key (`PUBKEY`). Neither key verifies the other's releases.
- **Why:** a key that signs one thing can't be used for the other. The recipes can change on their own schedule without touching the helper's key.
- **Where:** `eeploi-helper`

## D-18: recipe-run checks the signature first and caps every size

- **Kind:** decision
- **Decided:** 2026-11-20, PR #19; 2026-11-21, #20 (PR #21)
- **What:** `recipe-run` downloads the manifest and its `.minisig` first, and nothing else is downloaded or read before the signature checks out. The package is never unpacked as it is: each file the manifest lists is read out of it on its own and must match its SHA-256. Sizes are capped: the manifest 64 KB, the signature 4 KB, the package 4 MB, 8 MB unzipped, 200 files, each file 1 MB while it is read.
- **Why:** nothing unsigned is parsed as root, a release can't fill the disk, and only the files the signed manifest lists are read.
- **Where:** `eeploi-helper`

## D-19: recipe-run refuses an older release

- **Kind:** decision
- **Decided:** 2026-11-20, PR #19
- **What:** a recipes release older than the last one that ran well on the server is refused. The same release may run again.
- **Why:** an older signed release may undo a fix. Running the same one again puts a server back that drifted.
- **Where:** `eeploi-helper`

## D-20: recipe-run takes its values from the server

- **Kind:** decision
- **Decided:** 2026-11-20, PR #19
- **What:** the values the steps use come from the root-owned `/etc/eeploi/recipes.conf` (`DEPLOY_USER`, `SSH_PORT`, `PHP`) and `os-release`, never from the caller, which names only the release and the provider. The files that run may hold no placeholder but `{user}`, `{port}`, `{php}`, `{version}` and `{name}`, and those never in bash's own braces.
- **Why:** a caller can't make a signed step run with another user, port or PHP than the server's own.
- **Where:** `eeploi-helper`

## D-21: Paths and provider names follow the recipes repo's rule

- **Kind:** decision
- **Decided:** 2026-11-20, PR #19
- **What:** a path in a recipes release is relative, each part `[A-Za-z0-9_][A-Za-z0-9._-]*`, so no empty part and no part that starts with `.` or `-`. A provider is `a-z`, `0-9` and inner `-`, at most 32. The recipes repo builds its releases by these same rules, and its CI fails when its provider rule differs from the helper's.
- **Why:** a release the recipes repo builds is never one the helper refuses, and a path can't leave the work folder.
- **Where:** `eeploi-helper`

## D-22: recipe-run refuses a server without recipes.conf

- **Kind:** known limit
- **Decided:** 2026-11-20, PR #19
- **What:** a server built before the recipes wrote `/etc/eeploi/recipes.conf`, or one eeploi took over, has no such file, and `recipe-run` refuses it.
- **Why:** without the server's own values no step can run safely, and the helper doesn't guess them.
- **Where:** `eeploi-helper`

## D-23: firewall-close-22 only on a server eeploi created

- **Kind:** decision
- **Decided:** 2026-11-08, 1.0.0
- **What:** `firewall-close-22` runs only when `/etc/eeploi/new-server` is there and root-owned. eeploi writes that marker when it creates the server.
- **Why:** on a server someone brings themselves, eeploi never touches the SSH port or the firewall.
- **Where:** `eeploi-helper`

## D-24: One Linux user per site, named with an _, in no other group

- **Kind:** decision
- **Decided:** 2026-11-15, PR #14
- **What:** a site user has a name with an `_` after its first letter, is listed in a root-owned registry, has uid 1000 or higher and home `/srv/eeploi/<user>`, and is in no group but its own. The system's users, the panels', the deploy user, the nginx user and the standard groups that grant root or close to it are refused as names, whether or not that group exists yet.
- **Why:** no standard user or group of the system or a package has such a name, and a package installed later keeps a group that is already there. A site user later added to another group is refused, so a site never gains rights through the helper.
- **Where:** `eeploi-helper`

## D-25: Database logins are never switched

- **Kind:** decision
- **Decided:** 2026-11-10, #3 (PR #2); 2026-11-13, #7 (PR #8); 2026-11-15, PR #14
- **What:** `db-create … socket` is only for a site user. A user that exists keeps its way in: socket login is never switched to a password or back. A user that exists keeps its password and never gets a `127.0.0.1` user; only a new password user gets one.
- **Why:** socket login trusts every process of that Linux user, so only a user that runs one site gets it. The password on stdin could be anyone's, so it never opens a way in to a user that is already there.
- **Accepted:** a password user from 1.0.0 stays on `localhost` only.
- **Where:** `eeploi-helper`

## D-26: Version tags and releases never change

- **Kind:** decision
- **Decided:** 2026-11-17, in the repository's settings
- **What:** a `v*` tag can't be moved or deleted (a ruleset on `refs/tags/v*`), and releases are immutable: once published, a release's files can't be replaced. A fix ships as a new version.
- **Why:** a version names one file for good, so what a server or a caller pins can't change under it.
- **Accepted:** a version is released once. `bin/release` stops at its checks when the `v<version>` tag or a published release of that version already exists (#29). It makes the release as a draft with no tag, checks the draft's files and signature, and only then publishes it, which makes the tag (#31). A run that stops before publishing leaves only a draft, which can be deleted, and the version stays free. A run that stops after publishing has released the version.
- **Where:** `bin/release`

## D-27: recipe-run keeps the checks and probes of the last good run

- **Kind:** decision
- **Decided:** 2026-11-22, 1.2.0
- **What:** after every step of a run went well, `recipe-run` keeps the release's checks (`*.check.sh`), probes (`*.probe.sh`) and `stack/values.sh`, as verified against the signed manifest, in `/var/lib/eeploi/recipes/kept`, root-owned, with a `list` of the release, its provider and OS, and each file's SHA-256 in manifest order. The new set is built beside the old one and swapped in right after the state is written. A good run of the same or a newer release replaces it (the same release repairs a set the report can't use), never an older one. A run with a failed step keeps the set before it. A set that can't be written (a full disk, say) leaves the set before, says so on stderr, and doesn't stop the run. The report uses the set only when it is of the last good run's release and was kept for this server's OS (`os-release`); otherwise the checks and probes are `not-run`, with the reason.
- **Why:** `server-report` then runs what last ran here, with no download, so it works without a network, and never runs checks or probes meant for another release or OS.
- **Accepted:** a server where no `recipe-run` ran since 1.2.0 has no kept set, and its report shows no checks and no probes. The provider is not checked on the server, until `recipes.conf` names it: the server keeps no record of its own provider, and `recipe-run` takes it as an argument. Closed by D-46.
- **Where:** `eeploi-helper`

## D-28: server-report reads, and runs only what recipe-run kept

- **Kind:** decision
- **Decided:** 2026-11-22, 1.2.0
- **What:** `server-report [--json]` takes no other argument, writes nothing but a work folder in `/tmp` (removed on exit), restarts nothing and downloads nothing. It runs only the kept checks and probes: every folder and file of the set root-owned and not writable by others, every path by the manifest's rule, and every file's SHA-256 the one in the list. A set that fails any of this runs nothing: the report shows part 1 and the base, says the checks and probes were not run and why, and exits 1. Checks run as `recipe-run` runs them, probes as `bash <probe>` from `/` with `env -i`; each is stopped after 60 seconds and capped at 64 KB of output. It waits, with a shared lock, for a `recipe-run` that is running.
- **Why:** a report must never change the server it reports on, and root runs only signed files that root alone can change.
- **Accepted:** root can change the kept files, the state and the output. The report is for support, not proof.
- **Replaced by:** D-44

## D-29: The first good run's time is never guessed

- **Kind:** known limit
- **Decided:** 2026-11-22, 1.2.0
- **What:** since 1.2.0 the state holds when the first good `recipe-run` was (`first`) and when the last one ran (`ran`), in UTC. A state written before has neither: the next run writes `ran`, never `first`, and the report shows `not-recorded`. A server with no state shows `none`.
- **Why:** an earlier time can't be read back from anything on the server that only eeploi writes, and cloud-init or a file's time could be anyone's.
- **Where:** `eeploi-helper`

## D-30: A probe's lines by pattern only, never its stderr

- **Kind:** decision
- **Decided:** 2026-11-22, 1.2.0
- **What:** `server-report` shows a probe's stdout lines that match `^[a-z][a-z0-9_-]* [[:print:]]*[^[:space:]]$`, at most 500, and counts the rest as not shown. Its stderr is never read. A probe that exits non-zero or prints more than 64 KB shows `probe failed` and no lines; one with no output shows `not-installed`.
- **Why:** the probes keep secrets out by printing only their own keys (eeploi/recipes PROBES.md); the pattern is a second check, and an error message can quote a config line.
- **Where:** `eeploi-helper`

## D-31: Listening ports and failed units by name only

- **Kind:** decision
- **Decided:** 2026-11-22, 1.2.0
- **What:** the report's base shows each listening TCP port with the names of the processes on it (`ss -tlnpH`), never an address or a process id, and the failed units by name (`systemctl --failed`), never their description. A name outside a fixed set of characters is left out.
- **Why:** that is enough to see what runs, on any Linux with systemd, and shows nothing about who connects.
- **Where:** `eeploi-helper`

## D-32: Without recipes.conf the checks don't run

- **Kind:** known limit
- **Decided:** 2026-11-22, 1.2.0
- **What:** a check runs after `stack/values.sh` with the values from `/etc/eeploi/recipes.conf`, by `recipe-run`'s rules. Without that file, or with one those rules refuse, the report says the checks were not run and why, and exits 1. The probes, which take no values, still run. Without a readable `os-release` neither runs (D-27).
- **Why:** a check with values the helper guessed would report on another server than this one.
- **Where:** `eeploi-helper`

## D-33: server-report doesn't cover takeovers yet

- **Kind:** known limit
- **Decided:** 2026-11-22, 1.2.0
- **What:** a server without `recipe-run` state shows "not set up by eeploi", part 1 and the base: no checks, no probes, no install date. Nothing keeps checks and probes on a server eeploi didn't build.
- **Why:** the report is built for servers eeploi creates. The probes read any server, so a server set up another way can be added later without redoing this.
- **Where:** `eeploi-helper`

## D-34: The changelog has no dates

- **Kind:** decision
- **Decided:** 2026-11-22, #35
- **What:** `CHANGELOG.md` names each version with a heading `## <version>`, never a date or "unreleased". A release's date is GitHub's: the release and its tag. A pull request adds its line under `## Unreleased`, on top; the pull request that raises `VERSION` moves those lines under `## <VERSION>`. `bin/release` stops at its checks unless the first two headings are `## Unreleased` and `## <VERSION>` and nothing is under `## Unreleased`, and something is under `## <VERSION>`. `tests/run.sh` checks on every pull request that `## Unreleased` comes first and no heading has a date or "unreleased".
- **Why:** a date or "unreleased" written by hand drifted from the release twice (1.1.0, 1.2.0). GitHub records when a release was published, and the tag can't move (D-26).
- **Where:** `bin/release`

## D-35: Releases only go up

- **Kind:** decision
- **Decided:** 2026-11-22, #35
- **What:** `bin/release` stops at its checks unless `VERSION` is a version `self-update` installs (the helper's `SEMVER_RE`) and higher than every such `v<version>` tag on GitHub, by the helper's own `version_lt`. A tag only in the local clone doesn't count. The same version stays refused (D-26).
- **Why:** `self-update` only installs a newer version, so a fix for an older line would reach no server. As in eeploi/recipes.
- **Where:** `bin/release`

## D-36: The helper may reboot the server

- **Kind:** decision
- **Decided:** 2026-11-22, #36
- **What:** `server-reboot` reboots the server. Like every subcommand it is for the deploy user only, through the one sudo rule (D-2), takes no arguments (D-1) and writes one line to the system log (D-11).
- **Why:** a new server is rebooted once after its updates, before it is ready, and the server's owner must be able to reboot it without logging in.
- **Where:** `eeploi-helper`

## D-37: The reboot comes a few seconds after the answer

- **Kind:** decision
- **Decided:** 2026-11-22, #36
- **What:** `server-reboot` starts a transient systemd timer and service, `eeploi-reboot` (`systemd-run --on-active=5 --collect`, the timer gone once it fires), and returns at once. The service runs `systemctl reboot` about 5 seconds later.
- **Why:** the caller gets its answer before the connection drops, and a reboot that didn't happen leaves no unit behind.
- **Where:** `eeploi-helper`

## D-38: Never in the middle of a recipe-run

- **Kind:** decision
- **Decided:** 2026-11-22, #36
- **What:** when the service starts and `recipe-run`'s lock (`/var/lib/eeploi/recipes/.lock`) is there, it takes it, exclusive, before `systemctl reboot`, and holds it until the system stops the service. A `recipe-run` that is running, or starts in those seconds, finishes first; a `server-report`, which holds the lock shared, too. Without the lock then, no `recipe-run` ever ran here, and the reboot doesn't wait. A lock that is there at the call but is not a root-owned file, not writable by others, is refused, as `server-report` refuses it.
- **Why:** a reboot that cuts off a step leaves the server half set up. Holding the lock while the server goes down keeps a new `recipe-run` from starting then.
- **Where:** `eeploi-helper`

## D-39: What server-reboot prints

- **Kind:** decision
- **Decided:** 2026-11-22, #36
- **What:** `<key> <value>` lines, like the probes: `reboot due <UTC time>`, `reboot-required yes|no`, from `/var/run/reboot-required`, and `boot-id <id>`, the kernel's id of this boot (`/proc/sys/kernel/random/boot_id`, `unknown` when it can't be read). The reboot happens either way. The reboot is done when the boot id has changed, not when the time has passed: a reboot that waits for a running `recipe-run` (D-38) comes later.
- **Why:** the caller knows when to reconnect and how to tell the reboot happened, so it never starts other work on a server that is still to go down. The owner sees whether an update asked for the reboot. A new server is always rebooted once, whatever the file says.
- **Where:** `eeploi-helper`

## D-40: One reboot at a time

- **Kind:** decision
- **Decided:** 2026-11-22, #36
- **What:** while `eeploi-reboot`'s timer or service is active, `server-reboot` starts nothing and prints `reboot pending <UTC time>` (`unknown` when the unit's description has no time), `reboot-required yes|no` and `boot-id <id>`.
- **Why:** a second call, from a retry or a second click, changes nothing about the reboot already on its way.
- **Where:** `eeploi-helper`

## D-41: The reboot waits 30 minutes at most

- **Kind:** decision
- **Decided:** 2026-11-22, #36
- **What:** the service waits up to 30 minutes for `recipe-run`'s lock (`flock -w 1800`). After that, it doesn't reboot, logs "server-reboot: no reboot, the recipe-run lock was not free within 1800 seconds" and fails, and the next `server-reboot` can start a new one. A lock it can't open ("the recipe-run lock could not be opened"), a time it can't write (D-42) and a failed `systemctl reboot` each have their own line.
- **Why:** as long as a first boot's report window: a run that takes longer is stuck, and a reboot then would cut it off.
- **Accepted:** when the lock stays taken longer, the server isn't rebooted. The system log says why; the caller sees it only by the uptime.
- **Where:** `eeploi-helper`

## D-42: At most one reboot per 15 minutes

- **Kind:** decision
- **Decided:** 2026-11-22 and 2026-11-23, #36
- **What:** right before `systemctl reboot`, the service writes the time to `/var/lib/eeploi/reboot`, root-owned (`rebooted <UTC time>`). `server-reboot` reads it line by line, as a root-owned file, not writable by others, in a root-owned folder, and refuses a call within 15 minutes of that time (exit 64), with the time from which a reboot is allowed again. A file it can't trust is refused. A time more than 15 minutes ahead of now is ignored, logged ("server-reboot: the last reboot time is in the future, ignored"), and the reboot is allowed; a time up to 15 minutes ahead is refused until 15 minutes after it. A trusted file it can't read (empty, no `rebooted <UTC time>` line, a line it doesn't know, the time twice, a time `date` can't read) is ignored and logged too, and the reboot is allowed. A reboot that didn't happen leaves no time: when the lock wait runs out, the lock can't be opened or the time can't be written, nothing is written and there is no reboot; when `systemctl reboot` fails, the time is removed. While a reboot is pending, a call still gets `reboot pending` (D-40). Not the uptime: a new server is often up less than 15 minutes when it gets its first reboot, and has no file then.
- **Why:** a caller in a loop can't keep a server rebooting. A clock that was wrong when the time was written, or a damaged file, never keeps a server from rebooting; a file only root can change is the one that counts.
- **Accepted:** a file that is damaged or far in the future allows one reboot within the 15 minutes; the system log says so.
- **Where:** `eeploi-helper`

## D-43: Session upload progress is locked off in every pool

- **Kind:** decision
- **Decided:** 2026-11-23, #24
- **What:** every pool `php-pool-write` writes holds `php_admin_flag[session.upload_progress.enabled] = off`. Fixed, not a setting. A pool written before gets it the next time `php-pool-write` runs for its site; there is no migration.
- **Why:** the server turns it off for all of PHP, but it is a per-directory setting, so one line in a site's `.user.ini` would turn it back on for that site. A `php_admin_flag` can't be changed by `.user.ini` or `ini_set()`. Current frameworks don't use it: their upload progress comes from the browser.
- **Accepted:** until `php-pool-write` runs again for a site, its pool stays unlocked. A pool the helper doesn't write (the stock pool, a panel's pool) has only the server-wide setting.
- **Where:** `eeploi-helper`

## D-44: server-report gives JSON only, takes no argument

- **Kind:** decision
- **Decided:** 2026-12-05, #43
- **What:** `server-report` takes no argument and prints the report as JSON only: the text output and `--json` are gone, and `--json` gets the usage error. Errors and the `usage:` line stay plain text on stderr. The rest of D-28 stays: it writes nothing but a work folder in `/tmp` (removed on exit), restarts nothing and downloads nothing. It runs only the kept checks and probes: every folder and file of the set root-owned and not writable by others, every path by the manifest's rule, and every file's SHA-256 the one in the list. A set that fails any of this runs nothing: the report shows what eeploi did and the base, says the checks and probes were not run and why, and exits 1. Checks run as `recipe-run` runs them, probes as `bash <probe>` from `/` with `env -i`; each is stopped after 60 seconds and capped at 64 KB of output. It waits, with a shared lock, for a `recipe-run` that is running.
- **Why:** every caller reads the JSON. One output is one thing to keep right and less root code to audit. A report must never change the server it reports on, and root runs only signed files that root alone can change.
- **Accepted:** root can change the kept files, the state and the output. The report is for support, not proof. A caller that still passes `--json` is refused until it moves.
- **Where:** `eeploi-helper`

## D-45: server-usage reads df and /proc/meminfo only

- **Kind:** decision
- **Decided:** 2026-12-05, #43
- **What:** `server-usage` takes no argument and prints, as JSON in bytes, each local filesystem of a disk type (`df -l -t` ext2, ext3, ext4, xfs, btrfs, zfs or vfat, the type checked again in each row; never a loop device: no tmpfs, overlay, snap or FUSE mount) with its mount, total, used, free (what `df` calls available) and inodes used and free (`null` where a filesystem has none: `df` shows 0 and 0, or `-`), and memory and swap (total, used, available) from `MemTotal`, `MemAvailable`, `SwapTotal` and `SwapFree` in `/proc/meminfo`. A mount that isn't printable ASCII is left out. It writes nothing, runs no `du`, and never waits for `recipe-run`'s lock. A `df` that fails or runs past 5 seconds makes the disks `unknown`; memory or swap it can't read is `unknown`.
- **Why:** a full disk is the most common real outage, and the answer must come within a second. `du` can take minutes. Asking `df` for the disk types only means it never stats a mount another user made, which root may not be allowed to read.
- **Accepted:** when `df` fails for one disk, all disks show `unknown`, not the others. A disk of another type isn't shown. Usage per site isn't shown.
- **Where:** `eeploi-helper`

## D-46: recipes.conf names the provider, and recipe-run and server-report check it

- **Kind:** decision
- **Decided:** 2026-12-05, 1.5.0
- **What:** `/etc/eeploi/recipes.conf` names the server's provider in one line, `PROVIDER=<name>`, by the provider rule (D-21), once, like the other keys, and is refused without it. `recipe-run` refuses a provider argument that differs, before anything is downloaded. `server-report` shows it under `values` as `PROVIDER`, and runs the kept checks and probes only when they were kept for that provider (`not-run` otherwise, with the reason). Without a usable `recipes.conf` the report can't know the provider: the checks don't run (D-32), and the probes run as before.
- **Why:** the server keeps a record of its own provider, written at first boot, that only root can change, so a caller can't run another provider's release on it, and the gap D-27 accepts is closed. Required, with no fallback: eeploi is in development and no server needs to keep working without the line.
- **Accepted:** a `recipes.conf` written before its recipes named the provider is refused, as one without `PHP` is: such a server is rebuilt. A helper before this one refuses a `recipes.conf` with the line ("invalid line"), and this one refuses one without it, so the helper and the recipes release that writes the line go out together.
- **Where:** `eeploi-helper`

## D-47: first-boot is for root itself, once per server

- **Kind:** decision
- **Decided:** 2026-12-06, 1.6.0
- **What:** `first-boot <version> <provider>` is the one subcommand root calls itself, from a new server's first boot: the user id must be 0 and `SUDO_USER` empty, so a call through sudo is refused, from any user. This rests on the sudo rule's `env_reset` (D-12): a rule that let the caller set `SUDO_USER` would let it through. Every other subcommand keeps D-2, and `first-boot` keeps D-1. It is refused once `/var/lib/eeploi/recipes/state` is there (a good run happened here), checked under `recipe-run`'s lock. It checks, downloads and verifies as `recipe-run` does, also needs `first-boot/start.sh` in the manifest, and runs every step in manifest order, whatever its marker, each after `stack/start.sh`, `stack/values.sh` and `first-boot/start.sh`. Then every check, the state (with the `always` steps only, so `recipe-run` compares those) and the kept set, as `recipe-run`. It reads no first-boot values: the steps read their own.
- **Why:** the first boot runs the signed recipes release instead of steps written into the server's user data. Root can already do anything, so a caller that is root gains nothing; the deploy user's way in, the one sudo rule, is unchanged, and through it `first-boot` is refused. One run per server: after a good run only `recipe-run` updates it.
- **Accepted:** a first boot with a failed step leaves no state, and one with only a failed check leaves one, as `recipe-run` does; either way it exits 1, and such a server is rebuilt, never run again or given a `recipe-run`. `{name}` renders as `recipe-run` at a first boot too, as the recipes expect. On this path the environment is root's own, not one sudo reset, so the dry-run settings (D-12) come from it; root can change the server anyway.
- **Where:** `eeploi-helper`

## D-48: --version and --help are for anyone, before every check

- **Kind:** decision
- **Decided:** 2026-12-19, issue #50
- **What:** `eeploi-helper --version` prints the version; `--help` prints the usage line and every subcommand with its arguments and what it does, one line each, by area (`SUBCOMMANDS.md`, the one list of subcommands, is made from it). Both run for any user, with or without sudo, before `helper.conf` is read and before the caller check (D-2), and go to no log (D-11). Anything after them is refused. Next, a caller that isn't root is refused with "runs only through sudo, as the deploy user", also before `helper.conf` is read; `first-boot` keeps its own message (D-47). So a dry run as a user that isn't root needs `EEPLOI_HELPER_UID=0` since 1.7.0 (`docs/dry-run.md`); 1.6.0 read it only for `first-boot`. `version` stays until 1.8.0 and prints the version alone, since a 1.6.0 helper's `self-update` runs it on the new file and compares all it prints with the version asked for. From 1.7.0, `self-update` checks the new file with `--version`.
- **Why:** which helper is installed, and what it takes, needs no root: both read nothing and change nothing. A caller that isn't root got "untrusted config" for a `helper.conf` that is fine, because the trust check (D-4) wants the file owned by whoever runs the helper.
- **Accepted:** `self-update`'s check that the new file runs stops at `--version`, so none of the new file's code after it runs before it is installed: not the `helper.conf` parse, not the caller checks, not the rest of its top-level code. `version` ran through all of it before 1.7.0. A new file that fails there for this server passes `bash -n` and `--version` and is installed, and root then repairs the server by hand (D-16). A server on 1.6.0 goes to 1.8.0 through 1.7.0.
- **Where:** `eeploi-helper`

## D-49: vhost-write runs only index.php

- **Kind:** decision
- **Decided:** 2026-12-19, issue #51
- **What:** the vhost `vhost-write` writes hands only `index.php` to PHP-FPM, with Laravel's own block (`location ~ ^/index\.php(/|$)`, `X-Powered-By` hidden). Every other address ending in `.php` answers 404 (`location ~ \.php$ { return 404; }`), so such a file is neither run nor served as text. The `index.php` block comes first: nginx takes the first regex location that matches. A vhost written before gets it the next time `vhost-write` runs for its site; there is no migration. A vhost adopted with `vhost-set-root` is not changed.
- **Why:** with `location ~ \.php$` every `.php` file under `public/` ran as the site user, for example an upload an app stores under its client's file name in `storage/app/public`, which `public/storage` links to. A Laravel app needs only its front controller.
- **Accepted:** an app with a second PHP entry file next to `index.php` stops working once its vhost is written again. Until then, and in an adopted vhost, every `.php` file still runs.
- **Where:** `eeploi-helper`

## D-50: A site's Redis starts before Supervisor and stops after it

- **Kind:** decision
- **Decided:** 2026-12-26, issue #57
- **What:** the template `redis-create` writes (`eeploi-redis@.service`) has `Before=supervisor.service` in `[Unit]`. At boot every site's Redis starts before Supervisor; at shutdown systemd stops Supervisor and its programs first, then each site's Redis. Ordering only: no `Requires=`, `Wants=`, `BindsTo=` or `PartOf=`, so restarting or stopping a site's Redis leaves Supervisor alone, and Supervisor still starts when a Redis fails. On a server without Supervisor the line does nothing. A server gets the new template the next time `redis-create` runs for any site, which rewrites the template when it differs; there is no migration.
- **Why:** with no order between them, systemd stops both at once. A worker that reads Redis when it gets SIGTERM, such as Laravel Horizon's master, then can't stop: the read fails, it retries until it is killed, and the shutdown waits out `supervisor.service`'s stop timeout.
- **Accepted:** until `redis-create` runs again on a server, its template has no order. Only Supervisor is ordered: any other service that reads a site's Redis still stops with it at once. At boot Supervisor waits until every site's Redis has started or failed: one that loads a large data set holds back every site's workers, at most for systemd's start timeout.
- **Where:** `eeploi-helper`

## D-51: A worker's stop reaches its whole process group

- **Kind:** decision
- **Decided:** 2026-12-26, issue #59
- **What:** every worker config `supervisor-write` writes has `stopasgroup=true` and `killasgroup=true`, as in Laravel's queue documentation. Supervisor sends the stop signal, and the SIGKILL after `stopwaitsecs`, to the worker's process group, not only to the process it started. Fixed, not a setting. Supervisor starts each process as the leader of a group of its own, so the signal reaches only that worker and the children it started. A config written before gets both the next time `supervisor-write` runs for that program; there is no migration.
- **Why:** sent to the worker's own process alone, the stop never reaches a child it started. The child can outlive the worker: it keeps running after a restart, or is killed later, when Supervisor stops, without the grace time its parent had.
- **Accepted:** every process in the group gets the signal at once, so a worker can't stop its children itself first, in its own order. A child that starts a group of its own (`setsid`) isn't reached. Until `supervisor-write` runs again for a program, its config keeps the old lines.
- **Where:** `eeploi-helper`
