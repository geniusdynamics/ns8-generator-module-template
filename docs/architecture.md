# Module architecture

This template is a complete NS8 module: a rootless Podman pod managed by
systemd user units, a Vue UI, and the standard action set.

## Pod and units

```
imageroot/systemd/user/
├── kickstart.service        # the pod: creates it, publishes the TCP port
└── kickstart-app.service    # the application container(s)
```

- `kickstart.service` runs `podman pod create --publish 127.0.0.1:${TCP_PORT}:<port>`
  and starts the pod. `TCP_PORT` is allocated by NS8 from
  `org.nethserver.tcp-ports-demand` (see `build-images.sh`).
- Every container unit is bound to the pod (`BindsTo=`, `After=`) and joins it
  with `--pod-id-file %t/kickstart.pod-id`.
- Only Traefik-facing ports are published on `127.0.0.1`. Internal services
  talk over the pod network.

## Actions

| Action | Files | Purpose |
| :--- | :--- | :--- |
| `create-module` | `10configure_environment_vars` | first start |
| `configure-module` | `01Hostname_validation`, `10configure_environment_vars`, `20configure_traefik`, `80start_services` | settings, Traefik route, restart |
| `get-configuration` | `20read` | what the UI reads (never secrets) |
| `destroy-module` | `20destroy` | delete the route, clean public services |
| `restore-module` | `06copyenv`, `40restore_database`, `50traefik`, `80start_services` | restore from Restic |
| `clone-module` | `50traefik` | duplicate the instance |

`configure-module` is the single source of truth: restore and clone call it
again with the saved values (and Let's Encrypt off, because the DNS name may not
point to the new node yet).

## State and backup

- `state/` holds the environment and secrets of the instance (0600 files).
- `imageroot/etc/state-include.conf` lists what Restic saves: state files and
  named volumes.
- `imageroot/bin/module-dump-state` runs before Restic (dump the database
  here), `module-cleanup-state` after it (remove the temporary dump).

## Mail smarthost

`imageroot/bin/discover-smarthost` reads the cluster SMTP smarthost into
`state/smarthost.yml`/`smarthost.env` at start; the `smarthost-changed` event
reloads the services. Do not hardcode SMTP settings.

## Traefik

`configure-module/20configure_traefik` saves the route settings in the
environment and calls the `traefik@node` `set-route` action. `destroy-module`
deletes the route. `http2https` and `lets_encrypt` are per-instance settings.

## UI

`ui/` is a Vue 2 + Carbon application (`@nethserver/ns8-ui-lib`): Settings and
Status pages, i18n under `ui/public/i18n/`, metadata in
`ui/public/metadata.json`. `build-images.sh` builds it into `ui/dist`, embedded
in the module image.

## Testing

`tests/kickstart.robot` runs inside a QEMU NS8 node: install, configure, read
back, check the web UI (and screenshots), remove. `test-module.sh` runs it
locally in the Robot container.

## References

- NS8 developer manual: <https://nethserver.github.io/ns8-core/>
- Module tutorial: <https://nethserver.github.io/ns8-core/modules/new_module/>
- Agent skills for advanced modules:
  <https://github.com/geniusdynamics/ns8-agent-skills>
