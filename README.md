# updater-terraform

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-terraform?label=version&color=blue)](https://github.com/SemRels/updater-terraform/releases/latest)
[![CI](https://github.com/SemRels/updater-terraform/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-terraform/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-terraform)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-terraform/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-terraform)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-terraform)](https://api.reuse.software/info/github.com/SemRels/updater-terraform)

Updates a Terraform variable that stores the application version.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-terraform`. semrel starts the binary and talks to it over the
semrel gRPC plugin protocol (see [Protocol](#protocol)). Install the binary in
`~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

This plugin speaks **only** the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
built on [hashicorp/go-plugin](https://github.com/hashicorp/go-plugin) with the
[semrel-api SDK](https://github.com/SemRels/semrel-api)). It requires a semrel
core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). It serves the
`FilesUpdaterPlugin` service; the release context (version, dry-run, ...)
arrives in the `ReleaseContext` of each call, and `args` from `.semrel.yaml`
arrive as its `config`.

The legacy env/stdout/exit-code protocol is no longer supported. Running the
binary directly prints a hint and exits with code `2`; `--version` prints the
plugin version.

## Installation

```sh
semrel plugin install @semrel/updater-terraform
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-terraform/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-terraform:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-terraform:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-terraform/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/updater-terraform"
    phase: pre-tag
    args:
      file: "variables.tf"
      variable: "app_version"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table (for example in your CI
environment) instead of using `args`; `args` take precedence over the
environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Optional | Path to the Terraform file to update. | variables.tf |
| `variable` | `SEMREL_PLUGIN_VARIABLE` | Optional | Terraform variable name to update. | app_version |

## Release context used

The plugin reads these fields of the gRPC `ReleaseContext` (not process
environment variables):

| Field | Description |
| --- | --- |
| `version` / `next_version` | Release version to write; a leading `v` is stripped. |
| `dry_run` | In dry-run mode the plugin returns a unified diff in the report and does not modify the file. |

## Testing locally

Call the plugin through semrel instead of running the binary directly:

```sh
# dry run: prints the diff, leaves the file untouched
semrel plugin call ./semrel-plugin-updater-terraform --phase pre-tag \
  --arg file=versions.tf --version 1.2.0 --dry-run

# real update
semrel plugin call ./semrel-plugin-updater-terraform --phase pre-tag \
  --arg file=versions.tf --version 1.2.0
```

## Example behavior

The plugin updates the default value of the configured Terraform variable to the
new release version.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-terraform/
