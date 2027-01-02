# Vendored Helm charts

## Code Interpreter `codeapi` 0.3.3

- Official release: `v1.29.31` (commit `1ef292a7fb06bee7a7dffe925f489df5661024e1`)
- Package: <https://github.com/LibreChat-AI/code-interpreter/releases/download/v1.29.31/codeapi-0.3.3.tgz>
- Package SHA-256: `49dfde7af649556aba6cdc88663e5688117f423b5e942930976b4e70b4a14afd`
- Location: `vendor/codeapi-0.3.3/`

The directory is an unmodified extraction of the official package. The package vendors the Redis and MinIO subchart dependencies, allowing Argo CD to render it without running `helm dependency update`. Application values and encrypted secrets remain in `kubernetes/apps/codeapi/codeapi/`.

When upgrading, replace this directory with the new official packaged chart, update the provenance above, and review the application values and image pins.
