# NS8 Module - Architecture Guide

This template is the starting point of an NS8 module: a rootless Podman pod
managed by systemd user units, a Vue UI, and the standard action set. Read
this file before changing anything.

## Where things live

| Area | Path | Guide |
| :--- | :--- | :--- |
| Backend (actions, events, units, backup) | `imageroot/` | the sections below |
| Frontend (Vue 2, Vuex, Carbon, `ns8-ui-lib`) | `ui/` | the sections below |
| Packaging and CI | `build-images.sh`, `.github/workflows/` | the sections below |
| Architecture and the generator contract | `docs/` | `docs/architecture.md`, `docs/generator.md` |

## Backend rules

- Actions are numbered executable scripts in `imageroot/actions/<action>/`:
  they read JSON on stdin and run in order (`10...`, `20...`, `80...`).
- `configure-module` is the single source of truth: restore and clone call it
  again with the saved values, and Let's Encrypt off.
- Env files in `state/` are written with `agent.write_envfile`; secrets are
  `0600`, generated idempotently (read first, generate only what is missing),
  never stored in Redis.
- Units get their settings through `EnvironmentFile=%S/state/...`; a variable
  in a systemd `EnvironmentFile` is **not** automatically in the container -
  forward it with `--env=NAME` or `--env-file=`.
- Every service is restarted explicitly after a configuration change (the pod
  and each of its containers).
- `imageroot/etc/state-include.conf` lists everything Restic backs up. A new
  persistent file or volume must be added there.
- Do not use `sudo`/`su`: the module runs rootless.
- Message the SMTP smarthost through `discover-smarthost`, never hardcode it.

## Frontend rules

- Vue 2 + `@carbon/vue` + `@nethserver/ns8-ui-lib` (follow the existing
  `ui/package.json`).
- Backend calls only through the `TaskService` mixin
  (`createModuleTaskForApp`) and its task events; never `fetch` directly.
- Never display a secret in the UI.
- Every string is a key in `ui/public/i18n/en/translation.json`.
- `yarn build` and `yarn lint` must pass; `ui/dist` is built by CI.

## Images and versions

- Runtime images are declared in `build-images.sh` with
  `org.nethserver.images`, always pinned to a full version tag.
- Never invent a tag: verify it on the registry first.
- Renovate opens the update pull requests; do not use floating tags.

## Testing

- `tests/` holds the Robot Framework suite run by the QEMU CI.
- Run it locally with `./test-module.sh <node addr> <image url>`.
- Validate a generated module with the skills gate:
  `node scripts/ns8-gate.mjs --root <module> --strict`.

## Generator contract

If this template is consumed by `ns8-module-generator`, keep the placeholders
in `build-images.sh` and the unit files it deletes: see `docs/generator.md`.

## Further reading

- NS8 developer manual: <https://nethserver.github.io/ns8-core/>
- NethServer agent skills: <https://github.com/NethServer/agents>
- Genius Dynamics advanced skills:
  <https://github.com/geniusdynamics/ns8-agent-skills>
