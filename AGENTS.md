# Homelab repo

## Docker images

Every `image:` in a compose file must be a pinned version tag **plus** its digest:

```yaml
image: ghcr.io/koenkk/zigbee2mqtt:2.14.2@sha256:addbfb08fcef2e4477de1535636118241e10d13e898fbe4d9faba8a4d7396311
```

- Never `latest`, never a bare tag, never a bare digest.
- Use the newest stable release tag, and look up the real multi-arch digest for that tag (e.g. `docker buildx imagetools inspect <image>:<tag>` and take the top-level `Digest:`). Never invent a digest.
- Renovate (`renovate.json5`, `config:best-practices`) keeps tag and digest up to date, so it only works if both are present.

## Checks and access

- Lint YAML exactly like CI (`.github/workflows/yaml-linter.yml`): run this in Docker from the repo root, in PowerShell (Git Bash rewrites `/w`):
  `docker run --rm -v "${PWD}:/w" -w /w --entrypoint sh cytopia/yamllint -c "yamllint -c .github/yamllint.yml ."`
- Check Compose files with `docker compose -f <file> config --quiet --no-interpolate --no-env-resolution`.
  This validates the structure without loading deployment secrets.
- Call the GitHub API with `gh api`, not bare `curl` to api.github.com: `gh` already has the login.
- SSH to the Docker host as `ssh docker-vm` (its `~/.ssh/config` alias), not `-i <path>`: the alias picks the right
  key and user, and agents can't read `~/.ssh`.
- Running `ansible-playbook` changes the live hosts, so leave it to the user (the deny rule also blocks
  `--syntax-check`). `.claude/settings.json` denies it, along with the two rules above and git commands that discard
  uncommitted work.
