# `churner-ai/preview-workflow`

The reusable GitHub Actions workflow that drives a per-PR preview on the
[Churner preview stack](https://github.com/churner-ai/preview-stack/blob/v2/README.md).

Apply the stack once; then every pull request builds, deploys as its own
Fargate service, and tears itself down — through
the deployer role the stack created, in your account, under your identity.

## Changelog

- **v13** — new optional inputs `target` and `build-size` (both default
  `''`). `target` names the Dockerfile stage to build (`docker build
  --target`); `build-size` the CodeBuild compute type the build runs at.
  Empty, the build is exactly as on v12: the Dockerfile's last stage, at the
  stack's own size.
- **v12** — the workflow is unchanged from v11; this README names Churner's
  production server as the workflow's only publisher. Same inputs and steps
  as v11.
- **v11** — the workflow reports nothing to Churner: the steps that posted
  `building`, `failed` and `destroyed` through `churner-ai/report-preview`
  are gone. Churner reads each pull request's preview from the GitHub
  Deployment your own calling workflow publishes to the `preview-pr-<n>`
  environment (the `deployment` and `retire-deployment` jobs below). A
  failure before the build starts fails the job, and the `deployment` job
  after it fails with it. Same inputs as v10; the preview token still reads
  the project's saved preview settings.
- **v10** — the workflow's comments and warnings name the preview's own
  expiry deadline, not the stack's sweep, as what tears a preview down and
  removes one left behind. Same inputs and steps as v9.
- **v9** — a MERGED pull request's preview is kept instead of torn down:
  the teardown job reads `merged` from the `pull_request.closed` event and,
  when it is true, asks the stack's controller to `keep` the preview —
  asleep at once, torn down by its own deadline at the merge plus the
  project's "Keep a merged pull request's preview for" hours (fetched from
  `…/previews/settings` as `keepMergedHours` and `maxKeptPreviews`; 0 hours
  tears it down at the merge). A kept preview is not reported `destroyed`
  by the job; the stack reports it when its deadline removes it. A pull request
  closed without merging is torn down at once, as before, and a stack whose
  controller does not know `keep` is torn down as before too. Same inputs as
  v8.
- **v8** — the job no longer waits for its build. It uploads the commit,
  reports `building`, starts the image build with the deploy request on it
  (build environment variable `CHURNER_PREVIEW_REQUEST`) and ends in well
  under a minute. When the build finishes, the stack's events function —
  handed the build by the stack's build-finished rule — deploys it, probes
  `<pr>.<preview-zone><health-path>` until it answers, and reports `ready`,
  `queued` or `failed` (a failed build with its CodeBuild log) to Churner
  itself, then deletes the pull request's superseded images. A build that
  finishes after its pull request closed deploys nothing. The job's check no
  longer turns red when the preview fails after its build started: Churner's
  preview record carries that, and Churner gates a ticket that needs the
  preview on that record. The teardown job now FAILS when the stack refuses
  the teardown, and reports `destroyed` only once the stack removed the
  preview or committed to removing it. A cancelled run (replaced by a newer
  run of the same pull request) reports nothing — it is not a failure. The
  settings fetch calls only a bare `https://` tracker origin. Same inputs as
  v7. Needs a stack that reports
  `PreviewBuildEventsRuleName`; Churner moves a repository onto `@v8` only
  then.
- **v7** — new optional input `runs-on` (JSON; default `"ubuntu-latest"`)
  picks the runner both jobs run on, so a repository whose GitHub-hosted
  runners are unavailable can run its previews on its own self-hosted
  runners. Each job runs in a per-pull-request concurrency group with
  `cancel-in-progress`, the run number is sent to the controller as
  `runOrder` on `deploy` and `live`, and a deploy the controller answers
  `superseded` (a newer run already serves this preview) passes without
  reporting anything. A caller passing no `runs-on` behaves as on v6.
- **v6** — previews run on Fargate only. Each pull request is one ECS
  service with its own CPU and memory limit, deployed through the stack's
  controller function, put to sleep after the stack's idle time and woken by
  its next request; a deploy past the open-preview limit is queued, never
  refused. New inputs `runtime` (only `fargate`) and `controller-function`
  (required). The shared preview host, the SSM path and the inputs
  `host-instance-id` and `scripts-base-url` are gone; a caller asking for any
  other runtime fails before anything is built. Each commit is built as its
  own image tag (`pr-<N>-<sha>`); once a commit's preview serves, the pull
  request's earlier images and source archives are deleted in the same run,
  and closing the pull request deletes the rest. Needs a stack that reports
  `PreviewControllerFunctionName`; Churner moves a repository onto `@v6`
  only then.
- **v5** — a commit with no root `Dockerfile` builds and reports nothing.
- **v4** — the build uploads the commit to the stack's build-context bucket
  instead of letting CodeBuild clone it.

## Calling it

```yaml
name: Preview

on:
  pull_request:
    types: [opened, synchronize, reopened, closed]

concurrency:
  group: preview-${{ github.repository }}-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  preview:
    permissions:
      id-token: write     # mint the OIDC assertion for the deployer role
      contents: read      # check out the pull request's head commit
    uses: churner-ai/preview-workflow/.github/workflows/preview.yml@v11
    with:
      project: ACME
      preview-zone: preview.example.com
      role-arn: arn:aws:iam::111122223333:role/churner-preview-deployer-acme
      codebuild-project: churner-preview-acme
      build-context-bucket: churner-preview-acme-src-111122223333
      secrets-prefix: acme/preview
      aws-region: us-east-2
      health-path: /api/health
      runtime: fargate
      controller-function: churner-preview-acme-controller
    secrets:
      preview-token: ${{ secrets.CHURNER_PREVIEW_TOKEN }}
  # Churner reads the preview from this Deployment: `success` once the
  # preview answers, failed when the preview job failed.
  deployment:
    needs: preview
    if: ${{ always() && github.event.action != 'closed' && (needs.preview.result == 'success' || needs.preview.result == 'failure') }}
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions: {}
    environment:
      name: preview-pr-${{ github.event.pull_request.number }}
      url: https://${{ github.event.pull_request.number }}.preview.example.com
    steps:
      - if: ${{ needs.preview.result != 'success' }}
        run: exit 1
      - env:
          PREVIEW_URL: https://${{ github.event.pull_request.number }}.preview.example.com
        run: until curl -fsS --max-time 10 --proto '=https' -o /dev/null "$PREVIEW_URL/"; do sleep 15; done
  # A close without a merge: the preview is destroyed.
  retire-deployment:
    if: ${{ github.event.action == 'closed' && github.event.pull_request.merged != true }}
    runs-on: ubuntu-latest
    permissions:
      deployments: write
    steps:
      - env:
          GH_TOKEN: ${{ github.token }}
          ENVIRONMENT: preview-pr-${{ github.event.pull_request.number }}
        run: |
          for id in $(gh api "repos/${GITHUB_REPOSITORY}/deployments?environment=${ENVIRONMENT}" --jq '.[].id'); do
            gh api -X POST "repos/${GITHUB_REPOSITORY}/deployments/${id}/statuses" -f state=inactive > /dev/null
          done
```

Churner generates this caller for you and keeps it current.

`permissions` goes on **your** job, not inside the reusable workflow — a
called workflow can only narrow what the caller was granted. Three things
have to be true or the role assume fails, all three inherited from the
stack's trust policy:

- `id-token: write`, or there is no OIDC token to present;
- **no `environment:` on the calling job** (the `preview` job; the
  `deployment` job assumes no role) — an environment adds
  `:environment:<name>` to the token's `sub` claim, which no longer matches
  the `repo:<owner>/<repo>:pull_request` the role trusts;
- **the pull request is not from a fork.** GitHub does not issue a writable
  id-token to a fork's `pull_request`, and the trust policy would not accept
  one. Previews for forks need a different, deliberately-reviewed mechanism;
  this does not provide one.

## Inputs

| Input | Required | Default | Meaning |
|---|---|---|---|
| `project` | yes | — | Churner project key, e.g. `ACME`. |
| `preview-zone` | yes | — | The stack's `PreviewBaseDomain` output. Previews answer at `<pr>.<preview-zone>` — `preview.<your domain>` on your own domain, `<key>.churner.dev` itself on the Churner domain. Replaces v3's `domain`. |
| `role-arn` | yes | — | The stack's `churner-preview-deployer-<projectKey>` role. |
| `codebuild-project` | yes | — | The stack's CodeBuild project, `churner-preview-<projectKey>`. |
| `build-context-bucket` | yes | — | The stack's `PreviewBuildContextBucket` output, `churner-preview-<projectKey>-src-<account>`. The pull request's source is uploaded here and built from it. New in v4. |
| `secrets-prefix` | yes | — | Secrets Manager prefix the stack was configured with. |
| `aws-region` | yes | — | Region the preview stack lives in. |
| `health-path` | no | `/` | Rooted path the readiness gate (the stack's events function, from v8) polls. |
| `ttl-hours` | no | `48` | Stamped onto the preview's service by the controller; the preview's own expiry deadline removes it once expired. Match the module's `PreviewTtlHours`. Left at `48`, the "Fetch preview settings" step (below) reads whatever the project's Previews settings card has saved and uses that instead; set this explicitly and it wins. |
| `max-open-previews` | no | `''` | Match the module's `PreviewMaxOpenPreviews`. Reaches the controller on every run, so a changed limit takes effect on the very next push; a deploy past it is queued and starts by itself when a slot frees. Left empty, the "Fetch preview settings" step reads whatever is saved on the Previews settings card and uses that instead; set this explicitly and it wins. |
| `runtime` | no | `fargate` | Where previews run. `fargate` is the only value; anything else fails the job before it builds. New in v6. |
| `controller-function` | yes | — | The stack's `PreviewControllerFunctionName` output. The deployer role may invoke this function and nothing else. New in v6. |
| `tracker-url` | no | `https://churner.ai` | Base URL of your Churner instance. https only. |
| `target` | no | `''` | The Dockerfile stage to build. Empty builds the last stage. Churner's caller passes the `.churner/preview.json` `design.target` for a pull request labelled `churner-design`. New in v13. |
| `build-size` | no | `''` | The CodeBuild compute type the build runs at, `BUILD_GENERAL1_SMALL` to `BUILD_GENERAL1_2XLARGE`. Empty runs at the stack's own size (`.churner/image-build.json`). Churner's caller passes the `.churner/preview.json` `design.size` for a pull request labelled `churner-design`. New in v13. |
| `runs-on` | no | `"ubuntu-latest"` | The runner both jobs run on, as JSON: a label string, or an array of a self-hosted runner's labels, e.g. `'["self-hosted","linux","x64"]'`. A self-hosted runner needs bash, git, curl, jq and AWS CLI v2 on PATH (no Docker: CodeBuild builds the image), and egress to GitHub, AWS and your Churner instance. New in v7. |

| Secret | Required | Meaning |
|---|---|---|
| `preview-token` | yes | The project's Churner preview token, from the project's Access settings. |

## Repository conventions

Two optional files in the pull request's head commit, read by the workflow and
sent to the controller. Neither is a secret; both are ordinary repository content.

### `.churner/preview/seed.sql`

Applied **once**, when a pull request's database is first created. A second
push to the same pull request re-runs everything else but leaves the database
alone — re-seeding would wipe whatever a reviewer typed into the preview
between the two pushes, which looks from outside exactly like the application
losing data. Capped at 60 000 bytes. It is uploaded next to the build
context and run by the preview's database-setup task. Full convention: [`docs/customer/preview-seed.md`](https://churner.ai/docs/preview-seed).

### `.churner/preview/secrets`

One environment-variable name per line; blank lines and `#` comments ignored.

```
STRIPE_SECRET_KEY
SENDGRID_API_KEY
```

Each name `NAME` is injected by ECS from `<secrets-prefix>/NAME` under the
stack's task execution role, and reaches the container as `NAME`. There is no
wildcard and no enumeration: neither the deployer role nor the task holds
`secretsmanager:ListSecrets`, so the set of names comes from this file rather
than from a listing of the prefix.

A line that is not a legal environment-variable name (letters, digits and
underscore, not starting with a digit) **fails the job** with the offending
line quoted. It is not scrubbed into something legal: deleting the space from
`MY KEY` would inject a `MYKEY` nobody named, from a secret nobody meant.
A secret that cannot be read stops the preview's task from starting, and the
job reports why. `PORT` and `DATABASE_URL` are refused if named here, because
the controller sets both.

A line written `NAME:generate` names a secret the application owns (a signing
key, an encryption key, an internal token). When `<secrets-prefix>/NAME` does
not exist the controller creates it with 48 random bytes, base64url, tagged
`churner-generated=true`. An existing secret is never overwritten. Any other
`:suffix` fails the job.

**Rollout order for an existing repository.** (1) Apply the stack update the
Access page offers — it adds only the create grant. (2) Move the repository's
callers onto a workflow version that understands the form (this workflow at
`@v3` or later for previews, the release workflow at `@v1.3`) — Churner opens its
"Update Churner workflows" pull request for that by itself, and the project's
Build tab shows where it is. (3) Only then add
`NAME:generate` lines: a caller on an older version rejects the form and fails
every deploy, which is why Churner's agent writes the line only after checking
the pin.

## The build never fetches from GitHub

From v4 the pull request's source travels from the runner's own checkout:
the workflow `git archive`s the exact head commit, uploads it to the stack's
build-context bucket, and starts CodeBuild with `--source-location-override`
naming that object — the project's own source is S3, at the bucket's
`build-contexts/` prefix, so only the location changes per build. The build
holds no GitHub credential and needs none, so a private repository needs no
CodeBuild source credential. The bucket keeps each upload for 7 days.

It needs a stack applied since the bucket existed. Churner moves a
repository onto `@v4` only once the stack reports the bucket; an upload that
finds none fails with one line saying to apply the stack update from
Churner's Infrastructure page.

## What runs where

| Step | Where | AWS action used |
|---|---|---|
| assume the deployer role | runner | `sts:AssumeRoleWithWebIdentity` (the role's trust policy) |
| fetch preview settings | runner | `GET …/api/projects/:key/previews/settings`, the preview token as bearer — fail-soft |
| upload the head commit (`git archive`, no history) to `build-contexts/<repo>/<pr>/<sha>.tar.gz` | runner | `s3:PutObject` |
| start the image build from that upload, the deploy request on it | runner | `codebuild:StartBuild` (source overridden to the upload) — the job ends here |
| build the image, reusing the project's cached layers | CodeBuild | the build role: push/pull on the stack's own registry |
| hear the finished build, read it back | events function | the stack's build-finished rule; `codebuild:BatchGetBuilds` on the stack's project |
| register the task, create or update the service, route `<pr>.<preview-zone>` | events function | the controller's own role |
| inject the database URL and app secrets | **ECS** | the stack's task execution role |
| readiness gate, superseded-image clean-up | events function | the controller's own role |
| teardown on close | runner | `lambda:InvokeFunction` |
| the `preview-pr-<n>` Deployment Churner reads | your `deployment` / `retire-deployment` jobs | — |

The database password and the application secrets never reach the runner.
The one credential that does cross the runner is the Churner preview token,
which reads the project's saved preview settings; it reaches curl on stdin,
never a command line.

## What your image has to do

**Have a `Dockerfile` at the repository root** — the build is `docker build .`
on the uploaded commit (with `--target <stage>` when `target` names one). A commit without one has no app to preview yet: the
job builds nothing, writes "Nothing to preview yet" to its summary, and
passes — unless an earlier commit of the same pull request left a preview
running, which it destroys through the controller. That clean-up is
fail-soft.

**Listen on `$PORT`** (8080). A container that hard-codes another port never
answers the readiness gate.

**Run within the task's limits.** CPU and memory are the stack's Fargate
settings (512 CPU units and 1 GiB by default). A task that runs out of memory
is stopped and the record says "out of memory (limit N MiB)". The root
filesystem is read-only; `/tmp` is writable. A framework that writes a cache,
socket or PID file elsewhere will not start — put those under `/tmp`.

`DATABASE_URL` points at `preview_<pr>` on the stack's Postgres. Read it like
any other environment variable; the runner never sees the password.

## Developing this workflow

Authored in the [churner monorepo](https://github.com/churner-ai/churner)
under `github-actions/preview-workflow/`. The standalone
`churner-ai/preview-workflow` repository is a published copy — a patch made
there is overwritten by the next release without ever having run against the
tests.

Churner's production server is its only publisher: when a release goes live
in production, the server publishes each artefact `PUBLISHED_ARTEFACTS` lists
that the release changed. `uses:` resolves a reusable workflow only under
`.github/workflows/`, so the publish copies **two files**, beside a
`PUBLISHED.md` naming the build they came from:

```
workflow.yml  ->  .github/workflows/preview.yml
README.md     ->  README.md
```

Tags are immutable once published: `@v5` keeps serving exactly what every
caller still pinned to it runs, and a change publishes the next tag.

```
# from a churner monorepo checkout
cd shared && npx vitest run tests/preview-workflow.test.ts
```

The suite lints the YAML with `actionlint` when it is on PATH and skips that
one check, by name, when it is not.
