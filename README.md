# GitHub Actions Practice Guide

This repository is a hands-on place to learn GitHub Actions. Use this guide to create workflows, trigger them, inspect their results, and build on what you learn.

## What is GitHub Actions?

GitHub Actions automates work in a repository. A **workflow** is a YAML file stored in `.github/workflows/`. Workflows run when a configured **event** occurs, such as a push or pull request. Each workflow contains **jobs**, which run on a **runner** (a GitHub-hosted or self-hosted machine), and jobs contain ordered **steps** that run commands or use reusable actions.

## Your first workflow

1. In this repository, create `.github/workflows/hello.yml`.
2. Add the following workflow:

   ```yaml
   name: Hello Actions

   on:
     push:
       branches: [main]
     pull_request:
       branches: [main]
     workflow_dispatch:

   jobs:
     greet:
       runs-on: ubuntu-latest
       steps:
         - name: Check out the repository
           uses: actions/checkout@v4

         - name: Print run details
           run: |
             echo "Hello from GitHub Actions!"
             echo "Event: ${{ github.event_name }}"
             echo "Commit: ${{ github.sha }}"
   ```

3. Commit and push the file to `main`, or open a pull request targeting `main`.
4. Open the repository's **Actions** tab, select **Hello Actions**, and choose the latest run to inspect its jobs and step logs. You can also start it manually with **Run workflow** because it includes `workflow_dispatch`.

The `name` values make the workflow, job, and steps easier to recognize. `runs-on` selects the runner, `uses` runs an existing action, and `run` executes shell commands.

## Practice exercises

Try these one at a time and check each run in the **Actions** tab:

1. Change the greeting and add another `run` step.
2. Add a `workflow_dispatch` input and use it in a step.
3. Add a job that runs only for pull requests using an `if` condition.
4. Create a matrix job to run the same checks against multiple runtime versions.
5. Save a generated file as an artifact, then download it from the workflow run.
6. Add a repository secret under **Settings → Secrets and variables → Actions** and use it without printing its value in logs.

## Useful concepts and safe habits

- **Triggers:** `push`, `pull_request`, and `workflow_dispatch` are good events to experiment with. A workflow can respond to multiple events.
- **Expressions and contexts:** `${{ ... }}` lets a workflow use values such as `github.event_name` and `github.sha`.
- **Secrets:** store credentials as Actions secrets, reference them through the `secrets` context, and never echo or commit them. Do not use real credentials for practice.
- **Permissions:** grant `GITHUB_TOKEN` only the repository permissions a workflow needs. Set the workflow or job `permissions` explicitly for workflows that access repository resources.
- **Third-party actions:** review an action before using it. Version tags such as `@v4` are convenient for learning; pin actions to a verified full commit SHA when stronger supply-chain protection is required.
- **Untrusted input:** do not interpolate pull-request titles, branch names, or other user-controlled values directly into shell scripts. Pass values through environment variables and validate them.

## Troubleshooting

- Confirm the workflow file is under `.github/workflows/` and has a `.yml` or `.yaml` extension.
- Check that the event and branch filters match the action you took.
- Open the failed run in **Actions** and expand the first failing step to read its logs.
- If a workflow cannot access repository content, review its `permissions` and the repository's Actions settings.

## Further reading

- [GitHub Actions documentation](https://docs.github.com/actions)
- [Workflow syntax reference](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions)
- [GitHub-hosted runners](https://docs.github.com/actions/using-github-hosted-runners/about-github-hosted-runners)
