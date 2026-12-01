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
  `docker run --rm -v "${PWD}:/w" -w /w --entrypoint sh cytopia/yamllint -c "find . -type f -name '*.yaml' -o -name '*.yml' ! -path './ansible/*' -exec yamllint {} +"`
- Call the GitHub API with `gh api`, never bare `curl` to api.github.com.
- SSH to the Docker host with its `~/.ssh/config` alias, never `-i <path>`.
