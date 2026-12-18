# Review instructions

Failure in this repo means a home service goes down or loses its data: a merged compose or env change redeploys the
stack right away (Komodo deploy-on-merge), or a secret lands in this public repo. That's always Important.

- A claim about behavior needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- When a compose file changes, check that volumes and bind paths still point at the existing data, every image has a
  pinned tag plus digest, and secrets come from env files or Komodo variables, never literals.
- Skip lockfiles, generated code, and checks covered by CI (`ansible-lint`, `yamllint` outside `ansible/`,
  and Compose structure). Review deployment variables and env files yourself. CI skips interpolation and env resolution.
- Style and naming are a Nit. Report five of those at most.
