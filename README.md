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
- `sandbox-rebuild.yml` — rebuilds `sandbox` from `develop` (below)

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

### `sandbox-rebuild.yml` — Rebuild `sandbox` from `develop`

Recreates a site's `sandbox` branch from `develop` and merges back the exact version of each branch that someone last put on `sandbox`. It works with `sandbox-guards.yml` (the leak check reads its trailers, and it applies the guards' rules again to every version it puts back) and with the sandbox deploy in `vip-sync.yml`: its push starts the site's sandbox deploy where the site sets `vars.ENABLE_VIP_SYNC_SANDBOX` to `'true'`.

**What a rebuild does**

- Reads every PR merged into `sandbox`. These records are the source of truth, never `sandbox`'s history, which each rebuild rewrites. A branch's entry is its latest merged sandbox PR, and that PR's head commit is the version that goes back. Branches go back in the order they were first added. PRs from forks are ignored.
- Drops an entry, with the reason in the job summary, when:
  - it has landed: `develop` or the head of any merged PR into `develop` contains it (the leak check's rule, so squash merges count), or the default branch contains it and the default branch's changes go onto `sandbox`;
  - its branch is gone or no longer contains that version (deleted, recreated, rewound or amended);
  - its latest sandbox PR has the `sandbox:off` label. A label on an older PR doesn't count once a newer PR put the branch back.
- Leaves out a version that breaks one of `sandbox-guards.yml`'s rules: it contains a merge made on `sandbox`, or it changes `.github/` since it left `develop`. Such a version got onto `sandbox` without passing the guards (before they were required, or past them), and this keeps it from coming back at every rebuild. It stays off until a version that passes is put on `sandbox`.
- If the default branch has changes `develop` lacks (a hotfix not yet merged back), merges it first and warns.
- Makes every merge a merge commit whose message ends with a paragraph holding only the trailer `Sandbox-Merge: <branch> <sha>`, and checks that every merge it made carries its trailer before pushing.
- Leaves out an entry that conflicts, and comments once on the PR that put it on `sandbox`, saying what it conflicts with (`develop`, another branch on `sandbox` by name, or the default branch's changes) and what to do. The comment isn't repeated for the same version and `develop` tip.
- Skips the push when the rebuilt `sandbox` has the same files as the current one, unless `force` is set.

**Triggers** (set in the caller; the reusable workflow's first job checks them and skips anything else with a notice):

| Event | Rebuilds |
|---|---|
| push to `main` | always (a release or a hotfix) |
| push to `develop` | only when the push brings in `main`: `main`'s tip is in the new `develop` tip and wasn't in the previous one |
| `workflow_dispatch` | always, run from `main` (or `develop`). Anyone with Write can run it |
| `pull_request_target`, labeled or unlabeled | only for the `sandbox:off` label on a PR into `sandbox`, so adding or removing it takes effect right away |
| a branch is deleted | never: the branch comes off `sandbox` at the next rebuild. Run one from Actions to take it off sooner |

**How it stays safe**

- The job runs `git`, `gh` and `jq` only (and `ssh` and `ssh-keygen` for the deploy key), in a bare repository: no work tree, nothing checked out, git hooks off, no submodules, and git attributes read from the empty tree, so a branch's `.gitattributes` can't choose how anything merges. Merges are computed with `git merge-tree`, so no branch's code, scripts or hooks run.
- Branches are fetched by full ref name, and each must still exist, at the commit fetched, when the job lists the branches again, or it starts over.
- Reads and the conflict comments use the job's `GITHUB_TOKEN` (contents read, pull requests write). The push uses the site's own write deploy key, over SSH to `github.com` with GitHub's published host keys pinned. It can't use `GITHUB_TOKEN`: a push made with `GITHUB_TOKEN` starts no workflow, so the sandbox deploy wouldn't run. A push made with a deploy key starts workflows like any other push ([GitHub's `push` event docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#push)).
- The key lives in the site's `sandbox-rebuild` environment, which only `main` and `develop` can use. A run that may push writes it to a file in `RUNNER_TEMP` (mode 600) that only the push's `ssh` reads. It never reaches a command line or another command's environment, and a step that always runs deletes it after the rebuild. Dry runs never load it, and the job that decides whether to rebuild holds no credentials.
- The push carries a lease on `sandbox`'s tip as read before the PR records, so a PR merged into `sandbox` during a rebuild is never overwritten: the push fails and the job starts over from fresh records (3 attempts). A merge already on `sandbox` that no merged PR accounts for makes it wait and read the records again, because GitHub can list a just-merged PR late. One rebuild runs at a time per repository.
- Branch names reach comments and the summary only inside code spans, and annotations with `%` escaped. The job prints no commit message or file name itself. `git push` output, which can quote the server, is printed with a prefix on every line.

**Inputs:**

| Input | Type | Default | Description |
|---|---|---|---|
| `develop_branch` | string | `develop` | Branch `sandbox` is rebuilt from |
| `sandbox_branch` | string | `sandbox` | Branch the sandbox environment deploys |
| `main_branch` | string | `''` | Release branch. Empty uses the repository default branch, else `main` |
| `off_label` | string | `sandbox:off` | Label that takes a branch off `sandbox` when it's on the branch's latest sandbox PR |
| `dry_run` | boolean | `false` | Work out and report the rebuild; push nothing and comment nothing |
| `force` | boolean | `false` | Push even when nothing changed, which redeploys `sandbox` |
| `create` | boolean | `false` | Create `sandbox` when it doesn't exist. Otherwise a missing `sandbox` is reported and the run passes |

**Secret:** `SANDBOX_REBUILD_DEPLOY_KEY`, the private half of the site's write deploy key, from its `sandbox-rebuild` environment (see Setup). Dry runs don't use it.

**Setup** (per site, in this order)

1. **An environment** named `sandbox-rebuild` (Settings → Environments). Create it, with its branch policy, before the caller reaches the site: a run that names a missing environment creates it with no protection rules. If that has happened, set the policy before adding the secret.
   - Deployment branches and tags: "Selected branches and tags", with two rules of type Branch, `main` and `develop`, and no tag rules.
   - The policy matches branch names, so the key is only as safe as `main` and `develop`: whoever can push a workflow to either branch can use it. Require pull requests on `develop`, as on `main`, before adding the key.
2. **A deploy key** for this site alone. GitHub doesn't accept one deploy key on two repositories, and a key per site keeps a leak to one repository. On your own machine:

   ```sh
   ssh-keygen -t ed25519 -N '' -C 'sandbox-rebuild <site>' -f sandbox-rebuild-<site>
   ```

   - Add the public half (`sandbox-rebuild-<site>.pub`) under the site's Settings → Deploy keys → **Add deploy key**, titled `sandbox-rebuild`, with **Allow write access** ticked. Use that page rather than `gh repo deploy-key add`: a key added through `gh` is deleted if that `gh` login is ever de-authorized.
   - Store the private half as the environment's secret, then delete both files:

     ```sh
     gh secret set SANDBOX_REBUILD_DEPLOY_KEY --env sandbox-rebuild --repo Firecrown-Media/<site> < sandbox-rebuild-<site>
     rm sandbox-rebuild-<site> sandbox-rebuild-<site>.pub
     ```

   - No passphrase: the job can't type one, and it stops with an error if the key has one. Deploy keys don't expire. To replace one, add the new key, update the secret, then delete the old key. Each run prints the fingerprint of the key it uses, as Settings → Deploy keys shows it.
   - Deploy keys must stay enabled in the organization's settings (Member privileges → Deploy keys). Turning that off disables every deploy key, this one included.
3. **A `sandbox:off` label.**
4. **Rulesets.** A rebuild's push goes past the `sandbox` rules, so the deploy key needs a bypass. A bypass covers every rule in its ruleset, and the **Deploy keys** bypass actor covers every deploy key on the repository, not one key. Check Settings → Deploy keys first: the `sandbox-rebuild` key should be the only one with write access.
   - On the `sandbox` ruleset, the one with "Require a pull request", the guards' required check and "Block force pushes", add **Deploy keys** to the bypass list (Always allow). If "Restrict deletions" is in the same ruleset, the key can delete `sandbox` too. Move that rule to a ruleset of its own to stop it.
   - If the site limits who can update `sandbox` ("Restrict updates"), put that rule in a ruleset of its own, with **Deploy keys** (Always allow) and the dev team (For pull requests only) as its bypass actors, so the dev team's bypass doesn't reach the guards' checks. With only the deploy keys on its bypass list, "Restrict updates" blocks every PR merge into `sandbox`.
   - Where the site has a push ruleset that keeps `.github/` changes to the dev team, add **Deploy keys** (Always allow) to it as well, next to its existing entries. A rebuild carries `develop`'s own reviewed `.github/` changes onto `sandbox`. A push ruleset covers every branch, so this bypass lets the key change `.github/` on any branch that no branch ruleset protects.
   - If the bypass list doesn't offer Deploy keys, add the entry through the REST API ([update a repository ruleset](https://docs.github.com/en/rest/repos/rules#update-a-repository-ruleset)): `{"actor_type": "DeployKey", "bypass_mode": "always"}`, with no `actor_id`. An update replaces the whole bypass list, so send the existing entries with it.
5. **"Automatically delete head branches" off** (Settings → General). A deleted branch comes off `sandbox` at the next rebuild, so with it on, merging any PR from a branch could take that branch off.
6. Create the `sandbox` branch from `develop`, or run the rebuild once with `create`.

**Example caller** (`.github/workflows/sandbox-rebuild.yml`; see the rollout order below):

```yaml
name: Sandbox rebuild

on:
  push:
    branches: [main, develop]
  pull_request_target:
    branches: [sandbox]
    types: [labeled, unlabeled]
  workflow_dispatch:
    inputs:
      dry_run:
        description: 'Report what a rebuild would do; push and comment nothing'
        type: boolean
        default: false
      force:
        description: 'Push even if nothing changed (redeploys sandbox)'
        type: boolean
        default: false
      create:
        description: 'Create the sandbox branch if it does not exist'
        type: boolean
        default: false

permissions:
  contents: read

jobs:
  rebuild:
    if: github.repository_owner == 'Firecrown-Media'
    permissions:
      contents: read
      pull-requests: write
    uses: Firecrown-Media/gh-shared-workflows/.github/workflows/sandbox-rebuild.yml@main
    with:
      dry_run: ${{ inputs.dry_run == true }}
      force: ${{ inputs.force == true }}
      create: ${{ inputs.create == true }}
    secrets:
      SANDBOX_REBUILD_DEPLOY_KEY: ${{ secrets.SANDBOX_REBUILD_DEPLOY_KEY }}
```

- `pull-requests: write` lets the job comment on conflicting PRs with `GITHUB_TOKEN`. A called workflow can lower its caller's token permissions but never raise them, so the caller grants it.
- The caller passes the one secret, by name. GitHub reads it from the `sandbox-rebuild` environment, which the calling job can't name itself ([reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)). `secrets: inherit` works too, but hands the shared workflow every secret the site has. A caller that passes nothing gets an empty secret, and a real run stops at "Install the deploy key".
- The `branches:` lists must match the default branch, `develop_branch` and `sandbox_branch`.
- `pull_request_target` runs the caller from `main`, and the job never reads the PR's code.
- The reusable job has its own concurrency groups (`sandbox-rebuild-<repository>`, and `sandbox-rebuild-<repository>-dry-run` for dry runs). Don't give the caller a group with either name.

**Rollout order**

1. Set up each site's environment, deploy key, label and rulesets.
2. Land the caller through `develop`, `stage` and `main` (anglersjournal first). `pull_request_target` always runs the copy on `main`. A dispatch runs the copy on the branch it's started from, but its **Run workflow** button appears only once the caller is on `main`.
3. From `main`, run it with `dry_run` and read the summary. Then run it for real and check that the sandbox deploy started. GitHub shows the deploy run as pushed by the admin who added the deploy key.
4. The first time a change under `.github/workflows/` lands on `develop`, check that the next rebuild's push went through: it carries that change onto `sandbox`, and on a site with a `.github/` push ruleset it needs that ruleset's bypass.

**Known limits**

- The records are GitHub's list of merged sandbox PRs, so `sandbox` must take merge commits only, as `sandbox-guards.yml` requires.
- A conflict with another branch names each branch it conflicts with on its own. When only a combination conflicts, it names every branch merged before it.
- Landing is judged by ancestry, as in `sandbox-guards.yml`. A branch squash-merged into `main` (a hotfix) isn't seen as landed, so it keeps coming back until its branch is deleted or labeled off. Its changes are already there, so the merge adds nothing.
- The guards' `.github/` and sandbox-merge rules are applied again to every version a rebuild puts back, but not their other-branch rule. A version holding another branch's commits that got onto `sandbox` past the guards brings those commits back even after that branch comes off.
- A conflict notice is posted once per version and `develop` tip, so the owner hears again after `develop` moves if the conflict remains.
- Deleting a branch doesn't start a rebuild. The branch stays on `sandbox` until the next one: a release, a `sandbox:off` label change, or a run from Actions.
- A merge on `sandbox` that no merged PR accounts for makes the job wait and read the records again, twice. If it's still unaccounted for (pushed directly, say), the rebuild leaves it out and warns, naming the commit.
- A rebuild waiting for another replaces any older waiting one. Each reads the records when it starts, so the newer one does the older one's work, but a waiting `force` or `create` run can be replaced by an ordinary one. Dry runs wait in a group of their own, so they never replace a real rebuild.
- If a ref named like `refs/heads/sandbox` exists, as a branch, a tag or another ref (`refs/tags/refs/heads/sandbox`, say), git can't tell which ref a push to `sandbox` means. The job stops before pushing and names the ref to delete.
- `force` can't redeploy when `sandbox` is already exactly `develop`'s tip with nothing on it, because the push wouldn't move the branch. Re-run the last sandbox deploy instead.
- GitHub's SSH host keys are pinned in the workflow ([GitHub's SSH key fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)). If GitHub replaces them, every push fails host key verification, with an error that says so, until the list is updated from `https://api.github.com/meta` (`ssh_keys`).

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
