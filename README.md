# AttackTrap

A GitHub Action step that places a decoy AWS key, a canary, in what your workflow builds. If anyone ever uses that key, AttackTrap emails you. The key belongs to an AttackTrap account with no resources, so it gives an attacker nothing.

Sign up free at https://app.attacktrap.com/.

The Action takes no inputs and needs no secrets. It never fails your build. If anything goes wrong, or it runs past its 30-second budget, it prints a warning and exits successfully.

## Quickstart

```yaml
# After checkout, before your build, and before any scanner or publish step.
permissions:
  contents: read
  id-token: write   # List everything else your job needs too. Listing one permission sets the rest to none.
steps:
  - uses: actions/checkout@v5
  - uses: attacktrap/action@v1
  - run: docker build -t myapp .
```

Put the step:

- **After checkout.** The Action writes into the checkout, so without one it does nothing.
- **Before your build.** The canary has to be in place when your build packages the repository.
- **Before any scanner or publish step.** The Action checks the steps that run after it. If a later step would publish publicly or run a secret scanner, it places nothing. See [Pipeline check](#pipeline-check).

The job needs `id-token: write`. The Action uses the job's GitHub OIDC token to prove which repository it runs in. When you add a `permissions` block, every permission you don't list is set to none, so list everything else the job needs as well.

## What the build log shows

One line per run. When a canary is placed:

```text
AttackTrap: canary placed. Details are in your dashboard.
```

Otherwise, one warning with a code in brackets, ending in "Your build is unaffected.":

```text
Warning: AttackTrap [pipeline_scanner]: A scanner runs after this step, so no canary was placed. See the README, or override in your dashboard. Your build is unaffected.
```

The Action never prints a key, a path or anything the server sent.

## Warnings

| Code | What it means | What to do |
| --- | --- | --- |
| `no_token` | The job has no OIDC token. | Add `id-token: write` to the job's `permissions`. Pull requests from forks never get a token, so there is nothing to fix for those. |
| `no_checkout` | There is no checkout in the workspace. | Run `actions/checkout` before this step. |
| `not_onboarded` | The repository's owner has no AttackTrap account. | Sign up free at https://app.attacktrap.com/ as the account or organization that owns the repository. The next build gets a canary. |
| `cap_reached` | The account has reached its limit of repositories with a canary. | See your dashboard. Repositories that already have a canary keep it. |
| `unsupported_event` | The run was started by an event that doesn't get a canary. | Nothing, this is expected. See [Supported events](#supported-events). |
| `unsupported_project` | AttackTrap doesn't support this kind of project yet. | Nothing for now. |
| `pipeline_public_publish` | A later step publishes publicly, uploads a release, artifact or Pages site from a public repository, or commits. | Move the Action to a job that doesn't publish, or set the override in your dashboard if the canary ending up in what you publish is acceptable. |
| `pipeline_scanner` | A secret scanner runs after this step and could report the canary. | Allowlist the canary in that scanner, as in [Scanners](#scanners), then set the override in your dashboard. |
| `pipeline_unreadable` | The Action couldn't read the running workflow or find its own step in it. A reusable workflow from another repository gives this, because it isn't in the checkout. | Call the Action from a workflow in the same repository, or set the override in your dashboard. |
| `temporarily_unavailable` | The service can't place a canary right now. | Nothing. A later build tries again. |
| `server_unreachable` | The AttackTrap server couldn't be reached, or sent an answer this version doesn't understand. | If your runner uses a proxy, check that `HTTPS_PROXY` and `NO_PROXY` are set for the job. If it keeps happening, update to the latest `v1`. |
| `path_exists` | A file already exists where the canary would go. The Action never overwrites a file. | Nothing. Your file is untouched. |
| `write_failed` | The canary file couldn't be written. | Check that the checkout is writable by the job. |
| `timed_out` | The Action ran past its 30-second budget and stopped. | Nothing. A later build tries again. If it keeps happening, check the runner's network. |
| `internal_error` | The Action hit an unexpected error and stopped. | If it keeps happening, open an issue on this repository. Don't paste logs from a private repository. |

**The override.** For `pipeline_public_publish`, `pipeline_scanner` and `pipeline_unreadable`, the repository's page in your dashboard offers an override. Any signed-in member can set it. With it set, the repository gets a canary whatever the pipeline check finds. You are accepting that a scanner set to fail on findings, such as Trivy with `--exit-code 1`, may fail your build until you allowlist the canary.

## Supported events

The Action places a canary only on runs started by `push`, `pull_request`, `workflow_dispatch`, `schedule`, `release`, `deployment`, `merge_group` or `repository_dispatch`. On a public repo, anyone can start some other events: opening an issue or a pull request, commenting, reviewing, starring or forking. Workflows that run on `pull_request_target`, `issues`, `issue_comment`, `pull_request_review`, `pull_request_review_comment`, `workflow_run`, `watch` or `fork` still get an OIDC token, so on those events the Action reports `unsupported_event` and does nothing. Pull requests from forks get no OIDC token, so the Action reports that and does nothing. Who started a run never matters, only which repo it ran in and why.

The list is held on the server, so it can change without a new Action release.

## Pipeline check

On the runner, the Action reads the running workflow from your checkout and looks at the steps that run after it and can see its checkout: later steps in its job, and every job that depends on that job through `needs`, directly or transitively, including same-repo reusable workflows those jobs call. Earlier steps and jobs that run in parallel are not checked. `if:` conditions are ignored, so a conditional step still counts.

Each later `run:` step is followed one level into the repo: `make <target>`, `npm`, `yarn` and `pnpm` scripts (including shortcuts such as `npm test`), and script files such as `./a/b.sh` or `python a/b.py`. Files in other languages, such as Python or JavaScript, are searched for the tools below but not followed further. Local composite actions (`uses: ./a`) are read the same way.

It reports these, from fixed lists:

| Kind | Matches |
| --- | --- |
| Public publish | `npm publish`, `JS-DevTools/npm-publish`, `twine upload`, `pypa/gh-action-pypi-publish`, `poetry publish`, `uv publish`, a `public.ecr.aws` image tag |
| Public upload | `gh release create`, `softprops/action-gh-release`, `actions/upload-artifact`, `actions/deploy-pages`, `actions/upload-pages-artifact`, `peaceiris/actions-gh-pages`. These matter only on public repos, where anyone can download them. |
| Commit | `git add`, `git commit`, `git push`, and auto-commit actions |
| Scanner | TruffleHog, Gitleaks, ggshield, Trivy, Snyk, Semgrep, Checkov, Docker Scout and Amazon Inspector, as actions or commands |

Not reported: Grype, Trivy with `--scanners` that leaves out `secret`, Docker Scout without its `secrets` option, and pushes to Docker Hub, GHCR or private ECR.

### What the pipeline check can't see

- Other workflows.
- Scanners that run on a registry or on a schedule.
- Third-party platforms that scan your repository or images.
- A parallel job that pulls an image this job pushed.
- Remote composite actions, and reusable workflows in other repositories.
- Calls more than one level deep, such as a script that calls another script.

When the Action knows it couldn't follow something, it still places a canary and your dashboard shows "pipeline check incomplete". If you run a scanner that fails on findings, check that note, and allowlist the canary in that scanner.

## Scanners

Allowlist the canary in any secret scanner that runs after the Action or on what you publish. Your dashboard shows the canary's key ID and path for each repository. The examples below use `<key ID from your dashboard>` and `<path from your dashboard>`. Replace them with the values from your dashboard. These steps come from each tool's documentation.

**Which scanners make AWS calls.** Calls made by a scanner show in your dashboard as activity, not as an alert.

- TruffleHog calls `sts:GetCallerIdentity` with the canary from your runner on every scan, with user agent `TruffleHog`.
- GitGuardian checks a key it finds by calling `sts:GetCallerIdentity` from its own servers, once per key, across many Regions, with user agent `python-requests`.
- No other scanner tested made an AWS call. Semgrep Secrets hasn't been tested, so whether it calls AWS is unknown.

**TruffleHog.** It reports the canary. Put the path in an exclude file and pass it with `--exclude-paths`:

```text
# trufflehog-exclude.txt
<path from your dashboard>
```

```sh
trufflehog filesystem . --exclude-paths trufflehog-exclude.txt
```

**Gitleaks.** It reports the canary. Add an allowlist to `.gitleaks.toml`:

```toml
[extend]
useDefault = true

[[allowlists]]
description = "AttackTrap canary"
regexes = ['''<key ID from your dashboard>''']
paths = ['''<path from your dashboard>''']
```

**GitGuardian ggshield.** It reports the canary. Add the path to `.gitguardian.yaml`:

```yaml
version: 2
secret:
  ignored_paths:
    - "<path from your dashboard>"
```

**Trivy.** It reports the canary with its default scanners, but doesn't fail the build unless you pass `--exit-code 1`. `--scanners vuln` turns secret scanning off. Skip the path, or allow it in a secret config:

```sh
trivy image --skip-files "<path from your dashboard>" myapp
```

```yaml
# trivy-secret.yaml, passed with --secret-config
allow-rules:
  - id: attacktrap-canary
    description: AttackTrap canary
    path: "<path from your dashboard>"
```

**Snyk.** Snyk's container and open source tests don't report the canary. Nothing to allowlist.

**Semgrep.** Add the path to `.semgrepignore`:

```text
<path from your dashboard>
```

**Checkov.** By default Checkov doesn't scan files without a recognised extension, so it may not report the canary. If it does, or you use `--enable-secret-scan-all-files`, skip the path:

```sh
checkov -d . --skip-path "<path from your dashboard>"
```

**Docker Scout and Grype.** They report package vulnerabilities only and don't report the canary. Nothing to allowlist.

**Amazon Inspector.** ECR image scanning reports package vulnerabilities only, according to AWS documentation. If a finding does show the canary, a delegated administrator can hide it with a suppression rule.

## What leaves the runner

Exactly this, as described in [`openapi/action-v1.yaml`](openapi/action-v1.yaml). The API allows no other field.

- **The job's OIDC token**, with audience `attacktrap`. GitHub signs it, and it names the repository, its owner, the event and the account that started the run. The server decides from the repository, its owner and the event only.
- **The Action's version.**
- **The pipeline check's findings**, as closed lists of values, such as `scanner` and `trivy`, and whether the check was incomplete.
- **Project metadata:**
  - the repository-relative paths of the files in the checkout, up to 5,000, skipping `.git`, `node_modules`, `__pycache__` and Python virtual environments
  - dependency names from Node and Python manifests, with no versions, URLs or scripts
  - the `main`, `type`, `bin` and `files` fields of each `package.json`
  - each Dockerfile, reduced to its `FROM` and `WORKDIR` instructions and the source and destination paths of its `COPY` and `ADD` instructions, and its `.dockerignore` patterns. `ENV`, `ARG`, `RUN`, `LABEL` and every other instruction are dropped.
  - the code location, handler and runtime of each function in SAM and Serverless templates
  - which Dockerfiles and function templates are build targets, and their build contexts
- **The outcome of the write**: written, a file already there, or failed.

Never sent, logged or stored: the workflow files and the files they call, the contents of your source files, environment variables, `with:` values and secrets. On the server, the request exists only in memory while it is answered.

## Alerts

When anyone uses the canary, AttackTrap emails the account's members and shows the event in the dashboard. Alerts typically arrive within minutes. There is no guarantee: they depend on AWS delivering its logs, which usually takes a few minutes and can take longer.

Detection is tested end to end every hour.

### Known detection blind spots

- An attacker who only calls `sts:GetCallerIdentity` raises no alert. It shows in the dashboard as activity.
- `sts:GetAccessKeyInfo` maps a key ID to its AWS account using the attacker's own credentials, so AttackTrap never sees it.
- S3 object calls such as `GetObject` and `ListObjects` aren't logged by AWS by default. The canary's account has no buckets, and `ListBuckets` is logged.
- Requests signed with a wrong secret or a bad signature are probably not logged by AWS.

## Known limits

- The Action has run only on Linux runners so far.
- The Action writes one file and never overwrites one. It refuses any path outside the checkout.

## API

The Action talks to one server API, described in [`openapi/action-v1.yaml`](openapi/action-v1.yaml). The `v1` API only grows: CI fails on any breaking change to it.

## Development

Requires the Node version in `.nvmrc`.

```sh
npm ci
npm run typecheck
npm test
npm run build       # rebuild dist/, commit it with every source change
npm run check:dist  # fails if dist/ is out of date
```
