# GitHub Actions

This repository is used to learn about and test GitHub Actions workflows.

GitHub Actions is GitHub's automation platform. A workflow is a YAML file that
defines what should run when an event happens in a repository. Workflows live
in `.github/workflows/`.

## Core concepts

- **Workflow:** The complete automation, defined in a YAML file.
- **Event:** Something that starts a workflow, such as a push, pull request, or
  manual run.
- **Job:** A group of steps that runs on a runner. Jobs run in parallel by
  default; use `needs` when one job must wait for another.
- **Runner:** The machine that executes a job, for example `ubuntu-latest`.
- **Step:** A command to run or an action to use inside a job. Steps in a job
  run in order.
- **Action:** A reusable unit of automation, such as `actions/checkout`, which
  downloads the repository into the runner.
- **Context:** Workflow data, such as the event name or branch, available in
  expressions like `${{ github.event_name }}`.
- **Secret:** Sensitive configuration stored in repository or organization
  settings and exposed to a workflow through the `secrets` context.
- **Artifact:** A file produced by a workflow run that can be saved and
  downloaded later.

## A simple workflow

Create `.github/workflows/hello.yml` to run a workflow on pushes and pull
requests targeting `main`, or start it manually with **Run workflow**:

```yaml
name: Hello Actions

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@v4

      - name: Print workflow details
        env:
          EVENT_NAME: ${{ github.event_name }}
          REF_NAME: ${{ github.ref_name }}
        run: |
          echo "Event: $EVENT_NAME"
          echo "Branch or tag: $REF_NAME"
```

`name` labels the workflow in GitHub. The `on` section lists its trigger
events, and `jobs` defines the work. This workflow has one job named `greet`,
which runs on an Ubuntu runner. Its first step uses a community action; the
second runs shell commands. The `env` values make context data available to
the shell without inserting it directly into a command.

## Using secrets

Add a secret such as `DEPLOY_TOKEN` in the repository's **Settings → Secrets
and variables → Actions**. A deployment step can then receive it as an
environment variable:

```yaml
- name: Deploy from the main branch
  if: github.ref == 'refs/heads/main'
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
  run: ./scripts/deploy.sh
```

Only expose secrets to steps that need them, and never print secret values in
logs. The `if` condition is an expression that skips the step unless the run
is for the `main` branch.
