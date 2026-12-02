# CI Standard S1 — Shared Workflows (Collection Developer Guide)

Audience: collection maintainers. This page details **S1**, the shared-workflow standard: what your repository's CI must call to be reported as compliant by the site that scans GitHub repos, and the minimal setup that satisfies it. What S1 requires depends on the kind of repository you maintain, so the requirements are split into [tiers](#compliance-tiers). The remaining standards are described in the team's standards documentation; this page is the detailed reference for S1.

## Compliance tiers

S1 applies to every repository the scanner tracks, but what it requires depends on **who owns the repository and what kind of collection it is**. Every repository falls into exactly one tier:

- **Tier 1 — a Python collection owned by our team.** The strictest tier.
- **Tier 2 — a PowerShell collection owned by our team, or a validated content repo.** Validated content repos are always owned by our team.
- **Tier 3 — a repository owned by another team**, whatever kind of collection it is.

The three collection kinds — Python, PowerShell and validated content — are mutually exclusive: a repository we own is exactly one of them. Validated content is not the same as certified content: validated content repos are ours and land in tier 2, while certified content repos are owned by other teams and land in tier 3.

| Workflow | Tier 1 — Python (owned) | Tier 2 — PowerShell / validated content | Tier 3 — owned by another team |
| :---- | :---- | :---- | :---- |
| [`certification.yml`](.github/workflows/certification.yml) | required — shared caller | required — shared caller | required — any certification workflow |
| [`units.yml`](.github/workflows/units.yml) | required — shared caller | not required | required — `make units`, `ansible-test units`, or a workflow named `unit`/`units` |
| [`changelog.yml`](.github/workflows/changelog.yml) | required — shared caller | required — shared caller | required — shared caller |
| [`sonarcloud.yml`](.github/workflows/sonarcloud.yml) | required — shared caller | not required | recommended — shared caller |
| [`docs-lint.yml`](.github/workflows/docs-lint.yml) | required — shared caller | required — shared caller | recommended — shared caller |

The shared changelog workflow is the only one that every tier must call directly.

### Tier 1 — Python collections owned by our team

CI must call all five shared workflows directly. The scanner looks for jobs whose `uses:` points at them:

```yaml
jobs:
  units:
    uses: eco-ansible-content/collections-standards/.github/workflows/units.yml@<release commit SHA> # vX.Y.Z
```

Homegrown jobs that merely do something similar do not pass — the shared workflows are the standard, and the jobs, version matrices and pinned actions are maintained here in one place.

### Tier 2 — PowerShell collections and validated content repos

PowerShell collections and validated content repos are exempt from unit tests and SonarCloud: the units and sonarcloud workflows are not required. Everything else matches tier 1 — CI must directly call the shared certification, changelog and docs-lint workflows.

### Tier 3 — Repositories owned by other teams

Repositories owned by other teams — certified content collections — are held to the most flexible rules:

- **Certification** — CI must call a certification workflow. It does not need to be the shared one; any certification workflow is recognized, for example the partner certification checker that the shared workflow wraps.
- **Unit tests** — CI must run unit tests somehow: a `make units` target, an `ansible-test units` invocation, or a workflow named with the string `unit` or `units`.
- **Changelog** — the shared changelog workflow is required, called directly like in the other tiers.
- **SonarCloud and docs lint** — recommended: call the shared `sonarcloud.yml` and `docs-lint.yml`.

Calling the shared workflows is the easiest way to satisfy certification and units in this tier, but it is not required.

---

## The shared workflows

| Workflow | Purpose | Status check for branch protection |
|---|---|---|
| [`certification.yml`](.github/workflows/certification.yml) | Automation Hub certification checks plus sanity for non-AAP ansible-core versions | `<job> / certification-check` |
| [`units.yml`](.github/workflows/units.yml) | `ansible-test units` across ansible-core/Python versions, coverage artifact | `<job> / unit-check` |
| [`changelog.yml`](.github/workflows/changelog.yml) | Require a changelog fragment | `<job> / changelog / Require a changelog` |
| [`sonarcloud.yml`](.github/workflows/sonarcloud.yml) | Fork-safe SonarCloud analysis using the units coverage | SonarCloud quality gate (posted by SonarCloud) |
| [`docs-lint.yml`](.github/workflows/docs-lint.yml) | `antsibull-docs lint-collection-docs` | `<job> / Lint extra docsite docs and links` |

Setting a workflow up is always the same three steps:

1. Copy the caller from [`examples/`](examples/) into the collection's `.github/workflows/` directory.
2. Replace the placeholder SHA with a release commit SHA, keeping the version comment.
3. Enable Dependabot for the `github-actions` ecosystem so new releases of the shared workflows arrive as pull requests.

The caller decides **when** the workflow runs (triggers, branches, schedule, concurrency); the shared workflow decides **what** runs. None of them take inputs, so every collection runs the same checks.

### Certification

**Required by:** every tier — via the shared caller in tiers 1 and 2, via any certification workflow in tier 3.

```yaml
# .github/workflows/certification.yml — trimmed from examples/certification.yml
name: Certification
on:
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 6 * * *" # nightly run catches upstream lint and sanity changes
  workflow_dispatch:

jobs:
  certification:
    uses: eco-ansible-content/collections-standards/.github/workflows/certification.yml@<release commit SHA> # vX.Y.Z
```

The shared workflow runs the Automation Hub certification checks — build/import, ansible-lint and sanity for the ansible-core versions shipped with AAP (currently stable-2.16, stable-2.18, stable-2.20), skipping versions older than `requires_ansible` in `meta/runtime.yml` — plus sanity tests for the remaining non-AAP ansible-core versions (currently 2.19, 2.21, 2.22 and devel).

Notes:

- Extra jobs in the same file are fine — they don't affect this check.
- Files that are not related to the core functionality of the collection can cause ansible-lint to fail. If this happens, add an `.ansible-lint` file that excludes them.
- Sanity failures that cannot be fixed and are allowed to be ignored go into the `tests/sanity/ignore-<version>.txt` file of each affected ansible-core version.
- Status check for branch protection: `<job> / certification-check`, for example `certification / certification-check` — a single alls-green job covers both the certification and sanity jobs.

### Units

**Required by:** tiers 1 and 3 — via the shared caller in tier 1; in tier 3, `make units`, `ansible-test units`, or a workflow named `unit`/`units` also pass. Not required for tier 2.

```yaml
# .github/workflows/units.yml — trimmed from examples/units.yml
name: Units # must stay "Units": the SonarCloud workflow is triggered by name
on:
  push:
    branches: [main, stable-*]
  pull_request:

jobs:
  units:
    uses: eco-ansible-content/collections-standards/.github/workflows/units.yml@<release commit SHA> # vX.Y.Z
```

The shared workflow installs the collection with `ansible-galaxy collection install .` (including its dependencies) and runs `ansible-test units --docker` across the ansible-core/Python matrix defined here, publishing a coverage artifact that the SonarCloud workflow consumes.

Notes:

- Requires `galaxy.yml` at the repository root. The tests run from the installed copy, so `build_ignore` must not exclude `tests/unit`.
- The ansible-core/Python matrix is defined here and cannot be overridden by callers — currently **2.16, 2.18, 2.19, 2.20, 2.21, 2.22**, each paired with the oldest and newest controller Python it supports, plus `devel` which is allowed to fail. When new ansible-core versions are announced in [news-for-maintainers](https://github.com/ansible-collections/news-for-maintainers), the matrix is updated here and a release is cut; Dependabot then proposes the new SHA in your repository. Merging those PRs promptly is what keeps your version coverage current.
- Status check for branch protection: `<job> / unit-check`, for example `units / unit-check`.
- Tier 1: your own `make units` or `ansible-test units` jobs no longer pass this standard — replace them with the caller above. Tier 3 repositories may keep their own units jobs.

### Changelog

**Required by:** every tier, always via the shared caller — the one workflow with no alternative.

```yaml
# .github/workflows/changelog.yml — trimmed from examples/changelog.yml
name: Changelog
on:
  pull_request:
    # labeled/unlabeled re-run the check when the skip-changelog label changes.
    types: [opened, reopened, labeled, unlabeled, synchronize]
    branches: [main, stable-*]

jobs:
  changelog:
    uses: eco-ansible-content/collections-standards/.github/workflows/changelog.yml@<release commit SHA> # vX.Y.Z
```

Notes:

- Requires `changelogs/config.yaml` in the repository, and a `skip-changelog` label for pull requests that do not need a fragment.
- The trigger types above are required, so adding or removing the label re-evaluates the check.
- The shared workflow wraps the ansible-network changelog workflow; that inner pin is maintained here.
- Status check for branch protection: `<job> / changelog / Require a changelog`, for example `changelog / changelog / Require a changelog`.

### SonarCloud

**Required by:** tier 1. Recommended for tier 3. Not required for tier 2.

```yaml
# .github/workflows/sonarcloud.yml — trimmed from examples/sonarcloud.yml
name: SonarCloud
on:
  # workflow_run is required to access SONAR_TOKEN for fork pull requests.
  workflow_run:
    workflows: [Units] # must match the units caller's name
    types: [completed]

jobs:
  sonarcloud:
    uses: eco-ansible-content/collections-standards/.github/workflows/sonarcloud.yml@<release commit SHA> # vX.Y.Z
    secrets:
      SONAR_TOKEN: ${{ secrets.ANSIBLE_COLLECTIONS_ORG_SONAR_TOKEN_CICD_BOT }}
```

Notes:

- Depends on the units caller: it analyses the coverage produced by the Units workflow, so that caller must be named `Units`.
- Requires `sonar-project.properties` on the **default branch**, and the `SONAR_TOKEN` secret.
- Fork-safe: it runs in the context of the default branch, takes `sonar-project.properties` from there, and never executes code from the analysed commit.
- `workflow_run` always uses this file from the default branch, so changes to it only take effect after they are merged.
- Status check for branch protection: the SonarCloud quality gate, posted by SonarCloud.

### Docs lint

**Required by:** tiers 1 and 2. Recommended for tier 3.

```yaml
# .github/workflows/docs-lint.yml — trimmed from examples/docs-lint.yml
name: Docs lint
on:
  push:
    branches: [main, stable-*]
  pull_request:
  schedule:
    - cron: "0 6 * * *"

jobs:
  docs-lint:
    uses: eco-ansible-content/collections-standards/.github/workflows/docs-lint.yml@<release commit SHA> # vX.Y.Z
```

The shared workflow runs `antsibull-docs lint-collection-docs` with plugin docs and link checks. Status check for branch protection: `<job> / Lint extra docsite docs and links`, for example `docs-lint / Lint extra docsite docs and links`.

## Migrating from the old checks

S1 used to apply one rule to every repository: call the shared workflows directly — certification, changelog and docs-lint everywhere, plus units and sonarcloud for Python collections. The tiers change that in two places: validated content repos no longer need units or sonarcloud, and repositories owned by other teams no longer need the shared certification and units workflows — any recognized form passes.

If your repository currently passes the old rules by calling the underlying workflows directly (the partner certification checker, the ansible-network changelog workflow) or by running its own units jobs:

- **Tier 1 and tier 2 repositories** (owned by our team): replace those jobs with the callers from [`examples/`](examples/). The shared workflows run the same checks — only where the jobs, matrices and pins are defined changes. Tier 2 repositories do not need the units and sonarcloud callers at all.
- **Tier 3 repositories** (owned by another team): your existing certification and units jobs are recognized as they are, so you can keep them. The one thing to adopt is the shared changelog workflow; calling the shared sonarcloud and docs-lint workflows is also recommended.

## What an S1-compliant repository looks like

Tier 1 — Python collection owned by our team:

```
.github/
  dependabot.yml            # keeps the shared-workflow pins current
  workflows/
    certification.yml       # shared caller
    units.yml               # shared caller — workflow must be named Units
    changelog.yml           # shared caller
    sonarcloud.yml          # shared caller
    docs-lint.yml           # shared caller
```

Tier 2 — PowerShell collection or validated content repo:

```
.github/
  dependabot.yml            # keeps the shared-workflow pins current
  workflows/
    certification.yml       # shared caller
    changelog.yml           # shared caller
    docs-lint.yml           # shared caller
```

Tier 3 — repository owned by another team:

```
.github/
  dependabot.yml            # recommended — keeps the shared-workflow pins current
  workflows/
    <certification>         # any certification workflow — the shared caller or your own
    <units>                 # make units, ansible-test units, or a workflow named unit/units
    changelog.yml           # the shared caller — required
    sonarcloud.yml          # shared caller — recommended
    docs-lint.yml           # shared caller — recommended
```

Only the files that matter for S1 are shown; the other standards may require more.

Quick self-check:

| Your repository | The scanner passes S1 if… |
| :---- | :---- |
| Python collection owned by our team (tier 1) | CI has jobs that `uses:` each of the five shared workflows |
| PowerShell collection or validated content repo (tier 2) | CI has jobs that `uses:` the shared certification, changelog and docs-lint workflows |
| Repository owned by another team (tier 3) | CI calls a certification workflow somehow, runs unit tests somehow (`make units`, `ansible-test units`, or a workflow named `unit`/`units`), and has a job that `uses:` the shared changelog workflow; calling the shared sonarcloud and docs-lint workflows is recommended |
