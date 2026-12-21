# Pingvin Share X

The stack uses a dedicated UGOS identity, private data directory, internal
Docker network and Cloudflare tunnel. NPM joins that network to serve HTTPS
locally; it is shared infrastructure, not a security boundary. The app has no
published host port or direct Internet access. The connector has a separate
egress network. Docker bridge isolation does not prevent access to host
services or protect against compromise of the shared NPM container. Neither
Pingvin nor its DNS is added to NetBird.
On first initialization, the playbook removes inherited ACLs from the new
Pingvin stack and sets its data tree to private service-user ownership.

## Prerequisites

1. Create the UGOS user and group `docker_pingvin` and make the user a member.
2. In NPM, install a valid certificate whose name is `share.matthijsbos.nl`
   (for example using a DNS challenge). The existing NPM Ansible role looks up
   an existing certificate; it does not create one for Cloudflare.
3. Supply `PINGVIN_CLOUDFLARE_ACCOUNT_ID` and `PINGVIN_CLOUDFLARE_API_TOKEN`
   to Ansible on the controller, or use the corresponding Ansible variables.
   The zone ID is discovered automatically; set `PINGVIN_CLOUDFLARE_ZONE_ID`
   or `pingvin_cloudflare_zone_id` to override it. The token needs
   Cloudflare Tunnel Edit for the account and DNS Edit for the zone. Store it
   securely, not in this repository. The playbook owns the complete ingress
   configuration of the dedicated `pingvin-share` tunnel.
4. On first deployment also supply `PINGVIN_ADMIN_USERNAME`,
   `PINGVIN_ADMIN_EMAIL` and `PINGVIN_ADMIN_PASSWORD` (at least 16 characters)
   through the controller environment. Keep the password secret.

Alternatively, supply an encrypted Ansible Vault file with the extra variables
`pingvin_cloudflare_account_id`, `pingvin_cloudflare_api_token`,
`pingvin_admin_username`, `pingvin_admin_email` and `pingvin_admin_password`,
using `--extra-vars @/path/to/vault.yml`. The
vault password must be supplied securely using your usual Ansible workflow.

If the API token cannot manage tunnels, create a dedicated remotely managed
tunnel named `pingvin-share` in Cloudflare instead. Add a published application
route for `share.matthijsbos.nl` with service URL `http://pingvin_server:3000`.
Set `pingvin_tunnel_id` to its UUID and `pingvin_tunnel_token` to
its connector token using Vault. Both variables are required; the playbook
will leave the tunnel and its ingress configuration under dashboard control.
It still manages the public DNS record using the DNS API token. The dashboard
may publish that record before the playbook runs.

Run `ansible-playbook playbooks/pingvin.yml` with both localhost and the NAS
included. The playbook initializes the administrator before publishing public
DNS, then removes the bootstrap password from the configuration. The password
is not reset by subsequent deployments. Application settings are managed
through the configuration file rather than the UI. The homepage redirects
unauthenticated visitors to sign-in and signed-in users to the upload page;
share and reverse-upload links remain available.

## Security and sharing

Registration and ordinary anonymous share creation are disabled. Signed-in
users can create download links with expiry and optional view limits; links are
not forced to be single-use. They can also create reverse-upload invitations:
anyone holding a valid invitation can upload within its limits, so treat the
link as a secret and revoke it when no longer needed.

LAN HTTPS is enforced by NPM and the tunnel path redirects HTTP to HTTPS. The
Pingvin proxy adds HSTS, content-type, framing, referrer, permissions and
content-security headers. Authentication cookies are configured as Secure,
and the proxy adds Secure to server-issued cookies. Upstream creates the
reverse-share token cookie in JavaScript without an explicit Secure flag; the
proxy cannot change that cookie. The access-token cookie is readable by
JavaScript and cannot be made HttpOnly without breaking the application.
Enable two-factor authentication for administrator accounts.

The configured default share size limit is 1,000,000,000 bytes (1 GB), not
more than 1 GB. Per-user limits and reverse-upload invitation limits can
override this default. The application does not enforce client-side
zero-knowledge encryption: encrypt sensitive files separately before upload
and communicate the decryption secret out of band. Dedicated text-secret
sharing and a native Android app have not been verified.

Pi-hole aliases `share.matthijsbos.nl` to the NAS's local DNS name; NPM
forwards HTTPS to the isolated app. This also prevents public AAAA and HTTPS
records from being returned to clients using Pi-hole. Remote clients use
Cloudflare. Pingvin uploads are
chunked (10 MB by default); each individual request must remain below the
Cloudflare plan's upload limit, including any multipart overhead. Cloudflare
Free and Pro have a 100 MB per-request limit. Check the Cloudflare terms and
timeouts for the intended file-sharing workload.

Back up `/volume3/Docker/pingvin/data`, including the SQLite database, using a
SQLite-consistent backup or while the stack is stopped. This playbook does not
configure backups, malware scanning, SMTP, or disk quotas. Revisit share size,
retention, passwords, and expiry for your needs.
