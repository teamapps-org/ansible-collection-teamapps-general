# BackupPC Server

Install a BackupPC server using Docker compose

## Requirements

Requires to generate a backuppc ssh key: ssh-keygen -f /tmp/backuppc -t ed25519
copy to `{{ backuppc_datapath }}/home/.ssh/id_ed25519.pub`

## Role Variables

See `defaults/main.yml`

## Limit the web UI to source addresses

Set `backuppc_allowed_sources` to a list of public addresses or networks. Other clients get 403.
The address check needs the `ansible.utils` collection and the Python package `netaddr` on the
controller. The activation uses `community.docker` and `docker compose` on the host.
`backuppc_webproxy_path` is the webproxy directory on the host. Default: `webproxy_path`, or
`/container/webproxy`.
The role writes `vhost.d/<backuppc_domain>_location` in the webproxy (`teamapps.general.webproxy`).
nginx-proxy puts this file in `location /` of the HTTPS server. The ACME http-01 location on port 80
and `/.well-known/security.txt` stay open.

- The role accepts only public addresses with a prefix of at least /24 (IPv4) or /48 (IPv6). IPv6
  clients reach nginx through `docker-proxy` and show the bridge gateway of the webproxy network as
  source. An entry that covers that network opens the UI to every IPv6 client. A private admin
  network cannot be used here.
- The file replaces `vhost.d/default_location` for this vhost. Settings from
  `webproxy_default_location_custom` or `webproxy_access_log_off` do not apply to it.
- The role restarts docker-gen and reloads nginx in the same run. Each run compares `default.conf`
  with the list and repairs a difference. It cannot see a failed nginx reload. Use an HTTP probe
  that expects 403 from outside.
- In check mode the role does not restart docker-gen or reload nginx. The final comparison still
  runs, except when the same run would change the file or the containers.

## Example Playbook

~~~yaml
- name: BackupPC Server Play
  hosts:
    - backup1.example.com
  vars:
    # generate lines with htpasswd -B -n username
    backuppc_htpasswd: |
      hans:$2y$.....
    backuppc_admin_users:
      - hans
    # prevent backuppc from backing up its own data
    backuppcclient_files_exclude_extra:
      - '{{ backuppc_datapath }}/data/'
  roles:
      - role: teamapps.general.backuppc
~~~

Author Information
------------------

Philipp Gassmann
