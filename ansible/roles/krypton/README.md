# Role "krypton"

Runs [Krypton](https://github.com/owl-corp/krypton), our video call service, as a Podman
quadlet. NGINX on the same host ends TLS. The web client is on Cloudflare Pages.

Nothing changes on a host until `krypton_enabled` is `true`. The switch also controls:

- the firewall rules in `group_vars/all/nftables.yml`
- the certificates in the `certbot` role
- the SNI routing on port 443 and the API site in the `nginx` role
- the scrape job in the Prometheus configuration

## Before you enable it

1. Add these DNS records in Cloudflare for `owlcorp.uk`, with the status **DNS only**:
   - `krypton-api`: an `A` record to the public IPv4 address of the host
   - `krypton-turn`: an `A` record to the public IPv4 address of the host
2. Check that `encrypted_cloudflare_token` can edit the DNS of `owlcorp.uk`.
3. Create the client `krypton` in the `pydis` realm of Keycloak. The Krypton README lists the
   settings.
4. Create a GitHub token that has only the `read:packages` scope.
5. Create `vars/main/vault.yml` with `ansible-vault create roles/krypton/vars/main/vault.yml`:

   ```yaml
   encrypted_krypton_turn_secret: "<openssl rand -base64 48>"
   encrypted_krypton_secret_key_base: "<openssl rand -base64 64, on one line>"
   encrypted_krypton_oidc_client_secret: "<from the Keycloak client>"
   encrypted_krypton_ghcr_token: "<the GitHub token>"
   encrypted_krypton_bot_token: "<openssl rand -base64 48, the same value as for King Arthur>"
   ```

6. Check that TCP ports 4000, 5349, 5350, 8443 and 9568 are free: `ss -lntp`.
7. Check that the provider firewall does not block TCP 3478, UDP 3478 and UDP 50000 to 50199.

## Enable it

Set `krypton_enabled: true` in `host_vars/lovelace/krypton.yml`. Then run the playbook.

The `nginx` role moves each HTTPS site behind an SNI router. It saves the old configuration to
`/root/nginx-before-sni.conf`. It stops before any change if a site that Ansible does not manage
listens on port 443.

Each HTTPS connection now uses more NGINX connections. If the error log reports that
`worker_connections` are not enough, increase the value in `/etc/nginx/nginx.conf`.

## Roll back

Set `krypton_enabled: false` and run the playbook. The sites listen on port 443 again. Stop the
service with `systemctl stop krypton`.

## Update

A push to `main` publishes a new image. A restart pulls it and ends the media connections for a
short time. Clients connect again automatically.

```sh
systemctl restart krypton
```
