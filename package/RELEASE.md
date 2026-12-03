# Release Notes

## Security

- Rebuild releases with the pinned Go 1.26.11 toolchain so shipped binaries
  include the current Go standard-library security fixes.

## Features

- `--file` now reads the `AUX4_CONFIG_FILE` environment variable. Point it at a
  `config.yaml` once — for example an S3-synced config on a cloud VM — instead of
  passing `--file` on every call. Precedence stays argument > env > default.
