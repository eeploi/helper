# Subcommands

Made by `bin/subcommands` from `eeploi-helper --help`: change the help, not this file. What each one does: [docs/subcommands.md](docs/subcommands.md).

```
usage: sudo eeploi-helper <subcommand> [arguments]
       eeploi-helper --version | --help

nginx and vhosts:
  nginx-test
  nginx-reload
  vhost-write <domain> <user> <php-version>
  vhost-backup <domain>
  vhost-restore <domain>
  vhost-enable <domain>
  vhost-disable <domain>
  vhost-remove <domain>
  vhost-set-root <domain> <old-root> <new-root>
  vhost-set-socket <domain> <from-socket> <to-socket>
  vhost-set-cert <domain>

Certificates:
  ssl-csr <name>
  ssl-write <name> < certificate
  ssl-remove <name>

Site users:
  site-user-create <user> <domain>
  run-as <user> < script
  releases-own <user>

PHP:
  php-fpm-reload <version>
  php-pool-write <version> <user>

Redis:
  redis-create <user> [<mb>]
  redis-start <user>
  redis-stop <user>

Databases:
  db-create <engine> <name> <user> <socket|password> [< password]

Workers and cron:
  supervisor-write <program> <user> <directory> <processes> < command
  supervisor-remove <program>
  supervisor-remove-site <domain>
  supervisor-pause <config>
  supervisor-resume <config>
  supervisor-update
  cron-write <user> < line
  cron-remove <user>

Take-over:
  crontab-remove-lines <domain> < lines
  crontab-restore <domain>
  env-install <from-file> <to-file> <owner>
  storage-copy <from-dir> <to-dir> <owner>

Server:
  firewall-close-22
  recipe-run <version> <provider>
  first-boot <version> <provider>  (root itself, at the first boot, never through sudo)
  server-report
  server-usage
  server-reboot

The helper:
  self-update <version>
  version  (deprecated: use --version; removed in 1.8.0)
```
