# Portainer → Komodo migration plan

Status: done except Phase 5 (VPS). Phases 0–4 and 6 done on 2026-12-08: all stacks run on Komodo and Portainer is removed (#2240). Phase 0 and Phase 1 done on 2026-12-08 (Portainer backup,
VM and volume snapshots, Komodo Core and Periphery running, see #2236). No stack
freshrss was cut over the same day; see *Cutover log*.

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
  can restart that stack's containers, and its catch-up deploy can restart
  them again, so plan for a short restart of each service.

## Where to start

Per stack: Phases 2 and 3, and adding the stack to the Phase 4 allowlist.
Once per git Source: turning off its polling (Phase 3 step 1). Everything else
happens once.

| Phase | Once or per stack | Restarts a service? |
| --- | --- | --- |
| 0: backups, env export, trigger list | once | no |
| 1: install Core, MongoDB and Periphery on the VM | once | no |
| 2: create the Komodo Stack and compare its rendered config | per stack, right before its cutover | no |
| 3: save a rollback copy, stop Portainer's triggers, deploy from Komodo | per stack | yes |
| 4: scheduled deploy Procedure | create once, then add each stack after its cutover | yes, whenever a merge changes an allowlisted stack |
| 5: add the VPS | once, any time after Phase 1 | Komodo Core only |
| 6: remove Portainer | once, after the last stack | no |

First session, in order:

1. **All of Phase 0.** If Proxmox can snapshot the VM, take one (open
   question 1).
2. **All of Phase 1.** Don't skip `systemctl enable periphery`, the SSH-tunnel
   login check, or turning off auto-prune on the VM Server. The git and
   `ghcr.io` accounts are only needed for the private-repo stacks.
3. **Pilot: freshrss.** One container, two named volumes (`freshrss_data`,
   `freshrss_extensions`), nothing else depends on it. Back up its volumes,
   then do Phases 2 and 3 in full, with one change, a **zero-change cutover**:
   1. Turn off the `lab` Source's polling and freshrss's triggers, and wait for
      any running sync.
   2. Only then read the SHA Portainer runs, from the
      `com.docker.compose.project.working_dir` label
      (`/data/compose/<id>/<sha>/...`). If the stack's containers show different
      SHAs, take the newest, and let the Phase 2 diff against **every** running
      container prove it. Resolve any mismatch before going on.
   3. Pin the Stack's `commit` to it, and do the Phase 2 render against that
      SHA. The compose file is then the one already running, so it should
      differ only in Compose's own labels (`working_dir`, config and env file
      paths). Fix any environment difference before deploying.
   4. Turn off the Stack's `auto_pull` (on by default) for this deploy, so a
      moving tag isn't pulled fresh. Check that each local tag's image ID
      equals the running container's; if not, this deploy is an update. Use
      the step-2 SHA for the rollback copy (praxisnotiz: the 0.5.0 commit). Deploy and check.
4. **Catch up.** Take the current head of the Stack's branch, review what
   changed since the pinned SHA, and re-run the Phase 2 render if it is more
   than image tags. Pin that reviewed SHA, turn `auto_pull` back on (not for local builds or
   unpinned tags), **Deploy**,
   and check again. Then clear the pin.
5. **Phase 4:** create the Procedure with `pattern = freshrss`.
6. Every later stack repeats steps 3–4, then gets appended to the Procedure's
   `pattern`. Differences:
   - Private-repo stacks: turn off **their own** Source. Read the SHA from their
     checkout under `portainer_data/_data/compose/<id>/` (or compare against the
     files there).
   - hermes: use `feat/hermes`, not `main`.
   - adguardhome and mqtt: no SHA, pin or catch-up, and leave `auto_pull` off
     (their tags are unpinned). Render the editor text. If open question 4
     moves them into the repo first, treat them like lab stacks.
   - cliproxy-dashboard and praxisnotiz build locally, so every deploy rebuilds
     and their cutover is never zero-change. Keep `auto_pull` off on both.
     praxisnotiz runs 0.5.0, but its source is at 0.6.0: pin and render the
     reviewed 0.6.0 commit for its first deploy, and keep the `:rollback`
     image, the saved 0.5.0 files and a volume backup for rollback. Skip the
     catch-up only if that commit is still the branch head. Either way, clear
     the pin once it checks out, then add it to `pattern`.

   Keep the window short: the other 26 lab stacks get no scheduled Portainer
   deploys while `lab` polling is off (Phase 3 step 1). Do a few stacks per
   session.

## Current state (inventoried on the VM, 2026-12-02)

| Item | Today |
| --- | --- |
| Docker VM | `portainer` (192.168.1.108). Ubuntu 22.04, 6 vCPU (Pentium Gold 8505, has AVX/AVX2, so current MongoDB runs), 31 GiB RAM, disk 76 % used (33 GB free on 2026-12-08). Docker 29.10.1, Compose v5.8.1 |
| Manager | Portainer **EE `:sts`**, run by hand from `/opt/portainer/compose.yaml`, not from the repo's `docker/portainer` file, which is unused and out of sync. One environment: `3` = `local` (the Homepage widget's `env: 3`). Daily Portainer backups at 02:00, but only inside its own volume |
| GitOps | Portainer polls git every **5 min** for 30 of its 32 stacks. Sources: `lab` (public), plus `website-katharina`, `prox-dashboard` and `praxisnotiz` (**private**). Six stacks also have a Portainer webhook, but no CI workflow calls any of them |
| Private link to VPS | **None.** No WireGuard, Tailscale, NetBird or ZeroTier. `ip_nonlocal_bind=0` |
| Ports | 9120, 8120 and 27017 are free |
| Data | Named volumes `<project>_<volume>`. Host binds: `/var/data/runtime/jellyfin`, `/mnt/grafana-provisioning`, `/dev`, `/run/udev`, `/dev/bus/usb`, and the docker socket. Three anonymous volumes (immich `/data`, influxdb `/etc/influxdb2`, mosquitto data and log) are empty today, but would be lost by a `compose down`, so **never** turn on `destroy_before_deploy` |
| mailcow | Hetzner VPS, `/opt/mailcow-dockerized`. Updated and backed up by `ansible/mailcow/*.yaml` from Semaphore. Not inventoried: no access |

### Stack map

The Komodo Stack name must equal the **project** column, or the Stack must set
`project_name` to it. Nine of these differ from the repo folder name.

| Project (Portainer stack) | Source | Compose path | Env names to move | Notes |
| --- | --- | --- | --- | --- |
| adguardhome | web editor | `docker-compose.yml` | DOMAIN | `adguard/adguardhome:beta`, unpinned. Not in repo |
| arrs | lab | `docker/arrs/docker-compose.yaml` | DOMAIN, SONARR/RADARR/READARR/LIDARR_APIKEY | `configarr` is crash-looping (pre-existing) |
| authentik | lab | `docker/authentik/docker-compose.yaml` | POSTGRES_USER/DB/PASSWORD, AUTHENTIK_SECRET_KEY, DOMAIN, EXTERNAL_DOMAIN | |
| birdnet-go | lab | `docker/birdnet-go/docker-compose.yaml` | DOMAIN | |
| **books** | lab | `docker/grimmory/docker-compose.yaml` | DATABASE_URL, DB_PASSWORD, MYSQL_ROOT_PASSWORD, DOMAIN | |
| cliproxy-dashboard | prox-dashboard (private) | `docker-compose.yml` | PROX_MGMT_KEY, DOMAIN | `build: .`, so needs `run_build` |
| **cliproxyapi** | lab | `docker/cli-proxy-api/docker-compose.yaml` | DOMAIN, MANAGEMENT_PASSWORD | |
| cloudflared | lab | `docker/cloudflared/docker-compose.yaml` | TUNNEL_TOKEN | |
| dawarich | lab | `docker/dawarich/docker-compose.yaml` | DOMAIN, OIDC_CLIENT_ID/SECRET, OIDC_ISSUER, OIDC_REDIRECT_URI, ALLOW_EMAIL_PASSWORD_REGISTRATION | |
| esphome | lab | `docker/esphome/docker-compose.yaml` | DOMAIN | |
| evcc | lab | `docker/evcc/docker-compose.yaml` | DOMAIN, HEALTHCHECK | |
| freshrss | lab | `docker/freshrss/docker-compose.yaml` | DOMAIN, OIDC_CLIENT_ID/SECRET, OIDC_PROVIDER_METADATA_URL | |
| **gethomepage** | lab | `docker/homepage/docker-compose.yaml` | DOMAIN, HOMEPAGE_ALLOWED_HOSTS, 19 × HOMEPAGE_VAR_* | |
| **ghost-christophweigertcom-stack** | lab | `docker/ghost/docker-compose.yaml` | DOMAIN, DOMAIN_GHOST, HOST, MAIL_HOST/PASS/USER/PORT/FROM | |
| hermes | lab, branch **`feat/hermes`** | `docker/hermes/docker-compose.yaml` | DOMAIN, HERMES_OIDC_CLIENT_ID, HERMES_OIDC_ISSUER | Not on `main` |
| homelable | lab | `docker/homelable/docker-compose.yaml` | DOMAIN, HOMELABLE_SECRET_KEY, HOMELABLE_PASSWORD_HASH, HOMELABLE_SCANNER_RANGES, UNIFI_API_KEY | Added 2026-12 |
| immich | lab | `docker/immich/docker-compose.yml` | DB_PASSWORD, DB_HOSTNAME, DB_USERNAME, DB_DATABASE_NAME, REDIS_HOSTNAME, DOMAIN, TYPESENSE_API_KEY, EXTERNAL_DOMAIN, HOST, EXTERNAL_HOST | Plus `docker/immich/stack.env` literals |
| jellyfin | lab | `docker/jellyfin/docker-compose.yaml` | DOMAIN | |
| mealie | lab | `docker/mealie/docker-compose.yaml` | DOMAIN, SMTP_*, OIDC_*, OPENAI_API_KEY | |
| **monitoring** | lab | `docker/influxdb/docker-compose.yaml` | INFLUXDB_*, GRAFANA_USERNAME/PASSWORD, DOMAIN | |
| mqtt | web editor | `docker-compose.yml` | none | `eclipse-mosquitto:2`, unpinned. Not in repo |
| **paperlexx-ngx** | lab | `docker/paperless-ngx/docker-compose.yaml` | PAPERLESS_SECRET_KEY, DOMAIN, PAPERLESS_SOCIALACCOUNT_PROVIDERS, PAPERLESS_ALLOWED_HOSTS, PAPERLESS_CSRF_TRUSTED_ORIGINS, PAPERLESS_FILENAME_FORMAT_REMOVE_NONE, PAPERLESS_API_URL | The project name has a typo, but keep it: the volumes are `paperlexx-ngx_*` |
| praxisnotiz | praxisnotiz (private) | `compose.nas.yml` + `compose.nas.noauth.yml` | PRAXISNOTIZ_HOST, _AUTHENTIK_MIDDLEWARE, _TLS_ENTRYPOINT, _WORKER_TOKEN | `build: .`. Running image is 0.5.0, but the source is at 0.6.0 (drift) |
| **semaphoreui** | lab | `docker/semaphore/docker-compose.yml` | PASSWORD, ADMINPASSWORD, KEY, DOMAIN, SEMAPHORE_ADMIN_NAME/EMAIL | |
| sparkyfitness | lab | `docker/sparkyfitness/docker-compose.yaml` | DOMAIN, SPARKY_FITNESS_DB_PASSWORD, SPARKY_FITNESS_API_ENCRYPTION_KEY, BETTER_AUTH_SECRET | Added 2026-12. Its containers carry two different SHAs (see *Where to start* step 3) |
| traefik | lab | `docker/traefik/docker-compose.yaml` | DOMAIN, CF_DNS_API_TOKEN, BASIC_AUTH, EXTERNAL_DOMAIN, EMAIL | |
| **uptime-kuma** | lab | `docker/uptimekuma/docker-compose.yml` | DOMAIN | |
| vaultwarden | lab | `docker/vaultwarden/docker-compose.yml` | DOMAIN, ADMIN_TOKEN | |
| website-katharina | website-katharina (private) | `docker-compose.yml` | DOMAIN | `:main` tag with Portainer "force pull", so needs `auto_pull` |
| wmbusmeters | lab | `docker/wmbusmeters/docker-compose.yaml` | DOMAIN, MQTT_PASSWORD/USER/HOST/PORT | |
| **xpengtoolkit** | lab | `docker/xpeng/docker-compose.yaml` | XPENG_*, SOLVER_TOKEN, RENEW_TOKEN, HA_*, COMMAND_MODE, NAS_IP, NOTIFY_ON_SUCCESS | |
| zigbee2mqtt | lab | `docker/zigbee2mqtt/docker-compose.yaml` | DOMAIN | |

Bold rows run under a project name that differs from their repo folder.
`docker/unifi-mcp`, `docker/teamspeak` and `docker/floatplane-downloader` are in
the repo but not deployed.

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
4. **Git source.** Set each Stack's repo, branch, `run_directory` and
   `file_paths` from the stack map:
   - Lab stacks use `repo = ChristophWeigert/lab`, `branch = main` (`feat/hermes`
     for hermes), and `run_directory = docker/<folder>`.
   - `file_paths` must be the real filename. Komodo defaults to `compose.yaml`,
     and the deploy fails if that file is missing.
   - The three private repos need a Komodo **git account**: a fine-grained GitHub
     token with read-only access to `website-katharina`, `prox-dashboard` and
     `praxisnotiz`.
   - praxisnotiz takes both compose files in `file_paths`.
   - cliproxy-dashboard and praxisnotiz need `run_build = true` and
     `auto_pull = false`. Komodo documents that `auto_pull` fails on a locally
     built image.
     `DeployStackIfChanged` only diffs compose and `config_files`, so it misses
     a change to the build context alone. For cliproxy-dashboard, list its
     build inputs in `config_files`, each with `requires = "Redeploy"`. A plain
     path defaults to `None` and is ignored. For example:
     `{ path = "prox.py", requires = "Redeploy" }`, and the same for `Dockerfile`
     and `index.html`.
     praxisnotiz bumps its image tag in `compose.nas.yml` on every release, so
     the diff already catches its releases.
5. **Image polling.** Leave `poll_for_updates` and `auto_update` off, because
   Renovate owns image updates. The one exception is website-katharina: it deploys
   a moving `:main` tag, so keep `auto_pull` on (the default) on that Stack. Turn on
   `poll_for_updates` and `auto_update` **only after its Phase 3 cutover**.
   Otherwise Komodo's image poller can redeploy it while Portainer still owns
   it. Komodo checks for new images once a day by default, not every 5 min.
   - adguardhome and mqtt are web-editor stacks. Either move them into
     `docker/adguardhome` and `docker/mqtt` with pinned images first, or define them
     in the Komodo UI with the current compose text.
   - Add the `ghcr.io` login (Portainer has one) as a Komodo registry account.
     Set `registry_provider = ghcr.io` and that `registry_account` on the
     website-katharina Stack, because anonymous pulls of its image
     return 401. Image polling uses the host's own Docker login, so also run
     `docker login ghcr.io` as root on the VM, and check that
     `docker buildx imagetools inspect ghcr.io/christophweigert/website-katharina:main`
     works.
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
2. The inventory is already done (see *Current state* and *Stack map*). Before you
   start, re-run it to catch any changes: `docker compose ls`, `docker volume ls`,
   `docker network ls`, and
   `docker ps --format '{{.Names}}\t{{.Label "com.docker.compose.project"}}'`.
3. Export the env **values** for each stack. They live in Portainer's
   `portainer.db`, and the UI shows them per stack. They become Komodo Variables
   and Secrets. Keep this export out of git.
4. In the Portainer UI, record every trigger that can redeploy each stack: GitOps
   polling, webhooks and the git source interval. Phase 3 has to turn off all of
   them. My parse of `portainer.db` showed the source-level `5m` interval and six
   webhooks, but no per-stack polling flags, so confirm in the UI.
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
   **OK**. Turn off **auto-prune** on this Server until Phase 6. It is on by
   default, and its daily `image prune -a` would delete the `:rollback` images.
4. Create the global Variables and Secrets from the Phase 0 export.

Portainer keeps running, and nothing changes for the existing stacks.

**Done on 2026-12-08** (steps 1–3, #2236):

- Core `2.3.4` and MongoDB `8.0.38` run from `/opt/komodo` as compose project
  `komodo`. `compose.env` is generated on the VM, mode `600`, and the admin
  password is in it. Files from an unused 2025 Komodo attempt were moved to
  `/opt/komodo/old-2025`.
- Periphery `v2.3.4` (systemd, enabled) connects to `127.0.0.1:9120` as Server
  **`docker-vm`**. Its onboarding key was deleted after use. Auto-prune is off.
- Komodo created its default Procedures: *Backup Core Database* (01:00),
  *Global Auto Update* (03:00) and *Rotate Server Keys* (06:00). Global Auto
  Update only touches Stacks with `auto_update` on, so none yet.
- Step 4: Komodo's built-in Variables and Secrets (1Password can come later).
  123 variables were copied from `portainer.db` on the VM; only the three domain
  names are plain. Names that differ per stack got a prefix: `DB_PASSWORD`
  (`GRIMMORY_`, `IMMICH_`), `HOST` (`GHOST_`, `IMMICH_`), and `OIDC_CLIENT_ID` /
  `OIDC_CLIENT_SECRET` (`DAWARICH_`, `FRESHRSS_`, `MEALIE_`). Each stack's
  `NAME=[[VAR]]` environment, without values, is in
  `/opt/komodo/migration/env-map/<project>.env` on the VM.
- Phase 0 step 4: webhooks exist on arrs, birdnet-go, books, cliproxyapi,
  hermes and website-katharina. No stack has its own polling interval, only
  the Sources.

### Phase 2: add the stacks without deploying

For each stack, create a Komodo Stack with the settings above. **Don't deploy
it.** Komodo can only show the rendered config after a deploy, so render it
yourself before the cutover:

1. On the VM, check out the commit you intend to deploy.
2. Write the Stack's effective environment to `stack.env`.
3. Run
   `docker compose -p <project> -f <file> [-f <file2> ...] --env-file stack.env config`,
   with every file from `file_paths` in order. For praxisnotiz that is
   `compose.nas.yml`, then `compose.nas.noauth.yml`.
4. Compare the output against `docker inspect` of the running containers: images
   and digests, volume names, mounts, networks, labels, **environment**.
5. Fix any differences. A difference usually means a missing variable, or a repo
   that has drifted from what Portainer deployed.

For git-backed Stacks, set `commit` to the verified SHA for the first deploy, so a Renovate
merge in between can't change what goes live. After the cutover, deploy the
catch-up by hand (*Where to start* step 4), then clear the pin and add the stack
to the Phase 4 allowlist.

### Phase 3: cut over one stack at a time

Start with low-risk stacks with little state (freshrss, mealie, homepage), then the media
and *arr stacks, then the stateful ones (paperless, immich, vaultwarden), then
authentik, and **traefik last**:

1. In Portainer, **turn off every trigger** recorded in Phase 0 for the stack,
   including its webhook.
   - Portainer EE (2.45.4 here) polls per git *Source*, and each poll covers
     every stack linked to that Source. There is no per-stack switch. You can't
     repoint a stack to another Source, and "Detach from git" can't be undone.
     So turn off **Enable polling** on the stack's Source (`lab`, or its private
     repo's Source).
   - Do this before the first cutover from that Source, and leave it off for the
     whole migration window.
   - Trade-off for `lab`: stacks not yet cut over stop getting Renovate deploys.
     Either let merges wait and pick them up at each stack's catch-up deploy (see
     *Where to start*), pause Renovate automerge for the window, or redeploy
     those stacks by hand in Portainer. A hand redeploy changes the running SHA,
     so re-read it before that stack's cutover.
   - Wait until any Source sync that is already running has finished.
2. In Komodo, click **Deploy**. Compose recreates changed containers (expect a short restart) in the same project,
   with the same volumes and networks.
3. Check the service through Traefik, its logs, and its Uptime Kuma monitor.
4. **Never use Portainer's "Remove stack".** It tears down the compose project that
   Komodo now runs.

Before the authentik and traefik cutovers, check that you can log in to Komodo with
the local admin through `ssh -L 9120:127.0.0.1:9120 <vm>`.

**Before each cutover**, save a deployable copy of what Portainer is running now:

- The exact compose files from Portainer's deployed commit:
  - For lab stacks, Portainer has already deleted that checkout from disk. Take
    the SHA you pin (*Where to start* step 3), from the `com.docker.compose.project.working_dir` label
    (`/data/compose/<id>/<sha>/...`), and run
    `git show <sha>:docker/<folder>/<file>` in this repo.
  - The non-lab stacks and hermes still have their files under
    `portainer_data/_data/compose/<id>/`.
  - Web-editor stacks: copy the editor text.
- An env file built from the Phase 0 export of that stack's values.
- The running **image**, for stacks whose tag moves or is built locally
  (website-katharina, adguardhome, mqtt, cliproxy-dashboard, praxisnotiz). Run
  `docker tag <running image id> <name>:rollback` and point the saved compose at
  that tag. Otherwise rollback pulls or rebuilds the image that just failed.

Keep these files in their original layout, in one directory per stack. Immich
needs **two** env files:

- the exported values, passed to `--env-file`;
- `docker/immich/stack.env`, which its services load with `env_file:` from next to
  the compose file. `--env-file` doesn't satisfy that.

Test each saved copy, for every stack, with `docker compose ... config` before the
cutover. For praxisnotiz, also check that both saved files match the running
0.5.0 containers. Portainer's checkout may already be at 0.6.0; if so, recover
the files from the commit 0.5.0 was deployed from.

Don't use the Phase 2 render for this, because it shows the new config. Also don't
rely on Portainer's git redeploy: it takes a ref, not a bare SHA, so redeploying
the branch could bring back the broken change.

**Rollback for one stack:**

1. If the Phase 4 Procedure exists yet: wait until it is idle, because Komodo rejects edits while it
   runs ("Procedure busy"). Then, in one save, turn off its schedule and remove the
   stack from its allowlist. If a run starts first, wait and retry the save.
2. If the Stack has `auto_update` on (website-katharina), turn it off.
   Confirm that the Procedure (if it exists), any image auto-update, and this
   stack are all idle.
3. Redeploy the saved copy under the same project:
   `docker compose -p <project> -f <saved file> [-f <saved file2>] --env-file <saved env> up -d --no-build --pull never`.
   This matters for praxisnotiz: it sets `pull_policy: build`, so a plain `up -d`
   would rebuild over the `:rollback` tag. Before the cutover, check that each
   `:rollback` tag resolves to the running image's ID. If the failed deploy was
   an upgrade that may have migrated data (praxisnotiz 0.6.0), stop the stack
   and restore its volume backup before this step.
4. If the Procedure's schedule was on before step 1 and its allowlist still has
   stacks in it, turn it back on, so the other stacks keep getting updates. Never
   re-enable it with an empty `pattern`.
5. Leave the Source's polling off unless you abandon the migration. Turn it back
   on only after **every** stack on that Source is back under Portainer, out of
   the Phase 4 allowlist and free of Komodo automation, and every ref it tracks
   points at a good config. If you do turn it back on, check after the next merge that Portainer really redeployed the
   stack. Portainer bug #13258, open on 2.45 EE, can silently drop a stack's
   polling job.

To remove the Komodo Stack afterwards, first clear its Server, then delete it.
Deleting a Stack that is still attached and running runs `compose down`.

### Phase 4: deploy on merge

Create a scheduled **Procedure** that runs every 5 min, the same as Portainer's
polling today. It runs
`BatchDeployStackIfChanged` on an **explicit allowlist**: the names, comma-separated,
in `pattern`, containing only stacks that are already cut over. Never include
`komodo`, `portainer`, or anything on the mailcow Server. Add each stack to the
list after its Phase 3 cutover, its catch-up deploy and clearing its pin (git-backed stacks). Renovate automerges, so a merged change goes live
within one interval. That is the same as Portainer GitOps today.

### Phase 5: add the Hetzner VPS

1. Set up the private link. **None exists today**. Tailscale on both hosts is
   the least work. On the VM, set `net.ipv4.ip_nonlocal_bind=1` in sysctl,
   so Core can still start after a reboot if Docker comes up before the link does.
2. Add the `<wg-ip>:9120:9120` port to `docker/komodo`, and run
   `docker compose --env-file compose.env up -d` again.
3. Install Periphery with
   `--core-address=<private Core URL> --connect-as=mailcow --onboarding-key=O-...`,
   then run `sudo systemctl enable periphery`.
4. Turn off auto-prune on that Server. Don't add a Stack.

### Phase 6: decommission Portainer

1. Turn auto-prune back on for the VM Server if you want it. Back up Komodo's
   MongoDB, Core's `/config/keys` and both Periphery keys.
   Test the restore once, and check that both servers reconnect. Take a final
   Portainer backup.
2. `docker compose -p portainer down` (**without
   `-v`**). This stops Portainer only, and the stacks keep running.
3. Keep the `portainer_data` volume for about 30 days, then remove it.
4. Remove `/opt/portainer` on the VM, and `docker/portainer/` and the Portainer
   mentions in `README.md`. The repo file was never what ran. Cancel the
   EE licence.

## Cutover log

| Stack | Date | How | Notes |
| --- | --- | --- | --- |
| freshrss | 2026-12-08 | Removed in Portainer ("Remove stack"), then deployed from Komodo pinned to `04d63e2`, the commit Portainer ran | The named volumes `freshrss_data` and `freshrss_extensions` survived the removal. The render matched the running container exactly. No catch-up needed (`docker/freshrss` unchanged up to `main`). Deploy log masks the secrets. Added to `deploy-on-merge` (every 5 min, `pattern = freshrss`) |
| mealie | 2026-12-08 | Same, pinned to `81108cc` | Render matched. No catch-up needed. **Portainer's removal finished after Komodo's deploy and destroyed the new container**; redeployed from Komodo 4 min later, healthy |
| gethomepage | 2026-12-08 | Same, pinned to `8b5c0fb` | Render matched. Same race as mealie, same fix. `HOMEPAGE_ALLOWED_HOSTS` holds `$DOMAIN` and must stay unquoted |
| jellyfin, arrs, esphome, birdnet-go, evcc, wmbusmeters, zigbee2mqtt, xpengtoolkit, homelable, cliproxyapi, books, ghost-christophweigertcom-stack, sparkyfitness, dawarich | 2026-12-08 | Scripted: render check, Portainer API delete, Komodo deploy | All renders matched (several stacks had containers on up to 7 different SHAs; the newest was pinned). No catch-up needed. About 30–60 s down each |
| semaphoreui, uptime-kuma, cloudflared, hermes (`feat/hermes`), paperlexx-ngx, vaultwarden, authentik, traefik | 2026-12-08 | Scripted, refined: Portainer **detach from git → stop → delete**, check named volumes, Komodo deploy, 60 s health and same Traefik HTTP codes | About 6 s down each. Komodo was unaffected by the Traefik and Authentik restarts (Periphery uses `127.0.0.1`) |
| mqtt, adguardhome | 2026-12-08 | Same, as UI-defined Komodo Stacks with Portainer's exact compose text | Images still unpinned (`eclipse-mosquitto:2`, `adguard/adguardhome:beta`); `auto_pull` off. mqtt's two anonymous volumes were empty |

| monitoring | 2026-12-08 | Scripted, refined | The anonymous `/etc/influxdb2` volume (image `VOLUME`) was empty and unused (`INFLUX_CONFIGS_PATH` points elsewhere) |
| immich | 2026-12-08 | Scripted, refined, with `env_file_path = "komodo.env"` | The anonymous `/data` volume (image `VOLUME`) was empty. Komodo writes its own `komodo.env`, so the repo's `stack.env` (loaded by `env_file:`) stays intact: the containers keep `IMMICH_METRICS` etc. and don't get `HOST`/`EXTERNAL_HOST`. #2237 pins `IMMICH_MEDIA_LOCATION` |

| website-katharina | 2026-12-08 | Scripted, refined; git account + `ghcr.io` registry account | Running image equalled the local `:main`. Re-tagged `:rollback` first. After the cutover `auto_pull`, `poll_for_updates` and `auto_update` are on (replaces Portainer's force pull) |
| praxisnotiz | 2026-12-08 | Scripted, refined; `run_build`, both compose files | The 0.5.0 drift was gone: it already ran 0.6.0 (`b1f7d49`). Rebuilt from that commit; old image kept as `praxisnotiz-app:rollback`. **Still pinned and not in `deploy-on-merge`**: `main` has the 0.7.0 release, which is an app upgrade to deploy deliberately |
| cliproxy-dashboard | 2026-12-08 | Removed from Portainer (detach, stop, delete), **not ported** | Volume `cliproxy-dashboard_prox_data` kept |

| praxisnotiz 0.7.0 | 2026-12-08 | Komodo deploy pinned to the release tag `v0.7.0` (`92d91b3`), then unpinned and added to `deploy-on-merge` | Volume backup and `praxisnotiz-app:rollback-0.6.0` first. Running, no restarts, HTTP 200, no errors in the log. The newer unreleased commit `028281d` changes no compose file, so it isn't deployed until the next release |

**Phase 6, 2026-12-08:** Portainer shut down; container, `portainer_data`
volume (deleted right away, not kept 30 days, on request), image and
`/opt/portainer` removed. The Portainer backup exported at the start is the only
copy left. Repo cleanup in #2240. Remaining: Phase 5 (VPS).

**Shared `lab` Repo, 2026-12-08:** the 26 lab stacks on `main` use the Komodo
Repo `lab` as `linked_repo` (one checkout, `/etc/komodo/repos/lab`); hermes keeps
its inline `feat/hermes` config. Each switch was checked: the refreshed remote
files equalled the deployed files. Known risk, accepted: `BatchDeployStackIfChanged`
deploys changed stacks in parallel and Periphery doesn't lock the shared
checkout, so a merge that changes several lab stacks can fail some deploys
(`index.lock`). If that happens, remove `/etc/komodo/repos/lab/.git/index.lock`
and re-run `deploy-on-merge`. The old per-stack checkouts under
`/etc/komodo/stacks/` are unused and can be deleted.

Lessons:

- A stack that uses `env_file: stack.env` must not let Komodo overwrite that
  file: set `env_file_path` to another name (e.g. `komodo.env`). Only immich does
  this. The render check also compares in the other direction now, so a
  variable the running container has but the new config would drop is flagged.
- Portainer EE's "Detach from git" is `DELETE /api/gitops/workflows/<WorkflowID>/detach`
  (each stack has its own workflow). Stop is `POST /api/stacks/<id>/stop?endpointId=3`.
- Don't start the Komodo deploy when the containers disappear. Portainer's
  removal can still be running and will destroy the new containers. Remove the
  stack through Portainer's API (`DELETE /api/stacks/<id>?endpointId=3`, with an
  access token), wait for that call to return, then deploy from Komodo.
- `docker compose config` prints a literal `$` as `$$`. Undo that before
  comparing the render with a running container. Whether a value with `$` needs
  single quotes is decided per value by that comparison, not by a blanket rule.

Portainer's "Remove stack" kept the named volumes here. Removing a stack from
Portainer instead of turning off the `lab` Source's polling avoids pausing the
other lab stacks, at the cost of a few minutes' downtime between removal and
the Komodo deploy. Anonymous volumes (immich, influxdb, mosquitto) would still
be lost, so don't use it for those stacks.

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

Answered by the VM inventory:

- There is no private link.
- 30 stacks are git-backed with 5-min polling, and two (adguardhome, mqtt) use
  the web editor.
- `env: 3` is the only environment (`local`).

Still open:

1. **VM backups.** Nothing on the VM backs up volumes; only Portainer backs up
   itself. Is the VM covered by Proxmox `vzdump` or PBS? The SSH key here doesn't
   open the Proxmox host, so I couldn't check.
2. Does the VPS run a Portainer agent? It wasn't inventoried, because there is no
   access.
3. Before the cutover, move `hermes` to `main`, or keep tracking `feat/hermes`?
4. Before the cutover, move adguardhome and mqtt into the repo with pinned images?

## References

- Komodo: <https://komo.do/docs/intro>, <https://komo.do/docs/setup/connect-servers>,
  <https://komo.do/docs/deploy/compose>, <https://komo.do/docs/setup/backup>
- Releases (v2.0.0 outbound Periphery and key pairs, v2.3.4 latest):
  <https://github.com/moghtech/komodo/releases>
- Stack config: <https://docs.rs/komodo_client/latest/komodo_client/entities/stack/struct.StackConfig.html>
- Deploy-if-changed logic: <https://github.com/moghtech/komodo/blob/v2.3.4/bin/core/src/api/execute/stack.rs>
- Migration write-up: <https://blog.foxxmd.dev/posts/migrating-to-komodo/>
