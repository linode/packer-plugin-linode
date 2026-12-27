# AI Coding Agent Guidelines for packer-plugin-linode

## Priorities

- **Stay within scope.** Solve only the requested problem. Preserve unrelated
  behavior, keep tests focused, and remove unnecessary changes. Fix unrelated
  issues only when they block the requested work. Never edit during read-only
  reviews or diagnoses.
- **Favor simplicity and maintainability.** Write readable, well-structured
  code. Reuse existing functionality and avoid unnecessary abstractions,
  overengineering, and speculative features.
- **Suggest follow-ups in chat.** For unrelated, non-blocking issues, propose
  separate PRs or tickets in chat. Do not implement or open them unless asked.

## Local Checks

- For a focused unit test without installing the plugin, unset `PACKER_ACC` and
  run `go test -race -count=1 -v -run TestFlattenDisk ./builder/linode/`.
  Use `go test -race -count=1 ./datasource/image/` for the image data source.
- Use `env -u PACKER_ACC make unit-test` for the unit suite. The target does not
  filter out acceptance tests: any nonempty inherited `PACKER_ACC`, even `0`,
  enables them. It also runs `make dev`, which builds **and installs** the plugin.
  `make build` checks formatting and builds the binary without installing it.
- `make lint` runs the format check and golangci-lint. `make format` rewrites
  Go files with gofumpt; follow [the lint configuration](.golangci.yml) for
  imports and exclusions. `make deps` installs development tools.

## Live Acceptance Tests

- **`make test` runs both unit and acceptance tests.** Like `make acctest`
  and `make int-test`, it installs the plugin and sets `PACKER_ACC=1`.
  Acceptance tests require `LINODE_TOKEN` and can create billable instances and
  images. Obtain approval for provisioning and cleanup before running them.
- Keep the [acceptance guard](helper/acceptance/utils.go) in `*_acc_test.go`.
  To narrow an approved run, use `make acctest TEST=./builder/linode/` or
  select a test with `-run` after installing the intended build. Verify cleanup.

## Configuration and Generated Files

- Start with [builder config](builder/linode/config.go), [interface config](builder/linode/linode_interfaces.go),
  or the [image data source](datasource/image/data.go). Shared authentication
  and API URL settings live in [helper/common.go](helper/common.go); initialize
  clients through [helper/client.go](helper/client.go).
- Use snake_case `mapstructure` tags, `required:"true"` for required fields,
  and pointers where an explicit zero differs from omission. Field comments
  feed the generated docs. Accumulate validation errors in `Config.Prepare()`
  with `packersdk.MultiErrorAppend`.
- Include new config types in the appropriate `packer-sdc` generation directives.
  After changing structs, field comments, or other generator inputs, run
  `make generate` and review the generated source and web docs. The [Makefile](Makefile)
  installs the SDK-matched generator. Never hand-edit `*.hcl2spec.go` or
  generated `docs-partials/` files.
- Preserve the compatibility replacements for `xz` and `go-cty` in [go.mod](go.mod).

## Builder Steps and Tests

- [Builder.Run](builder/linode/builder.go) defines step order. Check downstream
  consumers of state bag keys and the cleanup path before changing a step.
  Implement both `Run` and `Cleanup`; use [helper.ErrorHelper](helper/error.go)
  to record failures consistently. Follow the [disk/config step](builder/linode/step_create_disk_config.go)
  for client access, state lookups, and conversion to Linode API types.
- Use same-package, table-driven unit tests with standard `testing` helpers.
  See [disk/config tests](builder/linode/step_create_disk_config_test.go) for
  validation errors and optional field coverage. Keep live scenarios separate
  as in [builder acceptance tests](builder/linode/builder_acc_test.go).

## Maintaining This File

If guidance is or becomes stale, report the evidence and propose a correction. Edit this file only with explicit user approval.
