# action-ncs-toolchain-publish

Composite GitHub Action to publish NCS toolchain bundle tarballs to Artifactory
and update `index-*.json` files used by nrfutil sdk-manager.

## Usage

```yaml
- uses: actions/download-artifact@v7
  with:
    pattern: ncs-toolchain-*
    merge-multiple: true
    path: bundles

- uses: nrfconnect/action-ncs-toolchain-publish@main
  with:
    bundles-path: bundles
  env:
    CI_FILES_NORDICSEMI_USER: ${{ secrets.COM_NORDICSEMI_FILES_USERNAME }}
    CI_FILES_NORDICSEMI_TOKEN: ${{ secrets.COM_NORDICSEMI_FILES_PASSWORD }}
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `bundles-path` | Yes | — | Directory containing `ncs-toolchain-*.tar.gz` files |
| `upload-index-artifact` | No | `true` | Upload index JSON files as a workflow artifact |
| `index-artifact-name` | No | `ncs-toolchain-index` | Artifact name when upload is enabled |

## Workflow artifacts

When `upload-index-artifact` is `true` (default), the action uploads
`index-*.json` and `backup_index-*.json` from the job working directory.
Missing files are ignored (e.g. when no bundles were published).

## Environment

| Variable | Required | Description |
|----------|----------|-------------|
| `CI_FILES_NORDICSEMI_USER` | Yes | Artifactory user |
| `CI_FILES_NORDICSEMI_TOKEN` | Yes | Artifactory token/password |

Updated index files (`index-*.json`, `backup_index-*.json`) are written to the
workflow job working directory (repository root).
