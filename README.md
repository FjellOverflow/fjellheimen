<h1 align="center">Fjellheimen</h1>

<p align="center">
  Docker-based home server setup
</p>

<div align="center">
  <img src="./preview.png" width="60%"/>
</div>

<p align="center">
  <a href="#repository">Repository</a> |
  <a href="#setup">Setup</a> |
  <a href="#stacks">Stacks</a> |
  <a href="#jobs">Jobs</a>
</p>

## Repository

| Directory | Content                                                                   |
| --------- | ------------------------------------------------------------------------- |
| `setup/`  | Ansible playbook that provisions the host                                 |
| `stacks/` | One directory per Docker Compose stack (`compose.yaml` + `.env`)          |
| `data/`   | Git-ignored application data                                              |
| `jobs/`   | Maintenance scripts, run on a cron schedule (heartbeat, mirror, boot, …)  |

## Setup

The host can be set up through the idempotent [Ansible](https://docs.ansible.com/) playbook (`setup/`), installing [Docker](https://docs.docker.com/), [Tailscale](https://tailscale.com/), configuring [firewalld](https://firewalld.org/), cronjobs, [Samba](https://www.samba.org/) shares, SSH auth, drive mounts, and creating the `/fjellheimen` symlink. See [`setup/README.md`](setup/README.md) for usage.

## Stacks

Everything is served under `*.fjellhei.men`: with a single *wildcard DNS record* pointing at the server's Tailscale address, [Traefik](https://traefik.io/) (the `reverse-proxy` stack) is the only entrypoint, and [VoidAuth](https://github.com/voidauth/voidauth) puts OIDC SSO in front of (almost) every service.

Every stack joins the `reverse-proxy` network (created by Ansible) as `external: true`.

Stacks that need no internet access join the `isolated` network instead, an internal network with no route out, and set the label `traefik.docker.network: isolated`.

Containers with internet access use [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) (`stacks/adguard`) as DNS server, which logs their queries.

A few services use host networking and are also reachable directly on their own ports (opened in firewalld), bypassing Traefik and SSO.

Host-level routes can be declared with YAML files in `stacks/reverse-proxy/dynamic/`, reaching the host via `host.docker.internal`.

### Adding a stack

1. Create `stacks/<name>/compose.yaml` and join the reverse-proxy network as `external: true`
2. Create data dir before first container run (`data/<name>/`), otherwise Docker creates it root-owned and the container fails to write
3. Add the Traefik labels:
   ```yaml
   traefik.enable: "true"
   traefik.http.routers.<name>.rule: Host(`<name>.fjellhei.men`)
   traefik.http.routers.<name>.entrypoints: websecure
   traefik.http.routers.<name>.middlewares: voidauth@docker
   traefik.http.services.<name>.loadbalancer.server.port: "<container-port>"
   ```
4. If the container calls a `*.fjellhei.men` URL itself, add that hostname to Traefik's `aliases`

### Volumes

| Mount          | Backup                            | Content                                        |
| -------------- | --------------------------------- | ---------------------------------------------- |
| `/fjellheimen` | Automatic                         | Server state: `data/`, `stacks/`, `jobs/`      |
| `/xdrive`      | Automatic (`Data/`, `Syncthing/`) | Personal data: `Media/`, `Data/`, `Syncthing/` |
| `/backups`     | -                                 | Backup drive: local restic repos               |

While both storages are mounted to various containers, they fulfill different purposes: `/fjellheimen` is the data specific to the server and its applications, `/xdrive` is external data, such as media or personal data, that may be consumed by the server, but also exists independent of it, were the server to disappear.

All three are also exposed as *read-only Samba shares*, for direct file access without SSH.

### Backups

[Backrest](https://github.com/garethgeorge/backrest) (`stacks/backrest`), a web UI for [restic](https://restic.net/), backs up `/fjellheimen` and `/xdrive/Data` to local repos on `/backups` and to an offsite repo. Repos, plans, schedules and retention live in Backrest's own config and are set in its UI.

Backrest hooks push the result of each run to [Uptime Kuma](https://github.com/louislam/uptime-kuma) (`stacks/uptime-kuma`), which alerts on failed or missed runs.

### Environment

ENV is layered (later overrides earlier):

- global `stacks/.env` (`PUID`, `PGID`, `TZ`)
- per-stack `.env` (`stacks/<name>/.env`)
- `environment:` block in `stacks/<name>/compose.yaml`.

Secrets and host-specific values go in `.env` files (git-ignored, usually have a `.env.example` template). Non-sensitive values live in the compose `environment:` block.

### Authentication

All apps are protected by SSO auth, by having `traefik.http.routers.qbittorrent.middlewares: voidauth@docker` set as container label. Even when an app natively integrates OIDC as a login method, the user only ever needs to authenticate once, since VoidAuth acts as a Traefik forward-auth middleware.

#### Disable authentication

Some apps, notably those with native Android clients, cannot have SSO protection enabled, since mobile clients cannot authenticate themselves through a browser redirect. Removing SSO auth is as easy as removing the `voidauth@docker` from the proxy middlewares.

#### Bypass basic auth

Even while protected by SSO auth, some apps have built-in authentication that can't be disabled. Effectively useless in this setup, basic auth can be bypassed by automatically sending the credentials as a header with the proxy:

```yaml
labels:
  traefik.http.routers.qbittorrent.middlewares: voidauth@docker,qbittorrent-auth
  # where QBITTORRENT_BASIC_AUTH is set to "Basic <base64(user:password)>"
  traefik.http.middlewares.qbittorrent-auth.headers.customrequestheaders.Authorization: ${QBITTORRENT_BASIC_AUTH}
```

### Updates

Image versions are kept up-to-date by [Renovate](https://github.com/renovatebot/renovate) (`stacks/renovate`), which autodiscovers the repo and opens PRs bumping pinned image tags. Update rules live in the root `renovate.json` and all updates need to be reviewed and merged manually.

## Jobs

Maintenance scripts in `jobs/`, configured via `jobs/.env`. Scheduled ones run via cron, `on_startup`/`on_shutdown` via the `fjellheimen-lifecycle` systemd unit.

| Job              | When      | Does                                                             |
| ---------------- | --------- | ---------------------------------------------------------------- |
| `on_startup`     | boot      | Notifies with container status once settled                      |
| `on_shutdown`    | shutdown  | Notifies about shutdown/reboot                                   |
| `mirror`         | manual    | Mirrors data to local drive                                      |
| `nas_sync`       | manual    | Copies `nas/` to the NAS                                         |
| `heartbeat`      | every 15 min | Pings Uptime Kuma on the NAS, notifies if it or the local one is down |
| `notify`         | manual    | Sends notification                                               |
| `lib.sh`         | sourced   | Shared by the batch jobs: unmounts on exit, one notification per run |
