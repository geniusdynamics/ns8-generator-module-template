# The generator contract

[`ns8-module-generator`](https://github.com/geniusdynamics/ns8-module-generator)
consumes this repository as its template. Changing these files or names can
break it.

## How the template is fetched

`config/config.go` of the generator sets:

```go
TemplateDir:    "template",
TemplateZipURL: "https://github.com/geniusdynamics/ns8-generator-module-template/archive/refs/tags/<tag>.zip",
```

The archive is downloaded into `template/`, then copied into the output
directory. A template change is only used by the generator after a new tag
(`v0.0.x`) is pushed and `TemplateZipURL` is updated to it - pin the tag, never
a branch, so a generator run is reproducible.

## Placeholders

`build-images.sh` keeps Go-template style placeholders that the generator
replaces:

| Placeholder | Replaced with |
| :--- | :--- |
| `{{ IMAGE_NAME }}` | the app name (`reponame`) |
| `{{ GITHUB_OWNER }}` | the GitHub org or user |
| `{{ IMAGES }}` | the space-separated images parsed from the Compose file |

Do not rename or remove them.

## What the generator changes

1. Every occurrence of the string `kickstart` in the copied tree is replaced by
   the app name (files, contents, unit names).
2. `imageroot/systemd/user/kickstart.service` and `kickstart-app.service` are
   **deleted** after the generated pod and service units are written. Keep
   them as the reference for the generated units.
3. `imageroot/actions/configure-module/10configure_environment_vars` is
   **appended to** with the environment handling of every Compose service:
   keep the file, executable, and ending with a newline.
4. `imageroot/etc/state-include.conf` is **appended to** with the env files and
   volumes: keep it.
5. `imageroot/bin/module-dump-state` and
   `imageroot/actions/restore-module/40restore_database` are **appended to**
   with the database dump/restore code: keep both, executable.
6. Git commits are made along the way in the output repository.

## What you can change freely

- UI sources, i18n, metadata.
- `docs/`, `README.md`.
- Workflows (keep the `Publish images` and `Test module` ones working).
- Any file the generator neither rewrites nor appends to (see the list above).

## Verifying a template change

1. `bash -n` every shell script, `python3 -m py_compile` every Python action.
2. Build the template as a module by hand (rename `kickstart`, or run the
   generator against a small Compose file) and install it on a test node.
3. Run the QEMU suite.
4. Tag the template and update the generator's `TemplateZipURL` in the same
   change set.
