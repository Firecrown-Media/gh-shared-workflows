# gh-shared-workflows

Reusable GitHub Actions workflows shared across Firecrown Terraform repositories.

## Available Workflows

### `terraform-ci.yml` — Terraform CI checks

Runs `fmt`, `validate`, `tflint`, Trivy security scan, and terraform-docs check on a Terraform codebase.

**Inputs:**

| Input | Type | Default | Description |
|---|---|---|---|
| `terraform_dir` | string | `.` | Directory containing Terraform files |
| `docs_output_file` | string | `README.md` | File verified by `git diff --exit-code` after terraform-docs |
| `skip_terraform_validate` | boolean | `false` | Skip `terraform init` + `validate` (use when backend requires live credentials) |
| `trivy_config` | string | `''` | Path to trivy config file (empty = auto-detect `trivy.yaml`) |
| `trivyignore_path` | string | `''` | Path to `.trivyignore` file (empty = auto-detect at scan root) |

**Example caller:**

```yaml
jobs:
  terraform-ci:
    if: vars.TERRAFORM_CI_ENABLED != 'false'
    uses: Firecrown-Media/gh-shared-workflows/.github/workflows/terraform-ci.yml@main
    with:
      terraform_dir: terraform
      docs_output_file: docs/terraform.md
      skip_terraform_validate: true
      trivy_config: terraform/trivy.yaml
      trivyignore_path: terraform/.trivyignore
```

**Disabling CI per-repo:** Set the `TERRAFORM_CI_ENABLED` repository variable to `false` in GitHub Settings → Secrets and variables → Actions → Variables. Delete the variable or set it to any other value to re-enable.

---

### `infracost.yml` — Infracost cost estimation

Posts a cost estimate comment on every PR using Infracost in HCL parse mode (no AWS credentials required). Uses `behavior: update` to edit the existing comment on each push rather than creating new comments.

**Inputs:**

| Input | Type | Default | Description |
|---|---|---|---|
| `terraform_dir` | string | `terraform` | Directory containing Terraform files |
| `tfvars_file` | string | `prod.tfvars` | `.tfvars` file for cost estimates (relative to `terraform_dir`) |

**Secrets:** `INFRACOST_API_KEY` — get a free key at [cloud.infracost.io](https://cloud.infracost.io). Store as a GitHub repository Secret (Settings → Secrets and variables → Actions → New repository secret). **Never store as a plain variable — secrets are encrypted and masked in logs.**

**HCL mode limitation:** Resources inside external Terraform modules (`terraform-aws-ecs-fargate`, `terraform-aws-cicd`) may show as "not supported" in the cost breakdown. Directly-managed resources (Aurora, EFS, ECS tasks, ElastiCache, ALB) are priced accurately.

**Example caller:**

```yaml
name: Infracost

on:
  pull_request:
    branches: [main]

permissions:
  pull-requests: write
  contents: read

jobs:
  infracost:
    if: vars.TERRAFORM_CI_ENABLED != 'false'
    uses: Firecrown-Media/gh-shared-workflows/.github/workflows/infracost.yml@main
    with:
      terraform_dir: terraform
      tfvars_file: prod.tfvars
    secrets: inherit
```

**Rotating the API key:** Go to cloud.infracost.io → account settings → API keys → generate a new key, then update the `INFRACOST_API_KEY` secret in GitHub.

---

## Existing Workflows (WordPress / VIP)

The following workflows predate the Terraform migration and are used by WordPress repos (e.g., `astronomy`):

- `phpcs.yml` — PHP CodeSniffer linting
- `security-scan.yml` — security scanning
- `ai-issue-agent.yml` — AI-assisted issue triage
- `vip-sync.yml` — WordPress VIP sync
- `vip-reverse-sync.yml` — WordPress VIP reverse sync
- `sandbox-guards.yml` — leak check and `.github/` check for the sandbox flow (below)

---

### `sandbox-guards.yml` — Sandbox leak and `.github/` checks

Required checks for sites that use a `sandbox` branch and VIP sandbox environment.

- **Leak check** (PRs into `develop` and `sandbox`): fails if the branch contains a merge made on `sandbox`, or commits from another branch that is on `sandbox` and hasn't landed in `develop`. A failing branch can't be cleaned in place: start a new branch from `develop` and re-apply the work.
- **`.github` check** (PRs into `sandbox`): fails if the branch changes `.github/` since it left `develop`.

Sandbox merges are recognised from the merge commits now on `sandbox`'s first-parent chain, the merge commit of every PR ever merged into `sandbox`, and any commit with a `Sandbox-Merge:` trailer. **The sandbox rebuild job must add that trailer to every merge it makes**, because a rebuild rewrites `sandbox`'s history. **`sandbox` must take merge commits only**: a rebase or squash merge into it would put copies there that nothing records.

A branch counts as landed once a merged PR into `develop` from the same branch contains its commits, so squash-merged PRs count. A branch's own earlier versions on `sandbox` (same branch name and same PR author) don't count against it.

What it doesn't catch: the checks compare commit ids, so a rebased or squashed copy of someone else's work (`git merge --squash sandbox`, or merging sandbox and then rebasing) gets through. Dev review on `develop` covers that. A result can also go stale: if another branch lands or goes onto `sandbox` after the check ran, re-run the check before merging a long-open PR.

**Inputs:** `develop_branch` (default `develop`), `sandbox_branch` (default `sandbox`). No secrets.

**Example caller** (`.github/workflows/sandbox-guards.yml`; see the rollout order below):

```yaml
name: Sandbox guards

on:
  pull_request_target:
    branches: [develop, sandbox]
    types: [opened, synchronize, reopened, edited]

permissions:
  contents: read
  pull-requests: read

concurrency:
  group: sandbox-guards-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  guards:
    uses: Firecrown-Media/gh-shared-workflows/.github/workflows/sandbox-guards.yml@main
```

- `pull_request_target` runs the caller from the repository's **default branch** (`main`), never from the PR, so a PR can't edit the check that judges it. The job never checks out or runs the PR's code; it reads the PR's commits with git only.
- **Rollout order:** the caller does nothing until it is on `main`. Land it through `develop`, `stage` and `main`, confirm a test PR shows the check, and only then make it required. Required before that, every PR into `develop` and `sandbox` waits for a status that never comes. Later edits to the caller also take effect only once released.
- Require `guards / Leak and .github checks (develop)` on `develop` and `guards / Leak and .github checks (sandbox)` on `sandbox`, from the **GitHub Actions** app, so nobody can post a passing status through the API. The base branch is in the name because check runs belong to a commit: one branch with PRs into both would otherwise share a single check.
- No `paths:` filter, no job-level `if:`, no `secrets: inherit`: a skipped job counts as a pass, and the check needs no secrets.
- Keep "Always suggest updating pull request branches" off, and never require up-to-date branches on `sandbox`.

---

### `do-deploy.yml` — Deploy to the DigitalOcean WordPress pool

Rsyncs the repository to a new release directory on a pool droplet, links the shared uploads and `wp-config.php`, flips the `current` symlink, flushes the object cache and prunes old releases. Expects the site layout created by the pool's Ansible playbook (`/var/www/<site>/{releases,current,shared}`).

**Inputs:** `site` (slug under /var/www), `environment` (`stage` or `production`), `host` (droplet), `url` (optional, smoke-tested after activation), `keep_releases` (default 5).

**Secrets:** `DEPLOY_SSH_KEY` (private key for the droplet's `deploy` user); `DO_FIREWALL_TOKEN` (DigitalOcean token scoped to firewall updates) when `firewall_id` is set.

**Firewall handling:** with `firewall_id` set, the job adds the runner's public IP to the cloud firewall on port 22 before deploying and removes it in an `always` step afterwards, so SSH stays closed at rest. Pass `secrets: inherit` from the caller and keep the two secrets at organization level.

**Example caller:**

```yaml
on:
  push:
    branches: [stage, main]
jobs:
  deploy:
    uses: Firecrown-Media/gh-shared-workflows/.github/workflows/do-deploy.yml@main
    with:
      site: media
      environment: ${{ github.ref_name == 'main' && 'production' || 'stage' }}
      host: ${{ github.ref_name == 'main' && vars.DO_PROD_HOST || vars.DO_STAGE_HOST }}
      url: https://media.freightwaves.com
      firewall_id: ${{ vars.DO_FIREWALL_ID }}
    secrets:
      DEPLOY_SSH_KEY: ${{ secrets.DO_DEPLOY_SSH_KEY }}
      DO_FIREWALL_TOKEN: ${{ secrets.DO_FIREWALL_TOKEN }}
```
