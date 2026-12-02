# Portainer → Komodo migration plan

Status: proposal. Nothing in this plan has been applied yet.

## TL;DR

- **Yes, Komodo can replace Portainer** for the Proxmox Docker VM. Each Portainer
  stack becomes a Komodo *Stack* that reads the same `docker/<service>/` compose file
  from this repo.
- **Yes, the Hetzner mailcow VPS can be included**, but only for monitoring and
  operations (stats, alerts, logs, container status, a shell). mailcow's own
  `update.sh` stays in charge of deploys, using the existing Ansible/Semaphore
  playbooks. Komodo must never run `compose up/down` for mailcow.
- The migration can be done one stack at a time, with no data copied. Volumes stay
  where they are because the compose **project name** stays the same. Portainer
  keeps running until the last stack has moved, so rolling back means starting
  Portainer again.

## Current state (from this repo)

| Item | Today |
| --- | --- |
| Docker VM | One Ubuntu VM on Proxmox, ~30 compose stacks under `docker/` |
| Manager | Portainer **EE** 2.45 (`docker/portainer`), behind Traefik at `portainer.local.weigert.cc`, plus a Homepage widget (`env: 3`) |
| Stack source | Compose files in this repo. Variables (`$DOMAIN`, `$CF_DNS_API_TOKEN`, …) come from Portainer's stack env, which Portainer writes to `stack.env` (used directly by `immich`, `cli-proxy-api` and `unifi-mcp`) |
| Updates | Renovate pins tag + digest and automerges non-major and digest updates (`:skipStatusChecks`) |
| Data | Mostly named volumes, which Compose names `<project>_<volume>` |
| mailcow | Hetzner VPS, `/opt/mailcow-dockerized`, updated and backed up by `ansible/mailcow/*.yaml`, run from Semaphore |

## Target architecture

```text
                ┌──────────────── Proxmox: Docker VM ───────────────┐
 browser ──────▶│ Traefik ─▶ Komodo Core (+ MongoDB)                │
 (Authentik     │                 ▲                                 │
  OIDC)         │ Periphery ──────┘  (systemd, local)               │
                │   └─ docker compose for every docker/<svc> stack  │
                └───────────────────────▲───────────────────────────┘
                                        │ outbound wss, key-pair auth
                ┌──── Hetzner VPS ──────┴──┐
                │ Periphery (systemd)      │
                │   └─ mailcow: observe,   │
                │      no deploys          │
                └──────────────────────────┘
```

- **Komodo Core** (`ghcr.io/moghtech/komodo-core`, v2.x, `:2` line) runs with
  **MongoDB** (the recommended backend; FerretDB is the alternative). It goes in a
  new `docker/komodo/` stack. Use a pinned tag and digest, as AGENTS.md requires.
- **Periphery** runs as a **systemd** service on both hosts. That is the upstream
  recommendation and keeps it out of the containers it manages.
- Komodo v2 lets **Periphery connect outbound to Core** with an onboarding key, and
  Core/Periphery authenticate with key pairs. The Hetzner VPS therefore needs **no
  inbound port** (8120 stays closed). It only has to reach Core's address.
- Login: local admin first, then OIDC through Authentik. Keep the local admin as a
  break-glass account, because Authentik is itself a stack Komodo manages.

### How the VPS reaches Core (decision needed)

1. **Preferred:** a private link (WireGuard/Tailscale) between the VPS and the VM.
   `core_address` points at the private IP. Core is never published to the internet.
2. **Fallback:** a dedicated public hostname through the existing `cloudflared`
   tunnel, with a Cloudflare WAF rule that allows only the VPS's static IP.
   Periphery uses a WebSocket, which tunnels support.

## Key compatibility details

These are the details that make a no-downtime, no-copy move work.

1. **Keep the compose project name.** Portainer deploys stack `foo` as compose
   project `foo`, so its volumes are `foo_data` and so on. In Komodo, either give the
   Stack the same name, or set `project_name` to the existing project name. Komodo
   matches running projects by project name, so an imported Stack shows as running
   right away, before it ever deploys. **Check every stack with
   `docker compose ls` before importing it.**
2. **Keep `stack.env` working.** For every Stack, set `env_file_path = "stack.env"`.
   Komodo then writes the Stack's environment to the same file name that Portainer
   used. That keeps `env_file: stack.env` (immich) and the `stack.env` placeholder
   files working without changing any compose file.
3. **Move secrets out of Portainer.** Stack env values (`CF_DNS_API_TOKEN`,
   `BASIC_AUTH`, Semaphore keys, …) move into Komodo **Variables/Secrets** and are
   referenced as `[[NAME]]` in the Stack environment. Shared values such as `DOMAIN`
   become one global variable.
4. **Git source.** Every Stack uses `repo = <this repo>`, `branch = main` and
   `run_directory = docker/<service>`. It needs a git account, a fine-grained
   read-only token, if the repo is private. Komodo clones over HTTPS only.
5. **Deploy on merge without a public webhook.** A scheduled Komodo **Procedure**
   (for example every 15 min) runs `BatchDeployStackIfChanged` across all
   Stacks. `DeployStackIfChanged` diffs each Stack's own files, so a Renovate merge
   that touches `docker/ghost/` only redeploys ghost. A GitHub webhook is an
   alternative, but it needs Core's `/listener` path to be reachable from the
   internet.
   Behaviour to keep in mind: Renovate automerges with `:skipStatusChecks`, so a
   merge will go live within one schedule interval. That is the same as Portainer's
   GitOps polling, if that is enabled today.
6. **Leave Komodo image polling off** (`poll_for_updates` / `auto_update`). Images
   are pinned by digest and Renovate owns updates, so polling adds nothing.
7. **Homepage.** Replace the `portainer` widget with Homepage's built-in
   [`komodo` widget](https://gethomepage.dev/widgets/services/komodo/), which uses a
   Komodo API key and secret. Don't enable `showStacks` and `showSummary` together,
   because that combination is known to error.
8. **Stacks Komodo should not redeploy itself.** The `komodo` stack (Core and
   MongoDB) is deployed with plain `docker compose`, or with an Ansible playbook, so a
   bad deploy can't take down the tool you need to fix it. It can still be *shown*
   in Komodo.

## mailcow on the Hetzner VPS

mailcow generates its compose setup (`generate_config.sh`, `mailcow.conf`, and a
`.env` symlink to it) and owns its upgrade path (`update.sh`). Komodo should only
observe it:

| Setting | Value | Why |
| --- | --- | --- |
| Server | `mailcow` (Periphery, outbound) | Stats, disk/CPU alerts, container logs, terminal |
| Stack | `files_on_host = true`, `run_directory = /opt/mailcow-dockerized`, `file_paths = ["docker-compose.yml"]` (plus `docker-compose.override.yml` if present) | Shows container and service state |
| `project_name` | value of `COMPOSE_PROJECT_NAME` in `mailcow.conf` (normally `mailcowdockerized`) | Matches the running project |
| `environment` | **empty** | Komodo writes no env file when this is empty, so it can't overwrite mailcow's `.env` symlink |
| webhook / auto-update / schedules | off | `update.sh` stays the only deploy path |
| Permissions | read/execute for normal users, no write | Nobody can click *Deploy* or *Destroy* by accident |

Updates and backups stay in `ansible/mailcow/update.yaml` and
`mailcow-backup.yaml`, run from Semaphore. Moving those runs into Komodo Actions
later is possible, but it is not part of this migration.

Security trade-off: Periphery is a root-level Docker agent on the mail server.
With outbound key-pair auth and no open port the exposure is small, but it is
still new access to the most sensitive host. If that is not acceptable, leave the
VPS out. The rest of the plan does not depend on it.

## Migration phases

### Phase 0: inventory and backup (no changes)

1. Portainer → *Settings → Backup*: create a password-protected backup and store it
   off-host.
2. On the VM, record the current state:
   `docker compose ls`, `docker volume ls`, `docker network ls`, and
   `docker ps --format '{{.Names}}\t{{.Label "com.docker.compose.project"}}'`.
3. Export each Portainer stack's settings: name, git or web-editor source, compose
   path, GitOps auto-update on or off, and **env var names and values**. These
   become the Komodo variables and secrets.
4. List any containers that are *not* in a Portainer stack, and any Portainer
   registries, webhooks or edge environments. `env: 3` in the Homepage widget hints
   that more than one environment existed.
5. Make sure the critical volumes are covered by today's backup (Vaultwarden,
   Paperless, Immich, Authentik).

### Phase 1: install Komodo next to Portainer

1. Add `docker/komodo/docker-compose.yaml` (Core and MongoDB, pinned tag and
   digest, `proxy` network, Traefik labels for `komodo.local.weigert.cc`). Deploy it
   by hand with `docker compose up -d`.
2. Install Periphery (systemd) on the VM with an onboarding key, and check that
   the server shows **OK**.
3. Create global variables and secrets from the Phase 0 export, plus a git account
   for the repo.
4. Set up Authentik OIDC for Komodo, and keep the local admin.

Portainer keeps running and nothing changes for the existing stacks.

### Phase 2: import stacks without deploying

For every stack, create a Komodo Stack (UI, or a Resource Sync TOML; see Phase 5)
with the repo and branch, `run_directory = docker/<svc>`, `file_paths`,
`env_file_path = "stack.env"`, the environment from Portainer, and the matching
`project_name`. **Don't deploy yet.**

Check: each Stack shows *Running* with the right services, and the compose
preview resolves every `$VAR`. The open-source
[`komodo-import`](https://foxxmd.github.io/komodo-import/docs/quickstart/) tool can
generate this TOML from the projects already running.

### Phase 3: cut over one stack at a time

For each stack, lowest-risk first (for example freshrss, mealie, homepage → the
media and *arr stacks → paperless, immich, vaultwarden → authentik → traefik
last):

1. In Portainer, **turn off GitOps auto-update** for that stack, so two tools never
   deploy the same project.
2. In Komodo, click **Deploy**. Compose recreates the containers in the same project
   and reattaches the same volumes and networks.
3. Check the service through Traefik, plus its logs and its Uptime Kuma monitor.
4. **Never use Portainer's "Remove stack"**. It runs `compose down` and stops the
   containers that are now managed by Komodo. Leave the Portainer entry alone until
   Phase 6.

Traefik and Authentik go last because a broken deploy of either one locks you out
of the web UI. Before you cut them over, check that you can reach Komodo
directly on the VM (SSH tunnel to Core's port) and log in with the local admin.

Rollback for a stack: turn its auto-update back on in Portainer, and redeploy it
there. The project name, volumes and networks are the same.

### Phase 4: add the Hetzner VPS

1. Set up the private link (or the tunnel hostname and WAF rule).
2. Install Periphery on the VPS with
   `--core-address=<core url> --connect-as=mailcow --onboarding-key=O-...`.
3. Add the read-only mailcow Stack from the table above, and confirm it shows
   *Running* without a deploy.
4. Add alerts (disk > 85 %, server unreachable) to an existing notification
   channel.

### Phase 5: automation and GitOps

1. Add a Procedure that runs `BatchDeployStackIfChanged` on a schedule (or a GitHub
   webhook, if Core's `/listener` path is published).
2. Optional: a **Resource Sync** that reads `komodo/*.toml` from this repo, so the
   Komodo config is version-controlled like the compose files.
3. Swap the Homepage widget to `komodo`, and add `homepage.*` labels to the Komodo
   stack.

### Phase 6: decommission Portainer

1. Take a final Portainer backup.
2. `docker compose -f docker/portainer/docker-compose.yaml down`, **without `-v`**.
   This stops only Portainer, and the stacks keep running.
3. Keep the `portainer_data` volume for about 30 days, then remove it.
4. Remove `docker/portainer/`, the Traefik route, and the Portainer mentions in
   `README.md`. Cancel the Portainer EE licence.

## Risks

| Risk | Mitigation |
| --- | --- |
| Wrong project name creates new, empty volumes | Phase 0 `docker compose ls`, and check that each Stack shows *Running* before any deploy |
| Portainer and Komodo both deploy the same stack | Turn off Portainer auto-update per stack before the Komodo deploy |
| Locked out after a Traefik or Authentik change | Local admin account, plus SSH tunnel to Core |
| Komodo overwrites mailcow's `.env` | Leave `environment` empty, and turn off deploy paths and write permissions |
| Secrets end up in git through Resource Sync | Keep values in Komodo Secrets, and put only `[[NAME]]` references in TOML |
| Renovate automerge goes live without review | Unchanged from today. Lengthen the Procedure interval or turn off automerge for critical stacks if needed |

## Open questions

1. Is there already a private link (WireGuard/Tailscale) between the VM and the
   VPS?
2. Which Portainer stacks are git-backed with GitOps auto-update, and which use the
   web editor?
3. What do Portainer environments other than `3` point at, and does the VPS
   already run a Portainer agent?
4. Is the repo private? That decides whether Komodo needs a read-only token.

## References

- Komodo docs: <https://komo.do/docs/intro>, connecting servers:
  <https://komo.do/docs/setup/connect-servers>, compose stacks:
  <https://komo.do/docs/deploy/compose>
- Komodo releases (v2.0.0 outbound Periphery and key-pair auth; v2.3.4 latest at
  the time of writing): <https://github.com/moghtech/komodo/releases>
- Stack config fields: <https://docs.rs/komodo_client/latest/komodo_client/entities/stack/struct.StackConfig.html>
- Homepage Komodo widget: <https://gethomepage.dev/widgets/services/komodo/>
- Migration write-up: <https://blog.foxxmd.dev/posts/migrating-to-komodo/>
