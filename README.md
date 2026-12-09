# ns8-generator-module-template

The NethServer 8 module template used by
[`ns8-module-generator`](https://github.com/geniusdynamics/ns8-module-generator)
and usable by hand. It is a complete NS8 module skeleton: a rootless Podman pod
behind Traefik, a Vue UI, `configure-module` / `get-configuration` /
`destroy-module` / restore and clone actions, backup hooks, and the QEMU Robot
test suite.

Related projects:

- [`ns8-module-generator`](https://github.com/geniusdynamics/ns8-module-generator) -
  the Go CLI that fills this template from a Docker Compose file.
- [`ns8-agent-skills`](https://github.com/geniusdynamics/ns8-agent-skills) -
  Agent Skills for advanced NS8 module work (SSO, OpenBao, clustering,
  multi-site, mail, observability, publishing).
- [`NethServer/agents`](https://github.com/NethServer/agents) - the official
  NethServer baseline skills.

## Use it with the generator

The generator downloads a tagged archive of this repository, copies it into
the output directory, renames every `kickstart` occurrence to your app name,
generates one systemd unit per Compose service, and appends the backup/restore
code for the database it detects. See [docs/generator.md](docs/generator.md)
for the exact contract: placeholders, files it edits, and files it deletes.

## Use it by hand

1. Create a repository from this template (or clone it) and name it with the
   `ns8-` prefix: `ns8-mymodule`. Do not end a module name with a number.
2. Rename the template references:

   ```bash
   modulename=$(basename "$(pwd)" | sed 's/^ns8-//')
   git mv imageroot/systemd/user/kickstart.service imageroot/systemd/user/${modulename}.service
   git mv imageroot/systemd/user/kickstart-app.service imageroot/systemd/user/${modulename}-app.service
   git mv tests/kickstart.robot tests/${modulename}.robot
   sed -i "s/kickstart/${modulename}/g" $(find .github/ * -type f)
   git commit -a -m "Repository initialization"
   ```

3. Replace this README with your module documentation and read
   [docs/architecture.md](docs/architecture.md).
4. Adjust `.github/workflows` (the image name in `clean-registry.yml`, the UI
   test strategy in `test-module.yml`).

## Install

```bash
add-module ghcr.io/<owner>/<module>:latest 1
```

It returns the instance id, for example:

```json
{"module_id": "mymodule1", "image_name": "mymodule", "image_url": "ghcr.io/<owner>/mymodule:latest"}
```

## Configure

```bash
api-cli run configure-module --agent module/mymodule1 --data - <<'EOF'
{
  "host": "mymodule.example.org",
  "http2https": true,
  "lets_encrypt": false
}
EOF
```

- `host`: the public FQDN of the module.
- `http2https`: redirect HTTP to HTTPS.
- `lets_encrypt`: request a Let's Encrypt certificate.

It starts the instance and creates the Traefik route.

## Get the configuration

```bash
api-cli run get-configuration --agent module/mymodule1
```

## Uninstall

```bash
remove-module --no-preserve mymodule1
```

## Debug

```bash
runagent -m mymodule1 env        # the module environment
runagent -m mymodule1            # a shell as the module user
podman ps                       # the pod and its containers
podman logs mymodule-app        # a container log
podman exec -ti mymodule-app sh  # a shell in the container
```

## Testing

The `Test module` workflow runs the Robot Framework suite in `tests/` on a QEMU
NS8 cluster after `Publish images` builds the images. Run it locally with
`./test-module.sh <node address> <image url>` (see the
[ns8-github-actions README](https://github.com/NethServer/ns8-github-actions/blob/v1/README.md#running-tests-locally)).

## UI translation

Translated with [Weblate](https://hosted.weblate.org/projects/ns8/). To set it
up, add the GitHub Weblate app to the repository and register the repository in
the NS8 Weblate project.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
