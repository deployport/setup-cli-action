# Setup Deployport CLI

A GitHub Action that installs the [Deployport CLI](https://deployport.com) and adds it to the `PATH`
so subsequent steps in your job can run `deployport` commands.

## Usage

```yaml
- uses: deployport/setup-cli-action@v1
```

By default the latest release is installed. To pin a specific version:

```yaml
- uses: deployport/setup-cli-action@v1
  with:
    version: 0.10.2
```

### Full example

```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Deployport CLI
        uses: deployport/setup-cli-action@v1
        with:
          version: latest

      - name: Deploy
        run: deployport version
```

## Inputs

| Name      | Required | Default  | Description                                                        |
| --------- | -------- | -------- | ------------------------------------------------------------------ |
| `version` | No       | `latest` | Version of the Deployport CLI to install (e.g. `0.10.2`).          |

## Outputs

| Name      | Description                                        |
| --------- | -------------------------------------------------- |
| `version` | The version of the Deployport CLI that was installed. |

## How it works

The action runs the official installer (`https://get.deployport.com`), installs the binary into a
temporary directory on the runner, and appends that directory to `$GITHUB_PATH`. The CLI is then
available as `deployport` in every following step of the job.
