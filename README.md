# gh-shared-workflows

Reusable GitHub Actions workflows shared across Firecrown Terraform repositories.

**CI:** every pull request runs `lint.yml`: actionlint over every workflow, with shellcheck on each `run:` script. Findings at shellcheck severity `warning` and above fail the check.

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

- **Leak check** (PRs into `develop` and `sandbox`): fails if the branch contains a merge made on `sandbox`, or commits from another branch that is on `sandbox` and hasn't landed. A failing branch can't be cleaned in place: start a new branch from `develop` and copy your changes into new commits (cherry-pick or redo them); reusing the old commits fails again.
- **`.github` check** (PRs into `sandbox`): fails if the branch changes `.github/` since it left `develop`.

**How it decides**

- Sandbox merges are recognised from the merge commits on `sandbox`'s first-parent chain (not on `develop` or the default branch), the merge commit of every PR ever merged into `sandbox`, and any commit with a `Sandbox-Merge: <branch> <sha>` trailer. The trailer must be in the last paragraph of the message, after a blank line, with a non-empty value. **The sandbox rebuild job must add that trailer to every merge it makes, and should check it is there before pushing**, because a rebuild rewrites `sandbox`'s history. The trailer must sit alone in the commit message's final paragraph, and that paragraph must hold only trailer lines.
- **`sandbox` must take merge commits only**: a rebase or squash merge into it would put copies there that nothing records.
- A commit counts as landed once `develop` or the default branch contains it, or the head of any merged PR into `develop` does (so squash-merged PRs count).
- A branch's own earlier versions on `sandbox` don't count against it: same branch name, and either the same PR author or a version the branch builds on. So a dev can open the `develop` PR for someone else's branch, or preview a review fix on `sandbox`.
- Branches are always read by full ref name.

**What it doesn't catch**

- It compares commit ids, so a rebased or squashed copy of someone else's work (`git merge --squash sandbox`, or merging sandbox and then rebasing) gets through. Dev review on `develop` covers that.
- Landing is judged by ancestry. A squash merge lands only its net diff, so content added and then reverted on a squash-landed branch counts as landed.
- **Rewound or amended branches:** if a branch was rewound or amended after someone else put an earlier version of it on `sandbox`, that version still counts against it. Either the person who put it on `sandbox` opens the PR, or the changes go onto a new branch.
- **Two PRs on one commit can disagree,** for example when they come from different branch names. Each PR gets its own result.
- A result can go stale: if another branch lands or goes onto `sandbox` after the check ran, re-run the check before merging a long-open PR.

**Inputs:** `develop_branch` (default `develop`), `sandbox_branch` (default `sandbox`), `default_branch` (default: the repository's default branch; its commits never count as sandbox work, so hotfix sync PRs pass). No secrets. The `branches:` list in the caller must match `develop_branch` and `sandbox_branch`.

**Cost:** the job checks out only `.github/` from a blob-less clone (cone mode also writes the files at the repository root), reads the merged PR lists through the API, and has a 10-minute timeout.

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
- **Rollout order:** create the GitHub `sandbox` branch from `develop`. On a site with editors, don't turn on sandbox deploys or let non-devs merge into `sandbox` until both checks are required. The caller does nothing until it is on `main`: land it through `develop`, `stage` and `main`, confirm a test PR shows the check, and only then make it required. Required before that, every PR into `develop` and `sandbox` waits for a status that never comes. Later edits to the caller also take effect only once released.
- Require `guards / Leak and .github checks (develop)` on `develop` and `guards / Leak and .github checks (sandbox)` on `sandbox`, from the **GitHub Actions** app, so nobody can post a passing status through the API. The caller's job id (`guards` here) is part of the check name. The base branch is in the name because check runs belong to a commit, not a PR.
- No `paths:` filter (a filtered-out run leaves the required check pending), no job-level `if:` (a skipped job counts as a pass), no `secrets: inherit` (the check needs none).
- Keep "Always suggest updating pull request branches" off, and never require up-to-date branches on `sandbox`.
- Tag rulesets that limit tag creation to the dev team are a cheap extra layer for all the VIP workflows.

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

---

### `vip-sync.yml` — Deploy a site to its VIP mirror

Every WordPress VIP site deploys through this workflow. The site's caller runs on a push to `stage` or `main` (and `sandbox` where enabled), and this workflow builds the site and force-pushes it to the matching branch of `wpcomvip/<site>-com`. VIP deploys the environment that tracks that branch: `production`, `stage` or `sandbox`.

**Two jobs, so the deploy key never shares a runner with the site's own code:**

| Job | Holds | What it does |
|---|---|---|
| `build` | no secrets, read-only token | Checks out the triggering branch at the pushed commit, or `ref` when given, with full history. Runs `composer install` where a `composer.lock` exists, and `npm ci` plus `npm run build` where a `package-lock.json` and a `build` script exist. Packages only the `vendor/`, `build/` and `dist/` trees, with links copied as files; links that can't be copied fail with their names. Uploads them as an artifact kept 7 days. |
| `sync` | `VIP_DEPLOY_TOKEN` | Runs one at a time per mirror branch, with git hooks off. Checks out the built commit, refuses a commit that tracks symlinks under the deploy roots, and checks the upload: paths inside the artifact trees, no `.git`, regular files only. Replaces each tree and commits the wrapper commit `ci: build deploy artifacts (vendor, build)`. Fetches the mirror (no submodule recursion), runs the divergence check if enabled, confirms the build is still current, force-pushes, and posts to Slack. |

**Inputs:**

| Input | Type | Default | Description |
|---|---|---|---|
| `target_repo` | string | required | Mirror repo, e.g. `wpcomvip/anglersjournal-com` |
| `target_branch` | string | required | Mirror branch: `stage`, `production` or `sandbox` |
| `php_version` | string | `8.2` | PHP for the Composer build |
| `node_version` | string | `20` | Node for the npm build |
| `check_vip_divergence` | boolean | `true` | Refuse to push when the mirror has commits this branch doesn't (VIP-side hotfixes). Sandbox callers set `false`, because rebuilds rewrite sandbox. |
| `ref` | string | `''` | Branch or commit to build, resolved when the build starts. Empty deploys the commit that triggered the caller, as stage and production do. Sandbox callers pass the branch name, so a queued deploy ships the current tip. After a failure, use "Re-run all jobs". |
| `notify_success` | boolean | `true` | Post successful deploys to the shared pipelines channel. Sandbox callers set `false`. Failures always post. |

**Secrets** (the caller passes `secrets: inherit`): `VIP_DEPLOY_TOKEN`, the SSH key with write access to the mirror; optionally `SLACK_VIP_PIPELINES_WEBHOOK` for the Slack posts; and optionally `SLACK_VIP_SANDBOX_WEBHOOK`, which takes sandbox failure posts instead of the shared channel when it's set.

**Slack posts:**
- success (unless `notify_success: false`);
- "sync failed at <step>", naming the first failed step;
- "sync blocked" when the mirror has VIP-only commits.

**Example callers** (site repo, `.github/workflows/deploy.yml`):

```yaml
on:
  push:
    branches: [stage, main, sandbox]

jobs:
  sync-stage:
    if: github.repository_owner == 'Firecrown-Media' && github.ref_name == 'stage' && vars.ENABLE_VIP_SYNC_STAGE != 'false'
    uses: Firecrown-Media/gh-shared-workflows/.github/workflows/vip-sync.yml@main
    with:
      target_repo: wpcomvip/<site>-com
      target_branch: stage
    secrets: inherit

  sync-sandbox:
    if: github.repository_owner == 'Firecrown-Media' && github.ref_name == 'sandbox' && vars.ENABLE_VIP_SYNC_SANDBOX == 'true'
    concurrency:
      group: vip-sync-sandbox-${{ github.repository }}
      cancel-in-progress: false
    uses: Firecrown-Media/gh-shared-workflows/.github/workflows/vip-sync.yml@main
    with:
      target_repo: wpcomvip/<site>-com
      target_branch: sandbox
      ref: sandbox
      check_vip_divergence: false
      notify_success: false
    secrets: inherit
```

Production adds a `production-gate` job (`environment: production`) before its sync job; see any site's `deploy.yml`.

**Things to know:**
- **Sandbox deploys leave `.github/` out of the wrapper commit.** The mirror runs the workflow files in the commit it receives, and sandbox carries unreviewed work.
- **Concurrency:** vip-sync runs one sync at a time per mirror branch. Give each caller job its own group too (`cancel-in-progress: false`): one per branch for `sync-stage` and `sync-production`, so the queue follows push order, and its own group for a sandbox caller.
- **The wrapper commit message is a contract.** `vip-reverse-sync.yml` filters on `ci: build deploy artifacts`, so change both together.
- **Stale builds:** if a sandbox deploy finds the branch moved during the same run, it skips quietly, because the newer push deploys it. "Re-run failed jobs" on an older build is refused for `ref` deploys; use "Re-run all jobs".
- **Re-runs use the old workflow:** "Re-run failed jobs" reuses the workflow version and the build from the first attempt, so a revert on `main` doesn't apply to it.
- **Size and speed:** the artifact is about 23-71 MB raw (11-22 MB compressed) on most sites, and each deploy takes about 20 s longer than the single-job version did.

**Testing a change before it merges:** every site calls `@main`, so merging is the test unless the change runs first.
1. On a throwaway branch of a site with no editor (anglersjournal), add a push-triggered caller pinned to your branch (`vip-sync.yml@<your-branch>`) with `target_branch: sandbox` and `check_vip_divergence: false`.
2. Push it once through `@main` and once through your branch.
3. Compare the two wrapper commits' trees on the mirror (`gh api repos/wpcomvip/<site>-com/commits/<sha> --jq .commit.tree.sha`). They should match.
4. Delete the branch afterwards.
