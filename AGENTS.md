# Agent guide

This repository manages home infrastructure with Ansible and Jinja-rendered
Docker Compose. Check the existing playbook and templates for the target host
and service before changing anything; not every service uses the same deployment
or security model.

## Repository layout

- `inventory.ini` defines host groups; `ansible.cfg` sets the inventory, role
  paths, privilege escalation and SOPS vars plugin.
- `group_vars/all.yml` holds shared non-secret settings, including domains,
  paths, networks and pinned image versions. `group_vars/all.sops.yml` holds
  encrypted shared secrets. Use SOPS to edit it; never commit plaintext secrets
  or `.age-key.txt`, or print decrypted values in logs.
- `playbooks/` contains service and host playbooks; `templates/` contains their
  Compose files and other service-specific configuration and backup scripts.
  `requirements.yml` pins Ansible roles and collections.
- `roles/dns_a`, `roles/dns_cname` and `roles/npm_proxy` encapsulate shared DNS
  and reverse-proxy management. See `README.md` for setup and recovery details.

## Adding or changing a service

1. Follow the nearest existing playbook. Use named tasks and fully qualified
   Ansible module names. Target the appropriate inventory group; use localhost
   for control-plane work when appropriate and privilege escalation for host
   changes. Not all playbooks deploy containers.
2. Put reusable non-secret settings in `group_vars/all.yml`, and add new secrets
   to `group_vars/all.sops.yml`. Suppress sensitive Ansible output with `no_log`
   where needed. Quote or serialize templated values safely for their target
   format, particularly secrets that can contain special characters.
3. If the service needs DNS, use `dns_cname` or `dns_a` as appropriate. These
   roles maintain Pi-hole and NetBird records and preserve other NetBird zone
   entries. If it needs an Nginx Proxy Manager host, use `npm_proxy` with the
   correct domain, existing certificate, reachable upstream host and port.
   Some services use other exposure mechanisms, such as a Cloudflare tunnel.
4. For a container stack, follow the existing
   `community.docker.docker_compose_v2` and Jinja template pattern. Pin image
   versions in variables and verify the actual published image, tag, ports,
   health checks, supported configuration and data paths against upstream.
   Keep project names, container names and existing mount paths stable.
5. Create persistent directories before starting containers. Bind mounts under
   the service's existing stack directory are common; preserve existing named
   volumes where they are already used. Set owners and modes for the actual
   image runtime identity. On UGOS, resolve the configured user and group with
   `getent`, validate membership, and pass the resolved IDs using the mechanism
   supported by the image.
   Container-specific database identities and hardware requirements can differ.
6. Attach services to the networks they actually need, including shared
   external networks where appropriate. Define networks in Docker Compose
   rather than adding network-check or creation tasks to playbooks. Ensure
   external networks already exist before deploying their consumers. Keep
   private databases and caches on an isolated network; expose ports only as
   needed. Preserve read-only mounts,
   capability restrictions and other existing security settings, accounting for
   documented image, device or initialization requirements.
7. Preserve existing data, credentials and idempotence. Do not remove volumes,
   reset service data, change database major versions or recursively change
   ownership without a deliberate migration plan and authorization. Handle
   backups and restores consistently with the affected service; database
   snapshots may require application-specific consistency measures.
8. Add or update relevant configuration, backup/restore and setup documentation
   in `README.md` when behavior or operator steps change. Add focused
   post-deployment checks where appropriate, without exposing secrets or
   changing data unexpectedly. Add services with web frontends to
   `templates/homepage_services.yaml.j2`, unless explicitly excluded.
   For NAS services whose Homepage monitors or widgets access NPM, maintain
   their domain aliases under NPM's `homepage_network` attachment in
   `templates/npm_docker_compose.yml.j2`. Use the shared domain variable and
   add, update or remove the alias when its monitored hostname changes. Docker
   aliases resolve to the container they are attached to, so they belong on
   NPM, not Homepage; wildcard aliases are not supported. Redeploy NPM after
   changing aliases.
9. Check whether a new, reusable repository coding pattern warrants an update
   to `AGENTS.md`; keep its guidance accurate and avoid task-specific details.

## Manual prerequisites

- For a new UGOS stack, the user must create its user and group in UGOS before
  deployment. Tell the user the required names and group membership; do not
  assume the playbook creates them.
- Cloudflare tunnel configuration requires user action because the account is
  on the free plan. Describe the required tunnel changes and do not assume they
  can be configured automatically.

## Validation and live systems

- Run commands from the repository root. Start with
  `ansible-playbook --syntax-check playbooks/<name>.yml` and, when available,
  `ansible-lint playbooks/<name>.yml`; render affected Jinja templates with
  representative variables and check the resulting configuration. Do not print
  rendered secrets.
- Running a playbook normally changes real DNS, proxy settings, containers or
  host configuration. Do not deploy, migrate or delete live data without the
  user's authorization. Report validation limitations and any live changes.
- Keep changes surgical and service-specific. Existing exceptions include
  non-Docker host provisioning, hardware-dependent containers, special bootstrap
  identities, host networking, and services with distinct restart policies.

## Commits

- Prefer one commit per feature. Ask the user before creating each commit, and
  ask again before starting the next feature.
