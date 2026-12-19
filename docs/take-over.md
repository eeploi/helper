# Take-over

Moving a site from Ploi or Forge to eeploi. Paths must be inside an allowed home folder: see [Calling the helper](calling.md).

| Subcommand | Does |
|---|---|
| `crontab-remove-lines <domain>` | Removes the exact lines from stdin from `/etc/crontab` and keeps them in `/var/lib/eeploi/crontab/<domain>`. Only jobs that run as `ploi` or `forge` on a path in their home |
| `crontab-restore <domain>` | Adds those lines back, once each. Other changes to `/etc/crontab` stay |
| `env-install <from> <to> <owner>` | Copies a `.env` from `/home/ploi` or `/home/forge` (the source must end in `/.env`, also after resolving links) into the home of the site user `<owner>`, mode `640`. `ploi` or `forge` reads the source, the site user writes the copy; root opens neither |
| `storage-copy <from> <to> <owner>` | Copies a `storage` folder from `/home/ploi` or `/home/forge` (the source must end in `/storage`, also after resolving links) into the home of the site user `<owner>`. `ploi` or `forge` reads the source, the site user unpacks it; root opens neither |
