# Portainer → Komodo migration plan

Status: proposal. Nothing in this plan has been applied yet.

## TL;DR

- **Yes, Komodo can replace Portainer** on the Proxmox Docker VM. Each Portainer
  stack becomes a Komodo *Stack* that deploys the same `docker/<service>/`
  compose file from this repo, under the same compose project name, so existing
  volumes are reused.
- **Yes, the Hetzner mailcow VPS can be included, but as a monitored *Server*
  only**, with no Komodo Stack. Komodo then shows its stats, containers and logs.
  mailcow's `update.sh`, called by the existing Ansible/Semaphore playbooks, stays
  the only thing that deploys it.
- The move happens one stack at a time, and no data is copied. Each cutover
  recreates that stack's containers once, so plan for a short restart of each
  service.

## Current state (from this repo)

| Item | Today |
| --- | --- |
| Docker VM | One Ubuntu VM on Proxmox, ~30 compose stacks under `docker/` |
| Manager | Portainer **EE** 2.45 (`docker/portainer`) behind Traefik, with a Homepage widget (`env: 3`) |
| Stack source | Compose files in this public repo (`main`). Variables (`$DOMAIN`, `$CF_DNS_API_TOKEN`, …) are kept in Portainer's stack env |
| Updates | Renovate pins tag and digest, and automerges digest and non-major updates |
| Data | Mostly named volumes, named `<project>_<volume>` by Compose. No relative bind mounts |
| mailcow | Hetzner VPS, `/opt/mailcow-dockerized`. Updated and backed up by `ansible/mailcow/*.yaml` from Semaphore |

## Target architecture

```text
                ┌──────────────── Proxmox: Docker VM ───────────────┐
 browser ──────▶│ Traefik ─▶ Komodo Core (+ MongoDB)                │
                │             ▲    also on 127.0.0.1:9120 (recovery)│
                │ Periphery ──┘  (systemd)                          │
                │   └─ docker compose for docker/<svc> stacks       │
                └───────────────────────▲───────────────────────────┘
                                        │ outbound WebSocket, key-pair auth
                ┌──── Hetzner VPS ──────┴──┐
                │ Periphery (systemd)      │
                │ Server only: stats, logs │
                └──────────────────────────┘
```

- **Komodo Core** (v2.x, `ghcr.io/moghtech/komodo-core`) and **MongoDB** run in
  a new `docker/komodo/` stack. Pin the tag and the digest, as AGENTS.md requires.
  Publish Core on `127.0.0.1:9120` as well, so an SSH tunnel still reaches it if
  Traefik is down. Persist Core's `/config/keys` in a volume. Deploy this stack
  with plain `docker compose`, never from Komodo itself.
- **Periphery** runs as a **systemd** service on both hosts, as upstream
  recommends. In Komodo v2, Periphery **connects out to Core** using an onboarding
  key and authenticates with a key pair. The VPS therefore needs no inbound port.
  It only needs to reach Core.
- **How each Periphery reaches Core:**
  - The VM's own Periphery uses `http://127.0.0.1:9120`, so it keeps working while
    Traefik is down.
  - The VPS uses a private link (WireGuard/Tailscale) and Core's published port
    on the VM's **private-link IP only** (`<wg-ip>:9120:9120`, never `0.0.0.0`).
  - Don't publish Core to the internet for this.

## Key compatibility details

1. **Keep the compose project name.** Portainer deploys stack `foo` as compose
   project `foo`. Give the Komodo Stack the same name, or set `project_name`, so
   `-p foo` reuses `foo_data` and the other volumes. Komodo shows a matching
   running project as *Running* before it has ever deployed it. That only proves
   the name matches, not that the config does, so check it (Phase 2).
2. **`stack.env`.** Set `env_file_path = "stack.env"` on each Stack. Komodo writes
   the Stack's `environment` to `<run_directory>/stack.env` before each deploy, and
   **replaces** the tracked file. The tracked files are placeholders, apart from
   **immich**: `docker/immich/stack.env` holds literal settings
   (`IMMICH_METRICS=true`, `IMMICH_IGNORE_MOUNT_CHECK_ERRORS=true`), and immich's
   labels also use `$HOST` and `$EXTERNAL_HOST`. Copy all of them into immich's
   Komodo environment. Traefik's `BASIC_AUTH` contains `$` characters. Check that it
   still renders correctly (Phase 2).
3. **Secrets.** Move the Portainer stack env values into Komodo **Variables /
   Secrets**, and reference them as `[[NAME]]` in each Stack's environment. Shared
   values such as `DOMAIN` become one global variable.
   - Values that differ per stack need their own Komodo names, while the compose
     variable name stays the same. For example, set `HOST=[[IMMICH_HOST]]` and
     `HOST=[[GHOST_HOST]]`. `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET` need the same
     treatment for freshrss, mealie and dawarich, and so does `DB_PASSWORD` for
     immich and grimmory. Postgres keeps the password it was created with, so a
     wrong value means the app can't log in to its database.
   - Single-quote values that contain `$`, such as
     `BASIC_AUTH='[[BASIC_AUTH]]'`. Otherwise Compose expands the `$` segments of
     the password hash.
4. **Git source.** `repo = ChristophWeigert/lab`, `branch = main`,
   `run_directory = docker/<service>`, and **`file_paths` set to the real
   filename**: either `docker-compose.yaml` or `docker-compose.yml`. Komodo
   defaults to `compose.yaml`, and the deploy fails if that file is missing. The
   repo is public, so no git account is needed.
5. **Image polling off.** Leave `poll_for_updates` and `auto_update` off. Renovate
   owns image updates.
6. **`DeployStackIfChanged` treats "never deployed by Komodo" as changed.** Any
   batch or scheduled deploy therefore needs an **explicit allowlist** of
   cut-over stacks, written as comma-separated names in `pattern`. Never use `*`.
   See Phase 4.

## mailcow on the Hetzner VPS

Add the VPS as a **Server only**. Do not create a mailcow Stack. Reasons:

- A Stack's *Execute* permission is exactly what allows Deploy, Restart, Pull and
  Destroy. You are an admin, so permissions don't protect you from a mis-click.
- A batch or scheduled deploy would run a full `compose up` on any Stack that
  Komodo has never deployed, including a read-only mailcow Stack.
- A files-on-host Stack lets you edit mailcow's compose files from the UI, and
  deleting a Stack can run `compose down`.

A Server alone still gives you CPU, RAM and disk stats, the container list and
container logs. On that Server:

- turn off **auto-prune**, so mailcow's images are left alone;
- don't use the Komodo terminal for routine work;
- give non-admin users only *Read* and *Logs* access.

Updates and backups stay in `ansible/mailcow/update.yaml` and
`mailcow-backup.yaml`, run from Semaphore.

Trade-off: Periphery is a root-level Docker agent on the mail server, and Core can
command it. Outbound key-pair auth with no open port keeps that exposure small,
but it is still new access to the most sensitive host. If you don't want that,
leave the VPS out. Nothing else in this plan depends on it.

## Migration phases

### Phase 0: inventory and backup (no changes)

1. Portainer → *Settings → Backup*: make a password-protected backup and store it
   off-host.
2. On the VM, record the current state: `docker compose ls`, `docker volume ls`,
   `docker network ls`, and
   `docker ps --format '{{.Names}}\t{{.Label "com.docker.compose.project"}}'`.
3. For each Portainer stack, record its source (git path or web editor), commit,
   GitOps setting, and env var names and values.
4. List containers that aren't in any Portainer stack, plus any registries,
   webhooks and other environments Portainer uses (the Homepage widget uses
   `env: 3`).
5. Check that the stateful volumes (Vaultwarden, Paperless, Immich, Authentik) are
   in a recent, **restorable** backup.

### Phase 1: install Komodo next to Portainer

1. Add `docker/komodo/docker-compose.yaml` (Core and MongoDB, pinned, on the
   `proxy` network with Traefik labels, and published on `127.0.0.1:9120`). Set
   these variables:
   - `KOMODO_LOCAL_AUTH=true`, because local login is off by default.
   - `KOMODO_INIT_ADMIN_USERNAME` and `KOMODO_INIT_ADMIN_PASSWORD`. Otherwise the
     first person to sign up becomes super-admin.
   - `KOMODO_DATABASE_ADDRESS=mongo:27017`, plus `KOMODO_DATABASE_USERNAME` and
     `KOMODO_DATABASE_PASSWORD` matching MongoDB's init credentials. Start from
     upstream's `compose/mongo.compose.yaml`. Drop its bundled `periphery` service
   and its `0.0.0.0` port.

   Start it with `docker compose --env-file compose.env up -d` from `docker/komodo`.
   Upstream's layout needs `compose.env` both as Core's `env_file` and for
   interpolation.
2. Check that the admin can log in through `ssh -L 9120:127.0.0.1:9120 <vm>`.
3. Install Periphery (systemd) on the VM with an onboarding key and
   `--core-address=http://127.0.0.1:9120`. The installer doesn't enable the service
   at boot, so run `sudo systemctl enable periphery`. Check that the Server shows
   **OK**.
4. Create the global Variables and Secrets from the Phase 0 export.

Portainer keeps running, and nothing changes for the existing stacks.

### Phase 2: add the stacks without deploying

For each stack, create a Komodo Stack with the settings above. **Don't deploy
it.** Komodo can only show the rendered config after a deploy, so render it
yourself before the cutover:

1. On the VM, check out the commit you intend to deploy.
2. Write the Stack's effective environment to `stack.env`.
3. Run
   `docker compose -p <project> -f <file> --env-file stack.env config`.
4. Compare the output against `docker inspect` of the running containers: images
   and digests, volume names, mounts, networks, labels, **environment**.
5. Fix any differences. A difference usually means a missing variable, or a repo
   that has drifted from what Portainer deployed.

Set the Stack's `commit` to the verified SHA for the first deploy, so a Renovate
merge in between can't change what goes live. Clear the pin after the cutover.

### Phase 3: cut over one stack at a time

Start with low-risk stateless stacks (freshrss, mealie, homepage), then the media
and *arr stacks, then the stateful ones (paperless, immich, vaultwarden), then
authentik, and **traefik last**:

1. In Portainer, **turn off GitOps auto-update** for the stack.
2. In Komodo, click **Deploy**. Compose recreates changed containers (expect a short restart) in the same project,
   with the same volumes and networks.
3. Check the service through Traefik, its logs, and its Uptime Kuma monitor.
4. **Never use Portainer's "Remove stack".** It tears down the compose project that
   Komodo now runs.

Before the authentik and traefik cutovers, check that you can log in to Komodo with
the local admin through `ssh -L 9120:127.0.0.1:9120 <vm>`.

**Before each cutover**, save a deployable copy of what Portainer is running now:

- the exact compose files from Portainer's deployed commit, or the editor text for
  web-editor stacks;
- Portainer's effective env file for that stack. For git stacks, Portainer writes
  this file at the root of its checkout.

Keep these files in their original layout, in one directory per stack. Immich
needs **two** env files:

- Portainer's root `stack.env`, passed to `--env-file`;
- `docker/immich/stack.env`, which its services load with `env_file:` from next to
  the compose file. `--env-file` doesn't satisfy that.

Test each saved copy, for every stack, with `docker compose ... config` before the
cutover.

Don't use the Phase 2 render for this, because it shows the new config. Also don't
rely on Portainer's git redeploy: it takes a ref, not a bare SHA, so redeploying
the branch could bring back the broken change.

**Rollback for one stack:**

1. Wait until the Phase 4 Procedure is idle, because Komodo rejects edits while it
   runs ("Procedure busy"). Then, in one save, turn off its schedule and remove the
   stack from its allowlist. If a run starts first, wait and retry the save.
2. Confirm that the Procedure and this stack are both idle.
3. Redeploy the saved copy under the same project:
   `docker compose -p <project> -f <saved file> --env-file <saved env> up -d`.
4. Turn the Procedure schedule back on, so the other stacks keep getting updates.
5. Turn Portainer GitOps back on only once its tracked ref points at a good
   config.

To remove the Komodo Stack afterwards, first clear its Server, then delete it.
Deleting a Stack that is still attached and running runs `compose down`.

### Phase 4: deploy on merge

Create a scheduled **Procedure** (for example every 15 min) that runs
`BatchDeployStackIfChanged` on an **explicit allowlist**: the names, comma-separated,
in `pattern`, containing only stacks that are already cut over. Never include
`komodo`, `portainer`, or anything on the mailcow Server. Add each stack to the
list after its Phase 3 cutover. Renovate automerges, so a merged change goes live
within one interval. That is the same as Portainer GitOps today.

### Phase 5: add the Hetzner VPS

1. Set up the private link. On the VM, set `net.ipv4.ip_nonlocal_bind=1` in sysctl,
   so Core can still start after a reboot if Docker comes up before the link does.
2. Add the `<wg-ip>:9120:9120` port to `docker/komodo`, and run
   `docker compose --env-file compose.env up -d` again.
3. Install Periphery with
   `--core-address=<private Core URL> --connect-as=mailcow --onboarding-key=O-...`,
   then run `sudo systemctl enable periphery`.
4. Turn off auto-prune on that Server. Don't add a Stack.

### Phase 6: decommission Portainer

1. Back up Komodo's MongoDB, Core's `/config/keys` and both Periphery keys.
   Test the restore once, and check that both servers reconnect. Take a final
   Portainer backup.
2. `docker compose -p <portainer project from Phase 0> down` (**without
   `-v`**). This stops Portainer only, and the stacks keep running.
3. Keep the `portainer_data` volume for about 30 days, then remove it.
4. Remove `docker/portainer/` and the Portainer mentions in `README.md`. Cancel the
   EE licence.

## Later (not part of this migration)

- Authentik OIDC login for Komodo (keep the local admin as a break-glass account).
- Replace Homepage's `portainer` widget with its built-in
  [`komodo` widget](https://gethomepage.dev/widgets/services/komodo/).
- Resource Sync (`komodo/*.toml` in this repo, with secrets kept as `[[NAME]]`
  references), or GitHub webhooks instead of the schedule.

## Risks

| Risk | Mitigation |
| --- | --- |
| Wrong project name or config creates empty volumes | Phase 0 inventory, and the Phase 2 rendered-config comparison before each deploy |
| Portainer and Komodo both deploy the same stack | Turn off Portainer GitOps before the Komodo deploy, and keep the Phase 4 allowlist |
| Scheduled job deploys mailcow or an uncut stack | mailcow is Server-only, and the Procedure uses an explicit allowlist |
| Locked out by a Traefik or Authentik change | Local admin over the `127.0.0.1:9120` SSH tunnel |
| Immich loses settings from `stack.env` | Copy the literals into the Komodo environment (detail 2). Later edits to immich's settings go into Komodo, not the repo file |

## Open questions

1. Is there already a private link (WireGuard/Tailscale) between the VM and the
   VPS?
2. Which Portainer stacks are git-backed with GitOps, and which use the web
   editor?
3. What do the Portainer environments other than `3` point at? Does the VPS run a
   Portainer agent?

## References

- Komodo: <https://komo.do/docs/intro>, <https://komo.do/docs/setup/connect-servers>,
  <https://komo.do/docs/deploy/compose>, <https://komo.do/docs/setup/backup>
- Releases (v2.0.0 outbound Periphery and key pairs, v2.3.4 latest):
  <https://github.com/moghtech/komodo/releases>
- Stack config: <https://docs.rs/komodo_client/latest/komodo_client/entities/stack/struct.StackConfig.html>
- Deploy-if-changed logic: <https://github.com/moghtech/komodo/blob/v2.3.4/bin/core/src/api/execute/stack.rs>
- Migration write-up: <https://blog.foxxmd.dev/posts/migrating-to-komodo/>
