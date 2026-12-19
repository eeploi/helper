# Subcommands

Made by `bin/subcommands` from `eeploi-helper --help`: change the help, not this file. How each part works: [the docs](README.md#documentation).

```
usage: sudo eeploi-helper <subcommand> [arguments]
       eeploi-helper --version | --help

nginx and vhosts:
  nginx-test                                           Tests nginx's config (nginx -t)
  nginx-reload                                         Reloads nginx
  vhost-write <domain> <user> <php-version>            Writes eeploi's vhost for a site user's domain
  vhost-backup <domain>                                Copies the vhost aside, before a take-over
  vhost-restore <domain>                               Puts that copy back
  vhost-enable <domain>                                Links the vhost into sites-enabled
  vhost-disable <domain>                               Removes that link
  vhost-remove <domain>                                Removes the vhost and its link
  vhost-set-root <domain> <old-root> <new-root>        Changes the vhost's root line
  vhost-set-socket <domain> <from-socket> <to-socket>  Changes the vhost's PHP-FPM socket
  vhost-set-cert <domain>                              Points the vhost to eeploi's certificate

Certificates:
  ssl-csr <name>                  Makes a private key, once, and prints a certificate request
  ssl-write <name> < certificate  Writes the certificate from stdin
  ssl-remove <name>               Removes a certificate and its key

Site users:
  site-user-create <user> <domain>  Makes the site user for a domain
  run-as <user> < script            Runs the script from stdin as the site user
  releases-own <user>               Gives the site's releases back to the site user

PHP:
  php-fpm-reload <version>         Reloads PHP-FPM for that version
  php-pool-write <version> <user>  Writes the site's PHP-FPM pool

Redis:
  redis-create <user> [<mb>]  Prepares the site's own Redis, stopped
  redis-start <user>          Starts it, also after a reboot
  redis-stop <user>           Stops it and keeps it off

Databases:
  db-create <engine> <name> <user> <socket|password> [< password]  Creates a database and its user

Workers and cron:
  supervisor-write <program> <user> <directory> <processes> < command  Writes a Supervisor program
  supervisor-remove <program>                                          Removes a Supervisor program
  supervisor-remove-site <domain>                                      Removes the site's Supervisor programs
  supervisor-pause <config>                                            Renames a Supervisor config to .paused
  supervisor-resume <config>                                           Renames it back
  supervisor-update                                                    Runs supervisorctl reread and update
  cron-write <user> < line                                             Writes the site's schedule:run cron line
  cron-remove <user>                                                   Removes that cron file

Take-over:
  crontab-remove-lines <domain> < lines      Takes the lines from stdin out of /etc/crontab
  crontab-restore <domain>                   Puts those lines back
  env-install <from-file> <to-file> <owner>  Copies a panel site's .env into the site user's home
  storage-copy <from-dir> <to-dir> <owner>   Copies a panel site's storage folder into it

Server:
  firewall-close-22                Closes port 22, only on a server eeploi created
  recipe-run <version> <provider>  Updates the server to a signed recipes release
  first-boot <version> <provider>  Builds a new server at its first boot; root itself, never through sudo
  server-report                    Shows what eeploi did and how the server is set up, as JSON
  server-usage                     Shows how full the disks, memory and swap are, as JSON
  server-reboot                    Reboots the server about 5 seconds after it answers

The helper:
  self-update <version>  Installs a newer signed release
  version                Prints the version; deprecated: use --version, removed in 1.8.0
```
