# Ansible Role: role-docker-vaultwarden

Setup and configure Vaultwarden (Bitwarden compatible server) using Docker Compose.
This role deploys Vaultwarden, prepares data directories, and can integrate with Traefik.

## Requirements

- Docker and docker-compose (the role uses community.docker.docker_compose_v2)
- A host with a supported Linux distribution (see meta/main.yml for minimum Ansible)

## Role Variables

The important variables and their defaults (see defaults/main.yml):

- `vaultwarden_version`: Version/tag of the vaultwarden image (default: "latest")
- `vaultwarden_base_dir`: Base directory where compose and data are stored (default: "/opt/vaultwarden")
- `vaultwarden_data_dir`: Data directory mounted into the container (default: "{{ vaultwarden_base_dir }}/data")
- `vaultwarden_domain`: Domain used for the DOMAIN environment variable inside the container (default: "{{ ansible_hostname }}")
- `vaultwarden_signups`: Allow user signups (default: false)
- `vaultwarden_websocket`: Enable websocket support (default: true)
- `vautlwarden_docker_env`: Additional environment variables to add to the container (default: [])  
  Note: the variable name in defaults contains a typo (`vautlwarden_docker_env`). Use that name unless you update the defaults file.
- Push notifications:
  - `vaultwarden_push_notifications`: Enable push notifications (default: false)
  - `vaultwarden_push_installation_id`
  - `vaultwarden_push_installation_key`
  - `vaultwarden_push_relay_uri` (default: "https://push.bitwarden.eu")
  - `vaultwarden_push_identity_uri` (default: "https://identity.bitwarden.eu")
- Traefik integration:
  - `vaultwarden_traefik_enabled`: Enable Traefik labels and network (default: false)
  - `vaultwarden_traefik_host`: Hostname used for Traefik routing (default: "vault.{{ ansible_hostname }}")
  - `vaultwarden_traefik_entrypoint`: EntryPoint to use (default: "websecure")
  - `vaultwarden_traefik_network`: Traefik docker network (default: "traefik")
  - `vaultwarden_traefik_certresolver`: Certresolver name for TLS (default: "letsencrypt")
- `vaultwarden_expose_port`: Optionally expose a host port (set to e.g. "8080:80" to publish)

## Dependencies

- community.docker collection (for docker_compose_v2 module)

## Example Playbook

```yaml
- hosts: servers
  roles:
    - froeschke.docker_vaultwarden
```

## Notes

- The role deploys a docker-compose.yml template into `{{ vaultwarden_base_dir }}` and manages the service using the community.docker.docker_compose_v2 module.
- If enabling Traefik integration, ensure the configured Traefik network exists and Traefik is able to reach the Docker socket or access the network.