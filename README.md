# Luna Flow Profile
This is a profile for the [Luna Flow](https://github.com/Luna-Flow). Luna Flow is a MoonBit scientific computing ecosystem. It is a collection of tools and libraries for scientific computing and data analysis.

## Shared workflows

`.github/workflows/moon-publish.yml` publishes one MoonBit module to
mooncakes. Repositories call it instead of keeping their own copy:

```yaml
name: publish-package
run-name: publish ${{ inputs.release_version }} to mooncakes

on:
  workflow_dispatch:
    inputs:
      release_version:
        description: "Version to publish. Must exactly match moon.mod."
        required: true
        type: string
      dry_run:
        description: "Stop after moon publish --dry-run."
        type: boolean
        default: false

permissions:
  contents: read

concurrency:
  group: publish-package
  cancel-in-progress: false

jobs:
  publish:
    uses: Luna-Flow/.github/.github/workflows/moon-publish.yml@v1
    with:
      release_version: ${{ inputs.release_version }}
      dry_run: ${{ inputs.dry_run }}
    secrets: inherit
```

Inputs: `release_version` (required, must equal the version in `moon.mod`),
`module_dir` (default `.`), `dry_run` (default `false`; runs everything up to
and including `moon publish --dry-run`), `test_command` (default
`moon test --enable-coverage --frozen`), `prepare_command` (default empty: no
step; run after checkout and before the build, for example to stamp build
information into the sources that are published). The job runs in the caller's
`mooncakes` environment and reads the organisation secret `LUNA_MOONCAKE`.

Callers pin `@v1`, a moving tag that follows the latest compatible version
of the workflows here. Compatible changes (a fix, a new optional input) move
`v1`; a change that removes or renames an input, or changes what a caller
must pass, goes to a new tag `v2`.

## Issue templates

`.github/ISSUE_TEMPLATE/` holds the organisation's issue templates. GitHub
shows them in every repository of the organisation that has no
`.github/ISSUE_TEMPLATE/` directory of its own; a repository that keeps its
own directory uses only its own templates.
