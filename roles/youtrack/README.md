# YouTrack Setup with Docker Compose

Based on Docker Installation Documentation: <https://www.jetbrains.com/help/youtrack/standalone/youtrack-docker-installation.html>

## Requirements

Role [webproxy](../webproxy/README.md) / [Evertramos reverse proxy](https://github.com/evertramos/docker-compose-letsencrypt-nginx-proxy-companion)

## Role Variables

See `defaults/main.yml`

## Update YouTrack

* Update variable `youtrack_version:` in inventory/host_vars with latest release from https://hub.docker.com/r/jetbrains/youtrack/tags
* Run playbook `ansible-playbook playbooks/site.yml -i inventory/production_internal.yml --diff --tags youtrack`
* Up to 2026.2: check docker logs. copy configuration wizard url. Access Service URL
* Up to 2026.2: to execute the upgrade, you need the wizard_token from the server: `cat /container/youtrack/conf/internal/services/configurationWizard/wizard_token.txt`
* From 2026.3 on the setup wizard appears only for a new installation. After an update follow `logs/youtrack-on-prem.log`;
  the routes answer `503` until YouTrack is ready.

## Upgrade to 2026.3 from an earlier version

Read <https://www.jetbrains.com/help/youtrack/server/upgrade-with-docker-image.html> first. The upgrade converts the
databases of YouTrack and the built-in Hub. The earlier image cannot use them afterwards: the way back is a restore.

* The 2026.3 image exits with code 3 until the backup is confirmed. Run the role once with
  `-e youtrack_upgrade_backup_confirmed=true`. This sets `JETBRAINS_YOUTRACK_UPGRADE_BACKUP_CONFIRMED=true` and
  `restart: 'no'`, so Docker does not start a failed migration again.
* Run the role again without the variable when YouTrack is up. The container is recreated without the confirmation.
* The 2026.3 image exposes port 8443 in addition to 8080. The web proxy takes port 80 when a container exposes more
  than one port and answers `502`, so the compose file sets `VIRTUAL_PORT: 8080`.
* The upgrade rewrites `conf/youtrack.jvmoptions` as a plain Java argument file and writes the base URL into it
  (`-Djetbrains.youtrack.baseUrl=...`). Without a base URL YouTrack uses `http://localhost:8080`. The role template
  still has the earlier format and no base URL: set `youtrack_manage_jvm_options: false` before the upgrade and keep it
  until the template matches the migrated file.
