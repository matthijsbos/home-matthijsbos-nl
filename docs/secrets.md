# Secrets with SOPS and age

Secret Ansible variables live in `group_vars/all.sops.yml`. Their
values are encrypted with SOPS; variable names and SOPS metadata remain
visible. Ansible decrypts them on the controller using the community.sops
vars plugin. The playbooks continue to use their existing variable names.

## Set up a checkout

Install `sops`, `age` and the Ansible collections in `requirements.yml`.
Copy `.age-key.txt.example` to `.age-key.txt` and restrict access:

```sh
cp .age-key.txt.example .age-key.txt
chmod 600 .age-key.txt
```

Replace the file's contents with the complete age private identity from the
Bitwarden note.

The key file is ignored by Git. Back up the private identity securely before
relying on this setup: without it, the encrypted values cannot be recovered.
Never commit or share the private key.

Ansible reads `.age-key.txt` automatically when run from the repository root.
To use a key stored elsewhere, set `ANSIBLE_SOPS_AGE_KEYFILE` to its path.

## Edit secrets

From the repository root, set the key path for the SOPS CLI and open the
encrypted file in your editor:

```sh
export SOPS_AGE_KEY_FILE="$PWD/.age-key.txt"
sops group_vars/all.sops.yml
```

Save and close the editor to re-encrypt the file. Do not copy decrypted
values into committed files. SOPS protects the repository file, not secrets
in process memory, logs, or configuration deployed to a host. Docker Compose
does not decrypt SOPS files itself; Ansible supplies the values at deployment.
