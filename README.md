# Ansible role for Vaultwarden

Deploys Vaultwarden with Docker Compose on Debian 13 (Trixie). The role creates the host directories, renders and validates the Compose configuration, and converges the service with `docker compose up`. Compose recreates the container when its configuration changes.

## Requirements

- Ansible Core 2.15 or later.
- Docker Engine and the Docker Compose CLI plugin 2.18.0 or later on the managed host.
- A task user that can manage root-owned files and access Docker. Set `become: true` on the role invocation if needed.
- The `community.docker` collection. Install the role's dependency from the repository root with `ansible-galaxy collection install -r collections/requirements.yml`.
- For Traefik, an existing shared Docker network and a Traefik instance with the Docker provider enabled.

## Role variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `vaultwarden_version` | `"1.37.5"` | Vaultwarden image tag. Set an explicit tag when coordinating upgrades. |
| `vaultwarden_base_dir` | `/opt/vaultwarden` | Absolute path to the Compose project. |
| `vaultwarden_data_dir` | `{{ vaultwarden_base_dir }}/data` | Absolute path to the persistent data directory mounted at `/data`. |
| `vaultwarden_domain` | Traefik host when enabled, otherwise the managed host's hostname | Public hostname or full URL. Bare hostnames use HTTPS. Hostname defaults fall back to the inventory name if facts are unavailable. |
| `vaultwarden_signups` | `false` | Allow account registration. |
| `vaultwarden_websocket` | `true` | Enable WebSocket notifications on the main HTTP port. |
| `vaultwarden_docker_env` | `[]` | Extra environment strings in `NAME=value` form. The legacy spelling `vautlwarden_docker_env` is used as a fallback. |
| `vaultwarden_push_notifications` | `false` | Enable mobile push notifications. |
| `vaultwarden_push_installation_id` | `""` | Bitwarden push installation ID, required when push is enabled. |
| `vaultwarden_push_installation_key` | `""` | Bitwarden push installation key, required when push is enabled. |
| `vaultwarden_push_relay_uri` | `https://push.bitwarden.eu` | Bitwarden push relay URL. |
| `vaultwarden_push_identity_uri` | `https://identity.bitwarden.eu` | Bitwarden push identity URL. |
| `vaultwarden_traefik_enabled` | `false` | Enable Traefik routing and attach to its shared network. |
| `vaultwarden_traefik_host` | `vault.<hostname>` | Hostname matched by the Traefik router. |
| `vaultwarden_traefik_entrypoint` | `websecure` | Traefik HTTPS entry point. |
| `vaultwarden_traefik_network` | `traefik` | Name of the existing Docker network shared with Traefik. |
| `vaultwarden_traefik_certresolver` | `letsencrypt` | Traefik certificate resolver. Set to `""` to omit the resolver label. |
| `vaultwarden_expose_port` | `false` | Optional quoted Compose port mapping, for example `"127.0.0.1:8080:80"`. |

Store push credentials and sensitive environment values in Ansible Vault or a secret manager. The rendered Compose file is owned by root with mode `0600`. Users with Docker daemon access can inspect the container environment.

When changing `vaultwarden_data_dir` for an existing deployment, move the existing data to the new path before applying the role.

Check mode reports proposed filesystem and Compose file changes. Compose checks service state when the existing file matches the proposed configuration.

## Example

```yaml
- name: Deploy Vaultwarden
  hosts: vaultwarden
  roles:
    - role: froeschke.docker_vaultwarden
      become: true
      vaultwarden_traefik_enabled: true
      vaultwarden_traefik_host: vault.example.org
```
