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
    version: 0.51.0
```

## Create a machine from a workflow, with no stored key

GitHub signs a token for each job. The CLI exchanges it for temporary Deployport credentials, so your
repository stores no secret.

### Set up once

1. In the console, open **IAM > OIDC Providers** and add **GitHub Actions**. Keep the name
   `github-actions` and the audience `iam.deployport.io`.

2. In **IAM > Trust Policies**, create the policy that says which workflow may use the role. This one
   allows the `main` branch of `acme/web`:

   ```json
   {
     "name": "acme-web-main",
     "principal": "iam:OIDCProvider(github-actions)",
     "statements": [
       {
         "effect": "allow",
         "constraints": [
           "github-actions:repository(acme/web) github-actions:ref(refs/heads/main)"
         ]
       }
     ]
   }
   ```

3. Save what the role may do as `acme-ci.json`. This one covers machines whose name starts with
   `acme-ci-`, in the worker pool `ci`:

   ```json
   {
     "name": "acme-ci",
     "statements": [
       {
         "effect": "allow",
         "actions": ["machinery:Create"],
         "resources": ["machinery:WorkerPool(ci).Machine(acme-ci-*)"]
       },
       {
         "effect": "allow",
         "actions": ["machinery:Get", "machinery:Destroy"],
         "resources": ["machinery:Machine(acme-ci-*)"]
       },
       {
         "effect": "allow",
         "actions": ["machinery:Run", "machinery:Get"],
         "resources": ["machinery:Machine(acme-ci-*).CommandRun(*)"]
       },
       {
         "effect": "allow",
         "actions": ["machinery:Open"],
         "resources": ["machinery:Machine(acme-ci-*).Session(ssh)"]
       }
     ]
   }
   ```

4. Create the role and attach the policy:

   ```sh
   deployport iam roles create acme-ci
   deployport iam identity-policy create --file acme-ci.json
   deployport iam roles policies attach --role acme-ci --policy acme-ci
   ```

5. Open the role in the console and attach `acme-web-main` under **Trust Policies**.

### The workflow

It creates a machine, runs `test.sh` on it, and destroys it, even when the script fails.

```yaml
name: Test on a machine
on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

env:
  MACHINE: acme-ci-${{ github.run_id }}-${{ github.run_attempt }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: deployport/setup-cli-action@v1

      - name: Authenticate
        run: deployport github authenticate --drn "account(acme) iam:Role(acme-ci)" --region us-east-2

      - name: Create a machine
        run: deployport machinery create --name "$MACHINE" --worker-pool ci

      - name: Run a script on it
        run: deployport machinery commands run "$MACHINE" --timeout 15m -- sh -c "$(cat test.sh)"

      - name: Destroy the machine
        if: always()
        run: deployport machinery destroy "$MACHINE" --yes
```

The script runs as root, and the step fails when the script fails. Only the script's text reaches the
machine, so the script fetches anything else it needs, such as a container image.

### Deploy to a machine you already have

Name the machine in the role's policy, and leave out create and destroy. The role is then refused on
every other machine:

```json
{
  "effect": "allow",
  "actions": ["machinery:Run", "machinery:Get"],
  "resources": ["machinery:Machine(acme-web-prod).CommandRun(*)"]
}
```

After the Authenticate step, one step deploys. The machine must be running:

```yaml
- name: Deploy
  run: deployport machinery commands run acme-web-prod --timeout 15m -- sh -c "$(cat deploy.sh)"
```

### Copy files with scp

The role also needs `machinery:Open` on `machinery:Machine(acme-web-prod).Session(ssh)`,
`machinery:Get` on `machinery:Machine(acme-web-prod)`, and `iam:Destroy` on `iam:Session(*)` to log
out.

```yaml
- name: Copy a file
  run: |
    scp -i "$(deployport iam ssh keys session --machine acme-web-prod)" \
      -o StrictHostKeyChecking=accept-new \
      app.tar.gz "$(deployport machinery show acme-web-prod --ssh-name):"

- name: Log out
  if: always()
  run: deployport logout
```

The file lands in the home directory of the user `deployport`. Logging out ends the session, and its SSH
key stops working. Without it, the session ends 1 hour after its last use.

## Inputs

| Name      | Required | Default  | Description                                                        |
| --------- | -------- | -------- | ------------------------------------------------------------------ |
| `version` | No       | `latest` | Version of the Deployport CLI to install (e.g. `0.51.0`).          |

## Outputs

| Name      | Description                                        |
| --------- | -------------------------------------------------- |
| `version` | The version of the Deployport CLI that was installed. |

## How it works

The action runs the official installer (`https://get.deployport.com`), installs the binary into a
temporary directory on the runner, and appends that directory to `$GITHUB_PATH`. The CLI is then
available as `deployport` in every following step of the job.
