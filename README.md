# home.matthijsbos.nl infrastructure

Ansible playbooks and Docker Compose templates for the NAS, backup server, and
other home devices. Inventory is in `inventory.ini`; service playbooks are in
`playbooks/`.

## Setup

1. Install Docker, VS Code and the **Dev Containers** extension.
2. Open this repository in VS Code and select **Dev Containers: Reopen in
   Container** from the Command Palette.
3. Wait for the container build and dependency installation to finish. The
   container provides Ansible, SOPS and age and installs the roles and
   collections from `requirements.yml`.
4. In the VS Code container terminal, set up the key on a fresh checkout:

```sh
cp .age-key.txt.example .age-key.txt
chmod 600 .age-key.txt
```

Replace the key file's contents with the complete age private identity from
the Bitwarden note. The file is Git-ignored; never commit or share it. Keep a
secure backup: without the identity, the encrypted values cannot be recovered.
The dev container mounts the host's `~/.ssh` directory and uses host networking.
Enable Bitwarden's SSH agent on the host and confirm the key is available in
the container with `ssh-add -l`. Update the inventory and SSH settings for your
environment.

To authorize the Bitwarden SSH key on a reachable host without removing
existing keys, run:

```sh
ansible-playbook playbooks/authorize_bitwarden_ssh_key.yml --limit <host>
```

Add `--ask-pass` to authenticate interactively with an SSH password if needed.
The playbook verifies access with the current inventory settings, adds the
public key, and tests a fresh agent connection. It processes hosts one at a
time and stops on failure. After verification, update that host's inventory
to use `{{ inventory_dir }}/bitwarden_ssh_key.pub` as
`ansible_ssh_private_key_file` and `-o IdentitiesOnly=yes` as
`ansible_ssh_common_args`.

Run playbooks from the repository root, for example:

```sh
ansible-playbook playbooks/vaultwarden.yml
```

The Arr stack includes Jellystat v2. After deploying `playbooks/arr.yml`,
complete the Jellystat setup wizard and connect it to Jellyfin at
`http://jellyfin:8096`. Its database and backups are stored under
`/volume3/Docker/arr/jellystat`.

Seerr is available at `https://seerr.home.matthijsbos.nl` after deploying
`playbooks/arr.yml`. Complete the setup wizard and connect it to Jellyfin at
`http://jellyfin:8096`, plus Radarr and Sonarr using their container names
as hostnames. Seerr configuration is stored under
`/volume3/Docker/arr/seerr/config`.

SuggestArr is available at `https://suggestarr.home.matthijsbos.nl` after
deploying `playbooks/arr.yml`. Complete the setup wizard and connect it to
Jellyfin at `http://jellyfin:8096` and Seerr at `http://seerr:5055`.
TMDb credentials are required. SuggestArr configuration and its SQLite database
are stored under `/volume3/Docker/arr/suggestarr/config`.

Deploy `playbooks/homepage.yml` followed by `playbooks/npm.yml` to make the
service dashboard available at `https://homepage.home.matthijsbos.nl`. The
first playbook creates the Homepage network; the second attaches NPM to it.
The proxy will not work until NPM is redeployed. The UGOS user
`docker_homepage` must belong to the `docker_homepage` group. Homepage has
no Docker socket or service API credentials. Its service links are
managed in `templates/homepage_services.yaml.j2`; rerun the playbook after
editing them. Icons are fetched by the browser from external CDNs. The
dashboard itself has no login, so keep it accessible only
from trusted LAN or NetBird networks. Some links use LAN IP addresses and may
not be reachable remotely. Homepage configuration is stored under
`/volume3/Docker/homepage/config`.

The NPM Compose stack requires its external networks to exist before
deployment, including the Pingvin and Vikunja networks; it does not create
them. If missing on a fresh host, create these two networks before deploying
NPM:

```sh
docker network create --internal pingvin_bridge
docker network create vikunja_bridge
```

The NPM stack also requires the Homepage network created by
`playbooks/homepage.yml`.

For Vikunja, run `playbooks/vikunja.yml` followed by
`playbooks/kopia_client.yml` to configure backups. Registration is disabled;
create users interactively on the NAS as a user allowed to run Docker:

```sh
docker exec -it vikunja_server /app/vikunja/vikunja user create --username USERNAME --email EMAIL
```

The password is prompted interactively. SMTP is not configured, so password
resets require the Vikunja CLI.

## Secrets

Secret Ansible variables are stored in `group_vars/all.sops.yml`. Their values
are encrypted, but variable names and SOPS metadata remain visible. Ansible
decrypts them automatically using `.age-key.txt`; set
`ANSIBLE_SOPS_AGE_KEYFILE` to use a different key file.

To edit secrets, save, and close the editor to re-encrypt:

```sh
export SOPS_AGE_KEY_FILE="$PWD/.age-key.txt"
sops group_vars/all.sops.yml
```

To read one secret:

```sh
export SOPS_AGE_KEY="$(cat .age-key.txt)"
sops decrypt --extract '["pingvin_admin_password"]' group_vars/all.sops.yml
```

The command prints the secret to the terminal. Protect terminal output and
logs, and never copy decrypted values into committed files. SOPS does not
protect secrets in process memory or deployed configuration; Ansible supplies
them to Compose, which does not decrypt SOPS files itself.

## Restore Vaultwarden

To restore, stop Vaultwarden and preserve its existing data directory. Restore
the desired `/source/vaultwarden` snapshot to a separate directory, replace the
service data, remove any old `db.sqlite3-wal` and `db.sqlite3-shm`, and restore
Vaultwarden user and group ownership before starting it. See
[Vaultwarden's backup guidance](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault).

## Restore Vikunja

Stop Vikunja and preserve its data directory. Restore the desired
`/source/vikunja` Kopia snapshot separately, then replace the `db` and `files`
directories under `/volume3/Docker/vikunja`. Remove any old `vikunja.db-wal`
and `vikunja.db-shm`, restore ownership to the Vikunja user and group, and
start the service. The database backup is consistent, but attachments changed
during backup may not match its exact point in time.
