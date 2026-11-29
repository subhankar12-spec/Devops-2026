# Rebuild the Narx Commerce DevOps Platform from Scratch

Nov 28, 2026 · @Devops Prep

## Overview: what you are building

You will build a GitOps delivery platform in which every service image is built once, tested, signed, and then promoted unchanged from Dev to QA to Production by reviewed pull requests, with Argo CD reconciling a single-node Kubernetes cluster to whatever Git says.

This guide is modelled on the public `Narx-Space-Prod` repositories (`platform-ci`, `platform-gitops`, `platform-infrastructure` and the three service repos). File names below point at those repos so you can compare your version with a working one. You start with only the app repos.

### The repos you will create

| Repo | Role | You build it in |
| --- | --- | --- |
| Service repos (frontend, catalogue, orders + cart) | Application code, Dockerfile, a \~25 line `ci.yml` caller | Parts 2 and 4 |
| `platform-ci` | Reusable GitHub Actions workflows plus the runtime integration-test harness | Part 3 |
| `platform-infrastructure` | Cluster bootstrap scripts (kind, Cilium, Argo CD install, RBAC, secrets), monitoring, operator docs | Parts 5 and 9 |
| `platform-gitops` | Helm charts, per-environment values, Argo CD Applications, delivery scripts and promotion workflows | Parts 6, 7 and 8 |

### The core design rules

1. **Build once, promote the digest.** Dev, QA and Production all run the same `image@sha256:` that CI tested. Nothing is rebuilt.
2. **Git is the deploy button.** A merged change to `environments/<env>/release.json` is the deployment. Nobody runs `kubectl apply` for releases.
3. **Trust is verified, not assumed.** Promotion code re-checks cosign signatures, provenance and the source CI run before it opens a PR.
4. **Evidence comes from an independent observer.** Argo CD Notifications post `narx/deploy-<env>` commit statuses, and the delivery workflows only trust statuses from that bot.
5. **Humans approve Production only.** Dev and QA release PRs auto-merge after checks. Production waits for a code-owner review.

### The build order

Build in this order, because each part needs the one before it.

1. GitHub organization, Apps, environments, secrets and branch rules (Part 1)
2. Make each app repo build, test and run as a non-root container (Part 2)
3. Write the reusable CI in `platform-ci` (Part 3)
4. Point each app repo at it (Part 4)
5. Stand up the cluster, Argo CD and Rollouts (Part 5)
6. Write the Helm charts (Part 6)
7. Write the GitOps repo and Argo Applications (Part 7)
8. Write the delivery automation and promotion workflows (Part 8)
9. Add monitoring, public access and automatic recovery (Part 9)
10. Run the first release end to end (Part 10)

### Prerequisites

| Need | Detail |
| --- | --- |
| Host | A Linux machine you control, with Docker. Plan for several GB of free RAM: each environment namespace has a memory quota of about 1.5 GiB of requests, plus Argo CD and monitoring. This is my estimate, not a figure from the repos. |
| CLI tools | `git`, `gh`, `docker`, `kind`, `kubectl`, `helm` (the reference repos pin v3.22.0), `cosign` (v3.1.4 in the reference), `python3` with PyYAML |
| GitHub | An organization you can create repos, Apps and rulesets in. The reference repos are public. Rulesets and environment protection on private repos need a paid plan. |
| Registry | GHCR under the same organization (no separate account) |
| Code quality | A SonarQube or SonarCloud project and token |
| Optional | A Cloudflare account for a tunnel to public hostnames, a Slack incoming webhook, Razorpay test keys for the app's payment flow |

### How to use this guide

Each part ends with a **checkpoint**: a concrete thing you can run or see before moving on. If a checkpoint fails, stop and fix it. Later parts assume the earlier ones work.

## Part 1: GitHub organization setup

The delivery graph runs on three identities, three kinds of secret and two branch rules, so set them up first. Everything later assumes these exist. Replace `ORG` with your organization name throughout.

### 1.1 Create the repositories

Create `platform-ci`, `platform-gitops` and `platform-infrastructure` next to your three app repos. In the reference setup the service repos are named `commerce-frontend`, `commerce-catalogue` and `commerce-orders`. The delivery code maps components to repos in a `COMPONENTS` table, so keep your names consistent with that table (Part 8).

```bash
for r in platform-ci platform-gitops platform-infrastructure; do
  gh repo create ORG/$r --public --add-readme
done
```

### 1.2 Create two GitHub Apps

The design separates *who changes release state* from *who reports deployment health*. Using two Apps means the code that opens promotion PRs cannot also fake a healthy deployment.

| App | Purpose | Repository permissions | Installed on |
| --- | --- | --- | --- |
| **Release App** | Sends the `ci-started` dispatch, opens and refreshes release PRs, enables auto-merge, sends recovery dispatches | Contents: read and write. Pull requests: read and write. | `platform-gitops` |
| **Observer App** | Used by Argo CD Notifications to post the `narx/deploy-<env>` commit statuses | Commit statuses: read and write. Metadata: read. | `platform-gitops` |

For each App:

1. In the organization go to Settings, Developer settings, GitHub Apps, New GitHub App. Turn webhooks off. Set only the permissions above.
2. Generate a private key (a `.pem` file) and install the App on `platform-gitops` only.
3. Note three values: the numeric **App ID**, the numeric **installation ID**, and the bot login (`<app-slug>[bot]`). Find the bot's numeric user ID with `gh api users/<app-slug>%5Bbot%5D --jq .id`.

Keep the `.pem` files outside any repository, with owner-only permissions (`chmod 600`).

### 1.3 Identities that are hard-coded in the reference code

The reference repos bake in their own bot and reviewer identities. When you rebuild, search for each of these and replace it with yours.

| Where | What to replace |
| --- | --- |
| `scripts/delivery.py` (`open_pr`) | The release bot name and email `narx-local-commerce-release[bot]` plus its numeric ID `352511280`, and the production reviewer login `Code-S-12` |
| `.github/workflows/recovery.yml` | Sender check: release bot login and ID `352511280` |
| `platform-infrastructure/local/recovery_dispatcher.py` | `OBSERVER` login and `OBSERVER_ID` `352518969`, and `REPOSITORY` |
| `scripts/delivery.py` (`current_recovery_event`) | Observer ID `352518969` |
| `policy/review-ruleset.json` | The review team's numeric ID (`20254182`) |
| Everywhere | The organization name `Narx-Space-Prod` and the `ghcr.io/narx-space-prod/commerce-` image prefix |

```bash
# Find every hard-coded identity in a checkout
grep -rnE "352511280|352518969|Code-S-12|20254182|Narx-Space-Prod|narx-space-prod" .
```

The numeric IDs matter because the code checks `login` **and** `id`. A login alone can be spoofed by a user who registers a similar name.

### 1.4 Variables and secrets

`vars` and `secrets` in a reusable workflow resolve in the **caller's** repository. So set the following on every service repo and on `platform-gitops`. An organization-level value restricted to those repos is simplest.

| Name | Kind | Value | Used by |
| --- | --- | --- | --- |
| `DELIVERY_ENABLED` | variable | `false` until Part 10, then `true` | Every publish, intake and delivery job |
| `NARX_RELEASE_APP_ID` | variable | Release App ID | `intake.yml`, `reusable-release-stage.yml` |
| `NARX_DEPLOYMENT_BOT_LOGIN` | variable | Observer bot login, ending in `[bot]` | `delivery.py` (`healthy()`) |
| `SONAR_PROJECT_KEY`, `SONAR_ORGANIZATION` | variable | From SonarCloud | `sonar.yml` |
| `SONAR_SERVER_URL` | variable, optional | Defaults to `https://sonarcloud.io` | `sonar.yml` |
| `NARX_RELEASE_APP_PRIVATE_KEY` | secret | Contents of the Release App `.pem` | `intake.yml`, release stage |
| `SONAR_TOKEN` | secret | Sonar analysis token | `sonar.yml` |

`DELIVERY_ENABLED` is the master switch. Every publish, release and delivery step is guarded by `vars.DELIVERY_ENABLED == 'true'`. Leaving it `false` lets you test the CI half in isolation.

```bash
# Example for one repo; repeat for each service repo and platform-gitops
gh variable set DELIVERY_ENABLED   --body false           --repo ORG/commerce-orders
gh variable set NARX_RELEASE_APP_ID --body 123456          --repo ORG/commerce-orders
gh secret   set NARX_RELEASE_APP_PRIVATE_KEY --repo ORG/commerce-orders < release-app.pem
gh secret   set SONAR_TOKEN                   --repo ORG/commerce-orders
```

### 1.5 Environments

Create a `gitops-release` environment in each repo. The intake job and the release-mutation job both declare `environment: gitops-release`, which gives you one place to add protection later. In `platform-gitops` also create `dev`, `qa` and `production`, which the master workflow's verification jobs use. Add required reviewers to `production` if you want a second gate.

```bash
for env in gitops-release dev qa production; do
  gh api -X PUT repos/ORG/platform-gitops/environments/$env
done
for repo in commerce-frontend commerce-catalogue commerce-orders; do
  gh api -X PUT repos/ORG/$repo/environments/gitops-release
done
```

### 1.6 Branch rules

**Service repos, `main`:** require a pull request and the CI checks, and block force pushes. The `CODEOWNERS` file in the reference is one line: `* @ORG/code-reviewers`.

**`platform-gitops`, `main`:** this is the rule that makes the design work. It requires one approval from a review team on every path **except** the Dev and QA release files, so the bot's Dev and QA PRs merge without a person while anything else needs review.

```json
{
  "name": "GitOps path-scoped human review",
  "target": "branch",
  "enforcement": "active",
  "bypass_actors": [],
  "conditions": { "ref_name": { "include": ["refs/heads/main"], "exclude": [] } },
  "rules": [
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": true,
        "required_reviewers": [
          {
            "minimum_approvals": 1,
            "file_patterns": ["**", "!environments/dev/release.json", "!environments/qa/release.json"],
            "reviewer": { "id": 0, "type": "Team" }
          }
        ]
      }
    }
  ]
}
```

Set `reviewer.id` to your team's numeric ID (`gh api orgs/ORG/teams/code-reviewers --jq .id`), then apply it:

```bash
gh api -X POST repos/ORG/platform-gitops/rulesets --input review-ruleset.json
```

Three extra settings are needed, and they are not in that JSON file:

1. **Enable auto-merge** in the `platform-gitops` repo settings. `delivery.py` calls `gh pr merge --auto --squash`, and that fails if the repo does not allow auto-merge.
2. **Add required status checks** to the same ruleset: the `platform-gitops` CI jobs and the `narx/release-verification` status. Auto-merge waits only for *required* checks. With none required, GitHub would merge the release PR immediately and skip verification.
3. **Keep `bypass_actors` empty**, so nobody, including admins, can skip the Production review.

Path-scoped required reviewers is a newer GitHub ruleset feature. I did not verify which plans include it, so check your plan before relying on it. If it is unavailable, you can approximate it with `CODEOWNERS` plus a rule that requires code-owner review, and keep the Dev and QA files out of `CODEOWNERS`. That is what the reference's `.github/CODEOWNERS` does with its two `release.json` lines.

### 1.7 Actions policy and package access

- In Settings, Actions, General, allow only GitHub-authored and explicitly pinned third-party actions. The reference pins every action to a full commit SHA with a version comment, for example `actions/checkout@3d3c42e5… # v7.0.1`.
- Container packages publish to `ghcr.io/ORG/commerce-<name>`. The first push creates a private package. Link each package to its repo (package settings, Manage Actions access) so the workflow's `GITHUB_TOKEN` can write to it.

### Checkpoint

In `platform-gitops`, add a throwaway workflow that mints an App token and reads the repo. If it prints the repo name, the Release App, its key, its ID variable and the `gitops-release` environment all work.

```yaml
name: app-token-smoke
on: workflow_dispatch
jobs:
  t:
    runs-on: ubuntu-24.04
    environment: gitops-release
    steps:
      - uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0
        id: app
        with:
          app-id: ${{ vars.NARX_RELEASE_APP_ID }}
          private-key: ${{ secrets.NARX_RELEASE_APP_PRIVATE_KEY }}
          owner: ORG
          repositories: platform-gitops
          permission-contents: write
      - run: gh api repos/${{ github.repository }} --jq .full_name
        env: { GH_TOKEN: "${{ steps.app.outputs.token }}" }
```

Delete it afterward.

## Part 2: Make each app repo pipeline-ready

The shared pipeline treats every app as a black box with one contract: a Dockerfile with three named stages (`test`, `analysis`, `runtime`) that runs as a non-root user and answers two health URLs. If your repos meet this contract, the pipeline in Part 3 works unchanged for all of them.

### 2.1 The Dockerfile contract

| Stage | What it must do | Why the pipeline needs it |
| --- | --- | --- |
| `test` | Install dependencies, run unit tests with coverage. A failing test fails the image build. | Tests run as a side effect of the one build, so the tested code and the shipped code cannot drift. |
| `analysis` | A `FROM scratch` stage that copies out only the coverage report (and for Java, compiled classes and libraries). | The pipeline exports this stage to a folder and hands it to Sonar, without needing the toolchain on the runner. |
| `runtime` | The smallest image that runs the app, as uid `10001`, with no build tools. | This is the image that gets scanned, signed and deployed. |

The pipeline builds `--target runtime`, which pulls in `test` through `COPY --from=test`, so the tests are part of that build. It later builds `--target analysis` from the layer cache.

### 2.2 What each reference app produces

| App | Port | Coverage file in the `analysis` stage | Test command inside `test` |
| --- | --- | --- | --- |
| `commerce-frontend` (Node 22) | 8080 | `/lcov.info` | `npm run test:coverage` (uses `c8` over `node --test`) |
| `commerce-catalogue` (Go) | 8081 | `/coverage.out` | `gofmt`, `go vet`, `go test -coverprofile` |
| `cart` (Python, inside the orders repo) | 8082 | `/coverage.xml` | `coverage run -m pytest`, then `coverage xml` |
| `commerce-orders` (Spring Boot, Java 21) | 8083 | `/jacoco.xml`, plus `/classes`, `/test-classes`, `/libraries` | `mvn verify` with the JaCoCo plugin |

Orders is one repo that builds **two images**. The root `Dockerfile` builds Orders, and `cart/Dockerfile` builds the cart. The pipeline runs its build job twice for that repo.

### 2.3 A template to copy

This is the shape every reference Dockerfile follows. It is Node, but the stage names and ordering are the contract, not the language.

```dockerfile
# 1. Pin base images by digest. Never use :latest.
FROM node:22-alpine@sha256:<digest> AS test
WORKDIR /app
COPY package*.json ./
RUN npm ci --ignore-scripts
COPY src ./src
COPY public ./public
COPY tests ./tests
# Tests and coverage run here. A failure stops the build.
RUN npm run test:coverage

# 2. Export only what Sonar needs.
FROM scratch AS analysis
COPY --from=test /app/coverage/lcov.info /lcov.info

# 3. Final image: copy artifacts from the tested stage, then drop privileges.
FROM node:22-alpine@sha256:<digest> AS runtime
WORKDIR /app
COPY --from=test --chown=10001:10001 /app/package.json ./
COPY --from=test --chown=10001:10001 /app/src ./src
COPY --from=test --chown=10001:10001 /app/public ./public
USER 10001:10001
EXPOSE 8080
CMD ["node", "src/server.js"]
```

Get a digest for a base image like this:

```bash
docker buildx imagetools inspect node:22-alpine --format '{{json .Manifest.Digest}}'
```

The other three apps differ only inside the stages:

- **Go (catalogue):** one `build` stage does `gofmt -l`, `go vet`, `go test -coverprofile=/coverage.out` and `go build`. The `runtime` stage is plain Alpine with the static binary copied in. The `analysis` stage is named `analysis` like the others.
- **Python (cart):** hashed wheels are built in a `dependencies` stage with `pip wheel --require-hashes`, then installed with `--no-index`. This is a supply-chain control: a package version that changes upstream cannot enter the build.
- **Java (orders):** a `dependencies` stage runs `mvn dependency:go-offline`, the `test` stage runs `mvn verify` and copies test dependencies to `target/sonar-libraries`, and the runtime is `eclipse-temurin:21-jre-alpine`.

### 2.4 The runtime contract

The Kubernetes chart in Part 6 hard-codes these assumptions, so the apps must honour them.

1. **Non-root.** Run as uid and gid `10001`. The chart sets `runAsNonRoot: true`, and the pipeline's build job fails if the image's configured user is root.
2. **Read-only filesystem.** The chart sets `readOnlyRootFilesystem: true` and mounts a 64 MiB `emptyDir` at `/tmp`. Your app may write only to `/tmp`. Check that your framework does not try to write caches or logs elsewhere.
3. **Two health endpoints** on the app's own port:
   - `GET /health/live`: returns 200 if the process is up. It must not touch dependencies.
   - `GET /health/ready`: returns 200 only when the app can serve traffic, otherwise 503. For Orders this includes the database. For the frontend it fans out to the catalogue, cart and Orders readiness URLs.
4. **Configuration from environment variables only.** The chart injects database URLs, service URLs and secrets through `env`. Nothing is baked into the image.
5. **A metrics endpoint** if you want Part 9 to scrape it (`/metrics`, or `/actuator/prometheus` for Spring).

Spring Boot readiness in the reference is configured like this:

```properties
management.endpoints.web.exposure.include=health,prometheus
management.endpoint.health.probes.enabled=true
management.endpoint.health.group.readiness.include=readinessState,db
management.endpoint.health.show-details=never
```

And the Go catalogue serves them with the standard library:

```go
m.HandleFunc("GET /health/live", func(w http.ResponseWriter, r *http.Request) {
    writeJSON(w, http.StatusOK, map[string]string{"status": "ok"})
})
m.HandleFunc("GET /health/ready", func(w http.ResponseWriter, r *http.Request) {
    // return 503 when the upstream commerce service is unreachable
})
```

The reference tests also assert that health responses are `Cache-Control: no-store` and that JSON responses carry `X-Content-Type-Options: nosniff`. They are cheap to add and the integration harness in Part 3 relies on the 200 and 503 behaviour.

### 2.5 Repo hygiene the pipeline checks

- Commit dependency lock files (`package-lock.json`, `go.sum` if any, `requirements*.txt` with hashes, and `pom.xml` with pinned plugin versions).
- Add a `.dockerignore` so `node_modules`, `.git` and test output stay out of the build context.
- Add `CODEOWNERS` and a pull request template.
- Do not commit secrets. Part 3 runs `gitleaks` over the full history and fails the build on a hit.

### Checkpoint

For each app repo, these three commands must all work locally.

```bash
# 1. The runtime image builds, and tests ran inside the build
docker build --target runtime -t app:test .

# 2. The analysis stage exports the coverage file
docker build --target analysis --output type=local,dest=./analysis-out .
ls analysis-out        # lcov.info / coverage.out / coverage.xml / jacoco.xml

# 3. The image runs as the contract says
docker run --rm -d --name probe --read-only --tmpfs /tmp --cap-drop ALL \
  --security-opt no-new-privileges -p 18080:8080 app:test
curl -fsS localhost:18080/health/live
docker inspect app:test --format '{{.Config.User}}'   # expect 10001:10001
docker rm -f probe
```

If step 3 fails with a permission error, your app is writing outside `/tmp`. Fix it now, because the cluster will enforce the same restriction.

## Part 3: Build the reusable CI in platform-ci

You write the CI once, in `platform-ci`, as GitHub *reusable workflows*, and every app repo calls it. A fix to the pipeline then lands in one place, and a service repo cannot weaken it. This part builds the pipeline in the order of its jobs.

### 3.1 Layout and design rules

```text
platform-ci/
├── .github/workflows/
│   ├── application.yml   # entry point every app repo calls
│   ├── workflows.yml     # actionlint + gitleaks
│   ├── build.yml         # build, test, coverage, integration, Trivy
│   ├── sonar.yml         # quality gate
│   ├── service.yml       # push, cosign sign and attest
│   ├── release.yml       # GitHub Release carrying release.json
│   ├── evidence.yml      # machine-readable gate results
│   ├── intake.yml        # tells platform-gitops "CI started"
│   ├── helm.yml          # reusable chart validation (used by platform-gitops, Part 6)
│   └── ci.yml            # platform-ci's own tests
├── integration/
│   ├── action.yml        # composite action wrapping the harness
│   ├── runner.py         # disposable-container integration tests
│   └── upstream.py       # fake backend for the front-end services
└── tests/                # unit tests for the pipeline itself
```

Five rules shape every file. Keep them even if you simplify other things.

1. **Pin everything.** Every third-party action is a full commit SHA with a version comment. Every downloaded tool (actionlint, gitleaks, Trivy) is a pinned version checked against a SHA256.
2. **Least privilege.** The workflow default is `permissions: contents: read`. Only the publish job gets `packages: write` and `id-token: write`.
3. **Allowlists, not inputs.** Each job validates that the component, repository and build context match a hard-coded table, so a caller cannot make the pipeline publish something it should not.
4. **Build once.** The image that was tested is exported as a tarball artifact and the publisher pushes exactly that image.
5. **Everything is gated.** Anything that publishes or releases requires a push to `main` **and** `vars.DELIVERY_ENABLED == 'true'`.

### 3.2 The entry point: `application.yml`

This is the only workflow an app repo calls. It wires the jobs together. The version below keeps the reference's structure with the long `if:` conditions shortened. In the real file those conditions also check `!cancelled()` and the results of the jobs each job needs.

```yaml
name: Reusable - Application pipeline
on:
  workflow_call:
    inputs:
      application: { required: true, type: string }   # frontend | catalogue | orders
    secrets:
      SONAR_TOKEN: { required: true }
      NARX_RELEASE_APP_PRIVATE_KEY: { required: true }
permissions:
  contents: read

jobs:
  validate:                      # 01 source policy
    uses: ./.github/workflows/workflows.yml

  intake:                        # 00 tell platform-gitops, in parallel with the build
    needs: validate
    if: github.event_name == 'push' && github.ref == 'refs/heads/main' && vars.DELIVERY_ENABLED == 'true'
    uses: ./.github/workflows/intake.yml
    secrets:
      NARX_RELEASE_APP_PRIVATE_KEY: ${{ secrets.NARX_RELEASE_APP_PRIVATE_KEY }}

  build:                         # 02 build, test, scan
    needs: validate
    uses: ./.github/workflows/build.yml
    with: { component: "${{ inputs.application }}" }

  cart:                          # 02 only for the orders repo: its second image
    if: inputs.application == 'orders'
    needs: validate
    uses: ./.github/workflows/build.yml
    with: { component: cart, context: cart }

  quality:                       # 03 Sonar
    needs: [build, cart]
    if: ${{ !cancelled() && needs.build.result == 'success' && (needs.cart.result == 'success' || needs.cart.result == 'skipped') }}
    uses: ./.github/workflows/sonar.yml
    with:
      organization: ${{ vars.SONAR_ORGANIZATION }}
      project-key: ${{ vars.SONAR_PROJECT_KEY }}
      server-url: ${{ vars.SONAR_SERVER_URL || 'https://sonarcloud.io' }}
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  publish:                       # 04 push + sign (main only)
    needs: [build, quality]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main' && vars.DELIVERY_ENABLED == 'true' && needs.build.outputs.changed == 'true'
    permissions: { contents: read, id-token: write, packages: write }
    uses: ./.github/workflows/service.yml
    with:
      component: ${{ inputs.application }}
      changed: ${{ needs.build.outputs.changed == 'true' }}

  cart-publish:                  # 04 same for the cart image
    needs: [cart, quality]
    if: inputs.application == 'orders' && github.event_name == 'push' && vars.DELIVERY_ENABLED == 'true' && needs.cart.outputs.changed == 'true'
    permissions: { contents: read, id-token: write, packages: write }
    uses: ./.github/workflows/service.yml
    with: { component: cart, changed: true }

  delivery:                      # 05 record a GitHub Release carrying release.json
    needs: [publish, cart-publish]
    permissions: { contents: write, actions: read }
    uses: ./.github/workflows/release.yml
    with:
      releases: |
        [
          {"component":"${{ inputs.application }}","image":"${{ needs.publish.outputs.image }}","digest":"${{ needs.publish.outputs.digest }}"},
          {"component":"cart","image":"${{ needs.cart-publish.outputs.image }}","digest":"${{ needs.cart-publish.outputs.digest }}"}
        ]

  test-evidence:                 # machine-readable gate results for platform-gitops
    needs: [build, cart]
    uses: ./.github/workflows/evidence.yml
    with: { gate: tests, application: "${{ inputs.application }}", primary: "${{ needs.build.result }}", companion: "${{ needs.cart.result }}" }
  quality-evidence:
    needs: quality
    uses: ./.github/workflows/evidence.yml
    with: { gate: quality, application: "${{ inputs.application }}", primary: "${{ needs.quality.result }}" }
  publication-evidence:
    needs: [quality, publish, cart-publish, delivery]
    if: github.event_name == 'push'
    uses: ./.github/workflows/evidence.yml
    with:
      gate: publication
      application: ${{ inputs.application }}
      primary: ${{ needs.publish.result }}
      companion: ${{ needs.cart-publish.result }}
      releases: ${{ needs.delivery.outputs.releases }}   # same JSON array as above
```

Two details are worth understanding before you copy it.

- **Nested `uses: ./.github/workflows/x.yml` resolves from the same commit** as the entry workflow that was pinned by the caller. This is why the file says not to introduce separate platform-ci revisions: one pin gives you one coherent pipeline.
- **The `cart` job exists only for the orders repo**, because that repo builds two images. For frontend and catalogue it is skipped, and the later jobs accept `skipped` as fine.

### 3.3 Source policy: `workflows.yml`

This job fails fast on bad workflow syntax and on leaked secrets, before anything is built. The key idea is that the secret-scan policy is *generated by the pipeline*, so a repo cannot add an ignore file to hide a leak.

```yaml
name: Reusable - Workflow validation
on: { workflow_call: {} }
permissions: { contents: read }
jobs:
  validate:
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with: { persist-credentials: false, fetch-depth: 0 }   # full history for gitleaks
      - name: Install verified actionlint and validate workflows
        env:
          ACTIONLINT_VERSION: 1.7.12
          ACTIONLINT_SHA256: 8aca8db96f1b94770f1b0d72b6dddcb1ebb8123cb3712530b08cc387b349a3d8
        run: |
          archive="$RUNNER_TEMP/actionlint.tar.gz"
          curl --fail --silent --show-error --location \
            "https://github.com/rhysd/actionlint/releases/download/v${ACTIONLINT_VERSION}/actionlint_${ACTIONLINT_VERSION}_linux_amd64.tar.gz" \
            --output "$archive"
          printf '%s  %s\n' "$ACTIONLINT_SHA256" "$archive" | sha256sum --check --strict
          tar -xzf "$archive" -C "$RUNNER_TEMP" actionlint
          "$RUNNER_TEMP/actionlint" -color
      - name: Scan complete fetched history for secrets
        env:
          GITLEAKS_VERSION: 8.30.1
          GITLEAKS_SHA256: 551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb
        run: |
          archive="$RUNNER_TEMP/gitleaks.tar.gz"
          curl --fail --silent --show-error --location --retry 2 \
            "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz" --output "$archive"
          printf '%s  %s\n' "$GITLEAKS_SHA256" "$archive" | sha256sum --check --strict
          tar -xzf "$archive" -C "$RUNNER_TEMP" gitleaks
          printf '[extend]\nuseDefault = true\n' > "$RUNNER_TEMP/gitleaks.toml"
          "$RUNNER_TEMP/gitleaks" git . --log-opts=--all --redact --no-banner \
            --config "$RUNNER_TEMP/gitleaks.toml" --ignore-gitleaks-allow \
            --gitleaks-ignore-path "$RUNNER_TEMP/no-ignored-secrets"
```

Use the current tool versions and SHA256 values from each project's release page when you rebuild. Do not reuse the values above if newer releases exist. Compute the checksum yourself from the official release file.

### 3.4 Build, test and scan: `build.yml`

This is the core job. It runs once per component (twice for the orders repo). Its steps, in order:

| # | Step | Purpose |
| --- | --- | --- |
| 1 | Check out with full history | Needed for the change diff |
| 2 | Validate the component and detect changes | Allowlist check, and skip the build for docs-only changes |
| 3 | Build `--target runtime` once | Runs the unit tests and produces the image |
| 4 | Build `--target analysis` | Exports coverage files from the cache |
| 5 | Bind coverage to this commit | Refuse empty reports, write `source.json` |
| 6 | Verify the image is non-root | Hard stop if root |
| 7 | Component integration tests | Part 3.5 |
| 8 | Trivy scan, SBOM | Block HIGH and CRITICAL |
| 9 | Export the image tarball | Only on a push to main |

**Step 2, allowlist and change detection.** The `expected` table is where you register your repos. Replace the organization name and repo names.

```yaml
- name: Validate component and detect meaningful changes
  id: changes
  run: |
    python3 - <<'PY'
    import json, os, subprocess
    expected = {'frontend':  ('ORG/commerce-frontend',  '.'),
                'catalogue': ('ORG/commerce-catalogue', '.'),
                'orders':    ('ORG/commerce-orders',    '.'),
                'cart':      ('ORG/commerce-orders',    'cart')}
    if expected.get(os.environ['COMPONENT']) != (os.environ['GITHUB_REPOSITORY'], os.environ['BUILD_CONTEXT']):
        raise SystemExit('Unexpected component, repository or build context')
    event = json.load(open(os.environ['GITHUB_EVENT_PATH']))
    base = event.get('pull_request', {}).get('base', {}).get('sha') or event.get('before', '')
    if not base or set(base) == {'0'}:
        changed = True                      # first push: build
    else:
        files = subprocess.check_output(['git','diff','--name-only','-z',base,os.environ['GITHUB_SHA']]).decode().split('\0')
        def relevant(p):
            if not p: return False
            if p.startswith(('.github/workflows/', '.github/actions/')): return True
            if os.environ['COMPONENT'] == 'cart':   return p.startswith('cart/')
            if os.environ['COMPONENT'] == 'orders' and p.startswith('cart/'): return False
            return p not in {'README.md','LICENSE','.github/CODEOWNERS'} and not p.startswith('docs/')
        changed = any(map(relevant, files))
    open(os.environ['GITHUB_OUTPUT'], 'a').write('changed=' + str(changed).lower() + '\n')
    PY
```

`changed` drives everything downstream. When it is `false`, no image is built, scanned or published, and the publication evidence lists no releases, so delivery stops cleanly.

**Steps 3 and 4, build twice, run tests once.** The second build is served from the layer cache that the first one wrote, so the tests do not run again.

```yaml
- uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1
- name: Build tested runtime image once
  if: steps.changes.outputs.changed == 'true'
  uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
  with:
    context: ${{ inputs.context }}
    target: runtime
    load: true            # keep it in the local daemon; nothing is pushed here
    push: false
    tags: narx-check-${{ inputs.component }}:${{ github.sha }}
    labels: |
      org.opencontainers.image.source=https://github.com/${{ github.repository }}
      org.opencontainers.image.revision=${{ github.sha }}
    cache-from: type=gha,scope=${{ inputs.component }}
    cache-to: type=gha,mode=max,scope=${{ inputs.component }}
- name: Export coverage and analysis inputs from cached test stages
  uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
  with:
    context: ${{ inputs.context }}
    target: analysis
    outputs: type=local,dest=${{ runner.temp }}/analysis/${{ inputs.component }}
    cache-from: |
      type=gha,scope=${{ inputs.component }}
      type=gha,scope=analysis-${{ inputs.component }}
    cache-to: type=gha,mode=max,scope=analysis-${{ inputs.component }}
```

The local tag `narx-check-<component>:<full sha>` is a convention the later jobs validate with a regular expression. Keep it exactly.

**Step 5, bind coverage to the revision.** The reference refuses a missing or empty coverage report, checks the counters are sane, and writes a tiny `source.json` so the Sonar job can prove the reports belong to this commit.

```yaml
- name: Bind analysis reports to this source revision
  run: |
    python3 - <<'PYTHON'
    import json, os
    from pathlib import Path
    root = Path(os.environ['RUNNER_TEMP'])/'analysis'/os.environ['COMPONENT']
    expected = {'frontend':'lcov.info','catalogue':'coverage.out','orders':'jacoco.xml','cart':'coverage.xml'}[os.environ['COMPONENT']]
    if not (root/expected).is_file() or (root/expected).stat().st_size == 0:
        raise SystemExit('Required coverage report is missing or empty')
    (root/'source.json').write_text(json.dumps({'repository': os.environ['GITHUB_REPOSITORY'],
        'commit': os.environ['GITHUB_SHA'], 'component': os.environ['COMPONENT']}) + '\n')
    PYTHON
- uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
  with:
    name: analysis-${{ inputs.component }}
    path: ${{ runner.temp }}/analysis/${{ inputs.component }}/
    retention-days: 1
    if-no-files-found: error
```

The reference also parses each format (LCOV, Go cover profile, JaCoCo XML, Cobertura XML) to print a coverage percentage in the job summary. It deliberately sets **no global threshold**, because percentages mean different things across languages. Enforce thresholds in the Sonar quality gate instead.

**Step 6, non-root check.**

```yaml
- name: Verify non-root runtime
  if: steps.changes.outputs.changed == 'true'
  run: |
    user=$(docker image inspect "$IMAGE_TAG" --format '{{.Config.User}}')
    case "$user" in
      ''|root|root:*|0|0:*) echo 'Runtime image must specify a non-root user.' >&2; exit 1 ;;
    esac
```

**Step 8, vulnerability scan and SBOM.** Trivy runs on the exact tested image. The JSON result is converted into a CycloneDX SBOM, and the last command turns any HIGH or CRITICAL finding into a failed build. The ignore file is deliberately empty, so a repo cannot suppress findings.

```yaml
- name: Scan tested image and generate SBOM
  if: steps.changes.outputs.changed == 'true'
  run: |
    mkdir -p release
    : > "$RUNNER_TEMP/no-vulnerability-exceptions"
    trivy image --config /dev/null --scanners vuln --format json \
      --ignorefile "$RUNNER_TEMP/no-vulnerability-exceptions" \
      --output release/vulnerabilities.json "$IMAGE_TAG"
    trivy convert --format cyclonedx --output release/sbom.cdx.json release/vulnerabilities.json
    trivy convert --format table --severity HIGH,CRITICAL --exit-code 1 release/vulnerabilities.json
```

Install Trivy the same way as actionlint: a pinned version, downloaded and checked against a SHA256. Upload `release/` as the `security-<component>` artifact with `if: always()`, because the publisher needs `sbom.cdx.json` later and you want the report even when the scan fails.

**Step 9, hand the tested image to the publisher.** This runs only on a push to `main` with delivery enabled.

```yaml
- name: Export exact tested image for trusted publisher
  if: github.event_name == 'push' && github.ref == 'refs/heads/main' && vars.DELIVERY_ENABLED == 'true' && steps.changes.outputs.changed == 'true'
  run: docker save "$IMAGE_TAG" --output "$RUNNER_TEMP/runtime.tar"
- uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
  if: github.event_name == 'push' && github.ref == 'refs/heads/main' && vars.DELIVERY_ENABLED == 'true' && steps.changes.outputs.changed == 'true'
  with:
    name: runtime-${{ inputs.component }}
    path: ${{ runner.temp }}/runtime.tar
    retention-days: 1
    compression-level: 0
    if-no-files-found: error
```

### 3.5 The integration harness: `integration/`

Unit tests prove the code. The harness proves the *built image* behaves correctly when started the way production starts it. It lives in `platform-ci` so app repos cannot skip it.

`integration/action.yml` is a composite action that runs the harness, then always cleans up by label:

```yaml
name: Narx integration
inputs:
  component: { required: true }
  image: { required: true }
runs:
  using: composite
  steps:
    - shell: bash
      env: { COMPONENT: "${{ inputs.component }}", IMAGE: "${{ inputs.image }}" }
      run: python3 "$GITHUB_ACTION_PATH/runner.py" --component "$COMPONENT" --image "$IMAGE" --report "$RUNNER_TEMP/integration-$COMPONENT.xml"
    - if: always()
      shell: bash
      env: { OWNER: "${{ github.run_id }}-${{ github.job }}-${{ inputs.component }}" }
      run: |
        docker ps -aq --filter "label=narx.integration.owner=$OWNER" | xargs -r docker rm -f
        docker network ls -q --filter "label=narx.integration.owner=$OWNER" | xargs -r docker network rm
```

`runner.py` follows one pattern per component. Write your own version with the same skeleton:

1. Refuse to run unless `GITHUB_ACTIONS=true`, and validate the image name against `^narx-check-<component>:[0-9a-f]{40}$`.
2. Create a labelled Docker network.
3. Start the dependency the component needs: Redis for cart, Postgres 16 for orders (random password, small connection pool), or a tiny HTTP fixture (`upstream.py`) for frontend and catalogue.
4. Start the app image hardened exactly like production: `--read-only`, `--tmpfs /tmp`, `--cap-drop ALL`, `--security-opt no-new-privileges`, publishing only on `127.0.0.1`.
5. Poll `/health/ready` for up to 120 s.
6. Run three contract tests with `unittest`: one happy path, one invalid-input or authorization case, one dependency-failure or session-revocation case. Write JUnit XML to `--report`.

```python
# skeleton of the hardened start used in runner.py
def run_app(self, env):
    return subprocess.check_output([
        'docker','run','-d','--network',self.net,'--label',self.label,
        '--read-only','--tmpfs','/tmp','--cap-drop','ALL',
        '--security-opt','no-new-privileges',
        '-p',f'127.0.0.1::{self.port}', *env, self.image], text=True).strip()
```

If the image only works with a writable root filesystem or extra capabilities, this harness is where you find out, not in production.

### 3.6 Quality gate: `sonar.yml`

It downloads the `analysis-*` artifacts (plus `analysis-cart` for orders), verifies each `source.json` matches this repository, commit and component, then generates a Sonar properties file. The pipeline owns that file, so a repo's own `sonar-project.properties` cannot loosen it.

```yaml
- name: Generate pipeline-owned Sonar settings
  run: |
    cat > "$RUNNER_TEMP/narx-sonar.properties" <<EOF
    sonar.projectKey=${{ inputs.project-key }}
    sonar.organization=${{ inputs.organization }}
    sonar.host.url=${{ inputs.server-url }}
    sonar.qualitygate.wait=true
    sonar.qualitygate.timeout=600
    sonar.scm.provider=git
    sonar.sources=.
    # plus per-language coverage paths, e.g. sonar.javascript.lcov.reportPaths
    EOF
- name: Require token
  run: test -n "$SONAR_TOKEN" || { echo 'SONAR_TOKEN missing' >&2; exit 1; }
  env: { SONAR_TOKEN: "${{ secrets.SONAR_TOKEN }}" }
- uses: SonarSource/sonarqube-scan-action@<pinned-sha> # vX.Y.Z
  env: { SONAR_TOKEN: "${{ secrets.SONAR_TOKEN }}" }
  with:
    args: -Dproject.settings=${{ runner.temp }}/narx-sonar.properties
```

`qualitygate.wait=true` makes the job fail when the gate fails. Per-language coverage property names are in the Sonar docs. For the orders repo the cart report's `<sources>` element is rewritten to `cart`, so paths resolve inside the same repository checkout.

### 3.7 Publish and sign: `service.yml`

This is the only job allowed to push to GHCR or request an OIDC token.

```yaml
name: Reusable - Publish
on:
  workflow_call:
    inputs:
      component: { required: true, type: string }
      changed: { required: true, type: boolean }
    outputs:
      image:  { value: "${{ jobs.publish.outputs.image }}" }
      digest: { value: "${{ jobs.publish.outputs.digest }}" }
permissions: { contents: read }
jobs:
  publish:
    runs-on: ubuntu-24.04
    permissions: { contents: read, id-token: write, packages: write }
    outputs: { image: "${{ steps.push.outputs.image }}", digest: "${{ steps.push.outputs.digest }}" }
    steps:
      - uses: actions/download-artifact@<sha> # vX
        with: { pattern: "*-${{ inputs.component }}", path: ${{ runner.temp }}/in }
      - run: docker load --input "$RUNNER_TEMP/in/runtime-${{ inputs.component }}/runtime.tar"
      - run: echo "${{ github.token }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
      - name: Push the tested image (idempotent)
        id: push
        run: |
          set -euo pipefail
          local_tag="narx-check-${{ inputs.component }}:${GITHUB_SHA}"
          image="ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/commerce-${{ inputs.component }}"
          # if this sha was already pushed, it must be the very same image
          if docker buildx imagetools inspect "$image:$GITHUB_SHA" >/dev/null 2>&1; then
            remote=$(docker buildx imagetools inspect "$image:$GITHUB_SHA" --format '{{json .Image.Config.Digest}}' | tr -d '"')
            local=$(docker image inspect "$local_tag" --format '{{.Id}}')
            [ "$remote" = "$local" ] || { echo 'Existing tag differs from tested image' >&2; exit 1; }
          else
            docker tag "$local_tag" "$image:$GITHUB_SHA"
            docker push "$image:$GITHUB_SHA"
          fi
          digest=$(docker buildx imagetools inspect "$image:$GITHUB_SHA" --format '{{json .Manifest.Digest}}' | tr -d '"')
          echo "image=$image"   >> "$GITHUB_OUTPUT"
          echo "digest=$digest" >> "$GITHUB_OUTPUT"
      - uses: sigstore/cosign-installer@<sha> # v4.x, cosign v3.x
      - name: Sign image and attach attestations
        env:
          IMAGE_REFERENCE: ${{ steps.push.outputs.image }}@${{ steps.push.outputs.digest }}
        run: |
          set -euo pipefail
          jq -n --arg repo "$GITHUB_REPOSITORY" --arg commit "$GITHUB_SHA" --arg c "${{ inputs.component }}" \
             --arg run "$GITHUB_RUN_ID" \
             '{repository:$repo, commit:$commit, component:$c, runId:$run, workflow:".github/workflows/ci.yml", ref:"refs/heads/main"}' \
             > release/provenance.json
          cosign sign   --yes "$IMAGE_REFERENCE"
          cosign attest --yes --type https://narx.space/attestations/release/v1 --predicate release/provenance.json "$IMAGE_REFERENCE"
          cosign attest --yes --type cyclonedx --predicate release/sbom.cdx.json "$IMAGE_REFERENCE"
```

This is a condensed form of the reference file, which also re-verifies the digest after pushing and checks artifact names. Place `sbom.cdx.json` into `release/` from the `security-<component>` artifact before signing. The pattern that matters:

- You sign the **digest**, never a tag. Tags can move.
- Signing is **keyless**: the signature binds to the workflow's GitHub OIDC identity, so there is no signing key to store or rotate. `platform-gitops` later checks that identity.
- The custom attestation type `https://narx.space/attestations/release/v1` carries the provenance. Pick your own URI for your rebuild, and use the same one in `platform-gitops` (Part 8).
- The image path `ghcr.io/<org>/commerce-<component>` becomes the allowlisted image path in the delivery scripts.

After the first push, open each package in GitHub, then Package settings, and make sure the repository has write access, and decide whether the packages are public. Argo CD's cluster needs a pull secret if they are private (Part 5).

### 3.8 Release record, evidence and intake

Three small workflows glue CI to delivery.

**`release.yml`** creates a GitHub Release per published image. Its asset `release.json` is what `platform-gitops` reads to learn the digest.

```yaml
- name: Create release record
  env: { GH_TOKEN: "${{ github.token }}", COMPONENT: "${{ matrix.component }}", DIGEST: "${{ matrix.digest }}", IMAGE: "${{ matrix.image }}" }
  run: |
    set -euo pipefail
    [[ "$DIGEST" =~ ^sha256:[0-9a-f]{64}$ ]] || exit 1
    tag="$COMPONENT-$GITHUB_SHA"
    jq -n --arg component "$COMPONENT" --arg image "$IMAGE" --arg digest "$DIGEST" \
          --arg repo "$GITHUB_REPOSITORY" --arg commit "$GITHUB_SHA" --arg run "$GITHUB_RUN_ID" \
          '{component:$component,image:$image,digest:$digest,repository:$repo,commit:$commit,runId:$run}' > release.json
    gh release view "$tag" >/dev/null 2>&1 || \
      gh release create "$tag" release.json --target "$GITHUB_SHA" --title "$tag" --notes "Image $IMAGE@$DIGEST"
```

**`evidence.yml`** writes a tiny JSON per gate and uploads it as artifact `narx-ci-v1-<gate>-<attempt>`. The delivery repo reads these instead of trusting job status badges.

```yaml
- name: Write gate evidence
  run: |
    case "$GATE" in tests|quality|publication) ;; *) exit 1 ;; esac
    jq -n --arg gate "$GATE" --arg repo "$GITHUB_REPOSITORY" --arg commit "$GITHUB_SHA" \
          --argjson run "$GITHUB_RUN_ID" --argjson attempt "$GITHUB_RUN_ATTEMPT" --argjson releases "${RELEASES:-[]}" \
          '{schemaVersion:1,gate:$gate,repository:$repo,commit:$commit,runId:$run,runAttempt:$attempt,result:"success",releases:$releases}' > gate.json
```

The job must **fail** (so no evidence is written) when the underlying result is not `success`. The reference does this by checking the `primary` and `companion` inputs first.

**`intake.yml`** tells `platform-gitops` that a CI run started, using the Release App you created in Part 1:

```yaml
name: Reusable - Start delivery graph
on:
  workflow_call:
    secrets: { NARX_RELEASE_APP_PRIVATE_KEY: { required: true } }
permissions: { contents: read }
jobs:
  start:
    runs-on: ubuntu-24.04
    environment: gitops-release
    steps:
      - id: app
        uses: actions/create-github-app-token@<sha> # vX
        with:
          app-id: ${{ vars.NARX_RELEASE_APP_ID }}
          private-key: ${{ secrets.NARX_RELEASE_APP_PRIVATE_KEY }}
          repositories: platform-gitops
          permission-contents: write
      - env: { GH_TOKEN: "${{ steps.app.outputs.token }}" }
        run: |
          jq -n --arg repo "$GITHUB_REPOSITORY" --arg commit "$GITHUB_SHA" --argjson run "$GITHUB_RUN_ID" \
            '{event_type:"ci-started",client_payload:{repository:$repo,commit:$commit,runId:$run,evidenceVersion:1}}' \
          | gh api --method POST "repos/$GITHUB_REPOSITORY_OWNER/platform-gitops/dispatches" --input -
```

The `gitops-release` environment is what makes the App's private key available. Only jobs that declare that environment can read it, which is why Part 1 set it up with that exact name.

### 3.9 Checkpoint for Part 3

1. `actionlint` passes locally on every file in `.github/workflows/`.
2. Commit to a branch of `platform-ci`, merge, and note the full commit SHA. **That SHA is what every app repo pins in Part 4.** Because nested workflows resolve from the same commit, one SHA is enough.
3. You cannot run `application.yml` by itself, since it needs a caller. Part 4 is the real test. A good first target is `commerce-frontend`, the simplest repo.
4. Do not set `DELIVERY_ENABLED` yet. With it unset, a push to `main` runs build, test, scan and Sonar, but does not push, sign or dispatch anything. That is the safe way to prove the first half of the pipeline.

## Part 4: Wire each app repo with a thin `ci.yml`

Each app repo (`commerce-frontend`, `commerce-catalogue`, `commerce-orders`) gets **one** workflow file at `.github/workflows/ci.yml`. It contains no build logic. It only says when to run, what permissions to grant, which component it is, and which platform-ci commit to trust.

### 4.1 The file

This is the real file from the reference repos. Only `application:` differs between them (`frontend`, `catalogue`, `orders`).

```yaml
name: 01 - Application CI
run-name: >-
  CI | ${{ github.event.pull_request.number && format('PR #{0}', github.event.pull_request.number) || github.sha }}

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.sha }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  pipeline:
    name: Application
    permissions:
      contents: write      # release.yml creates the GitHub Release
      actions: read
      id-token: write      # cosign keyless signing
      packages: write      # push to GHCR
    uses: YOUR_ORG/platform-ci/.github/workflows/application.yml@<FULL_40_CHAR_SHA_FROM_PART_3>
    with:
      application: orders   # frontend | catalogue | orders
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      NARX_RELEASE_APP_PRIVATE_KEY: ${{ secrets.NARX_RELEASE_APP_PRIVATE_KEY }}
```

### 4.2 Why each part is the way it is

| Piece | Reason |
| --- | --- |
| `uses: ...@<sha>` | A full SHA, not `@main` or a tag. A pipeline change only reaches a service when someone edits this line in a reviewed PR. |
| `permissions` on the job | The reusable workflow can only use permissions the caller grants. This is the ceiling. The publish job still narrows its own. |
| `concurrency` | A newer push to a PR cancels the older run. On `main` nothing is cancelled, so a release run is never killed halfway. |
| `pull_request` event | PRs from forks do not receive secrets. The Sonar and publish steps are skipped or fail safely there. |
| `run-name` | Makes the Actions list readable (`CI \| PR #12` or the commit SHA). |

### 4.3 Secrets and variables for each app repo

If you did Part 1 with organization-level secrets, nothing more is needed. Otherwise set these on **each** of the three repos.

```bash
for r in commerce-frontend commerce-catalogue commerce-orders; do
  gh secret   set SONAR_TOKEN                  -R $ORG/$r --body "$SONAR_TOKEN"
  gh secret   set NARX_RELEASE_APP_PRIVATE_KEY -R $ORG/$r < release-app.pem
  gh variable set NARX_RELEASE_APP_ID          -R $ORG/$r --body "$RELEASE_APP_ID"
  gh variable set SONAR_ORGANIZATION           -R $ORG/$r --body "$SONAR_ORG"
  gh variable set SONAR_PROJECT_KEY            -R $ORG/$r --body "${SONAR_ORG}_$r"
  # DELIVERY_ENABLED stays unset until Part 10
done
```

The `intake` job reads the Release App key through the `gitops-release` environment. Make sure each app repo has that environment too, and that its **deployment branches** are restricted to `main`.

```bash
for r in commerce-frontend commerce-catalogue commerce-orders; do
  gh api -X PUT repos/$ORG/$r/environments/gitops-release \
    --input - <<'JSON'
{ "deployment_branch_policy": { "protected_branches": false, "custom_branch_policies": true } }
JSON
  gh api -X POST repos/$ORG/$r/environments/gitops-release/deployment-branch-policies -f name=main
done
```

Move the App private key from repository secrets to **environment** secrets on `gitops-release` if you want it unreadable by any other job in the repo. The caller still passes it by name.

### 4.4 Protect `main` in each app repo

Require a PR, one review, and the pipeline's checks. Use the job names the pipeline produces, so they stay stable:

```bash
gh api -X PUT repos/$ORG/commerce-orders/branches/main/protection --input - <<'JSON'
{
  "required_status_checks": { "strict": true,
    "contexts": ["Application / 01 - Source policy", "Application / 02 - Build test and scan", "Application / 03 - Sonar quality gate"] },
  "enforce_admins": true,
  "required_pull_request_reviews": { "required_approving_review_count": 1, "require_code_owner_reviews": true },
  "restrictions": null
}
JSON
```

Run the workflow once on a throwaway PR first and copy the exact check names from the PR page. They are the caller job name, a slash, then the nested job name. Add a `.github/CODEOWNERS` file so changes to `.github/workflows/` need a platform reviewer.

### 4.5 Checkpoint for Part 4

1. Open a PR in `commerce-frontend` with a trivial change. The checks `01 - Source policy`, `02 - Build test and scan` and `03 - Sonar quality gate` appear and go green.
2. In the build job summary, confirm the coverage percentage and the Trivy table print.
3. Merge the PR with `DELIVERY_ENABLED` unset. The run on `main` must **not** show a publish job doing anything, and no package appears in GHCR.
4. Repeat for `commerce-catalogue` and `commerce-orders`. The orders run should show two build jobs, `orders` and `cart`.
5. If a job fails on policy, read its message. Typical causes are a repo name that does not match the `expected` table in `build.yml`, a missing coverage file from the Dockerfile `analysis` stage (Part 2), or a root user in the image.

## Part 5: Build the local Kubernetes platform

This is the **operator bootstrap**: things you do once by hand (or with a script), because the GitOps tooling itself must not be allowed to create them. It lives in `platform-infrastructure/local/`. The order matters:

`host tools → kind cluster → Cilium → Argo CD → Argo Rollouts CRDs → namespaces + secrets → registry pull secret → register cluster in Argo`

### 5.1 Host tools

On a Linux machine (a 4 vCPU / 8 GB VM is enough) install Docker, `kind`, `kubectl`, `helm`, `cilium` is **not** required (you use Helm), `gh` and Python 3 with `PyYAML`.

```bash
docker version && kind version && kubectl version --client && helm version --short && python3 -c 'import yaml'
```

### 5.2 The kind cluster

`local/kind.yaml` creates one control-plane node. The default CNI is disabled because we install Cilium ourselves, and the API server listens on loopback only.

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: narx-commerce
networking:
  apiServerAddress: 127.0.0.1
  apiServerPort: 16443
  disableDefaultCNI: true
nodes:
  - role: control-plane
    image: kindest/node:v1.34.0@sha256:<digest-from-the-kind-release-notes>
```

```bash
kind create cluster --config local/kind.yaml
kubectl config use-context kind-narx-commerce
kubectl get nodes        # NotReady until a CNI is installed. That is expected.
```

Pin the node image by digest. Use the digest printed in the release notes of the kind version you installed.

### 5.3 Cilium (CNI and NetworkPolicy enforcement)

Without a CNI that enforces `NetworkPolicy`, the policies in the Helm chart (Part 6) are decoration. Kind's default CNI does not enforce them.

```yaml
# local/cilium-values.yaml
kubeProxyReplacement: false      # keep kube-proxy, simpler on kind
ipam:
  mode: kubernetes
image: { pullPolicy: IfNotPresent }
operator:
  replicas: 1
  resources: { requests: {cpu: 50m, memory: 64Mi}, limits: {cpu: 500m, memory: 256Mi} }
resources:
  requests: {cpu: 100m, memory: 128Mi}
  limits: {cpu: 1000m, memory: 512Mi}
hubble: { enabled: false }
envoy:  { enabled: false }       # L3/L4 policy needs neither
```

```bash
helm repo add cilium https://helm.cilium.io && helm repo update
helm upgrade --install cilium cilium/cilium --version 1.20.4 \
  --namespace kube-system -f local/cilium-values.yaml --wait
kubectl get nodes        # now Ready
```

The reference verifies the chart archive's SHA256 before installing. Use `helm pull` and compare the checksum if you want the same assurance.

### 5.4 Argo CD, installed from a verified manifest

The reference pins the exact upstream `install.yaml` and checks its SHA256, so a changed release cannot slip in.

```json
// local/argocd.json
{
  "version": "v3.5.3",
  "manifest": "https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.3/manifests/install.yaml",
  "sha256": "<sha256 of that file, computed by you>",
  "context": "kind-narx-commerce",
  "namespace": "argocd",
  "webhook": { "repository": "YOUR_ORG/platform-gitops", "url": "https://argocd.YOUR_DOMAIN/api/webhook", "events": ["push"] }
}
```

```bash
VER=v3.5.3   # use a current stable release when you rebuild
curl -fsSL -o /tmp/argocd-install.yaml \
  https://raw.githubusercontent.com/argoproj/argo-cd/$VER/manifests/install.yaml
sha256sum /tmp/argocd-install.yaml            # record this value in argocd.json
kubectl create namespace argocd
kubectl -n argocd apply --server-side --force-conflicts -f /tmp/argocd-install.yaml
kubectl -n argocd rollout status deploy/argocd-server deploy/argocd-repo-server deploy/argocd-applicationset-controller --timeout=300s
```

The `install.yaml` bundle also installs `argocd-notifications-controller`, which you need in Part 7. Fetch the initial admin password only to log in once, then keep it out of notes:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

### 5.5 Argo Rollouts CRDs (cluster-scoped, operator-owned)

The AppProject you create in Part 7 **forbids cluster-scoped resources**, so the `Rollout` and `AnalysisTemplate` CRDs must be installed by you, not by Argo. The chart ships only a namespaced *controller*.

```bash
curl -fsSL -o /tmp/rollouts-install.yaml \
  https://github.com/argoproj/argo-rollouts/releases/download/<version>/install.yaml
sha256sum /tmp/rollouts-install.yaml          # verify against the release page
python3 - <<'PY'
import yaml
docs=[d for d in yaml.safe_load_all(open('/tmp/rollouts-install.yaml')) if d and d.get('kind')=='CustomResourceDefinition']
assert docs, 'no CRDs found'
yaml.safe_dump_all(docs, open('/tmp/rollouts-crds.yaml','w'))
PY
kubectl apply --server-side -f /tmp/rollouts-crds.yaml
kubectl get crd rollouts.argoproj.io analysistemplates.argoproj.io
```

If you skip this, the first production sync fails with *no matches for kind Rollout*.

### 5.6 Namespaces, runtime secret, quota

The reference does this with `bootstrap.py prepare --environment <env>`. The script is idempotent and **never overwrites an existing database or session credential**. The equivalent plain commands:

```bash
for env in dev qa production; do
  ns=commerce-$env
  kubectl apply -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: $ns
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: v1.34
    delivery.narx.space/project: commerce
    delivery.narx.space/environment: $env
EOF
  # create the runtime secret ONLY if it does not already exist
  kubectl -n $ns get secret commerce-runtime >/dev/null 2>&1 || \
  kubectl -n $ns create secret generic commerce-runtime \
    --from-literal=DATABASE_USER=commerce \
    --from-literal=DATABASE_PASSWORD=$(openssl rand -hex 32) \
    --from-literal=DATABASE_URL=jdbc:postgresql://commerce-postgres:5432/commerce \
    --from-literal=SESSION_SECRET=$(openssl rand -hex 32) \
    --from-literal=REDIS_URL=redis://commerce-redis:6379/0 \
    --from-literal=DELIVERY_QUEUE_URL=http://elasticmq:9324/000000000000/order-paid
  kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata: { name: commerce-capacity, namespace: $ns }
spec:
  hard: { requests.memory: 1536Mi, limits.memory: 3Gi, pods: "30", requests.storage: 4Gi }
EOF
done
```

Why this design:

- The label `pod-security.kubernetes.io/enforce: restricted` makes Kubernetes itself reject any pod that runs as root, adds capabilities or lacks a seccomp profile. It is the cluster-side twin of the Dockerfile contract from Part 2.
- Secrets are created **outside Git**. The chart only references `commerce-runtime` by name (Part 6). Git never holds a password.
- The quota stops a runaway deployment from eating the whole node.

The key names (`DATABASE_URL`, `SESSION_SECRET`, `REDIS_URL`, `DELIVERY_QUEUE_URL`) are what the application code and the chart expect. Check your app repos for the exact environment variable names before you rely on this list.

### 5.7 Registry pull secret

Skip this if your GHCR packages are public. Otherwise create a read-only token (`read:packages`) and store it in a file with mode 600 **outside** the repo.

```bash
for env in dev qa production; do
  kubectl -n commerce-$env create secret docker-registry ghcr-pull \
    --docker-server=ghcr.io --docker-username=YOUR_USER \
    --docker-password="$(cat ~/secrets/ghcr-token)" \
    --dry-run=client -o yaml | kubectl apply -f -
done
```

The chart's pods reference `ghcr-pull` through `imagePullSecrets`. The token is the one credential that expires, so record when, and rotate it (`bootstrap.py refresh-registry` does exactly this).

### 5.8 Give Argo a narrow key to the cluster

This is the most security-relevant step. Argo runs *inside* the cluster, but it manages it through a registered cluster Secret. The reference gives it **namespace-admin in three namespaces and nothing else**: no `ClusterRole`, no cluster-wide create. That is why Argo can create a Deployment but not a CRD or a Namespace.

```bash
kubectl create namespace narx-system
kubectl -n narx-system create serviceaccount argocd-manager

for env in dev qa production; do
  ns=commerce-$env
  kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: narx-argocd-manager, namespace: $ns }
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: [get, list, watch, create, update, patch, delete]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: narx-argocd-manager, namespace: $ns }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: Role, name: narx-argocd-manager }
subjects:
  - { kind: ServiceAccount, name: argocd-manager, namespace: narx-system }
EOF
done

# long-lived token for that ServiceAccount
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: argocd-manager-token
  namespace: narx-system
  annotations: { kubernetes.io/service-account.name: argocd-manager }
type: kubernetes.io/service-account-token
EOF
```

Now register the cluster in Argo CD. The server address uses the kind node's **container DNS name**, because Argo runs in the same Docker network as the node. The `namespaces` and `clusterResources: "false"` fields are what keep Argo scoped.

```bash
TOKEN=$(kubectl -n narx-system get secret argocd-manager-token -o jsonpath='{.data.token}' | base64 -d)
CA=$(kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')

kubectl -n argocd apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: narx-local-cluster
  namespace: argocd
  labels: { argocd.argoproj.io/secret-type: cluster }
type: Opaque
stringData:
  name: narx-local
  server: https://narx-commerce-control-plane:6443
  project: narx-commerce-local
  namespaces: commerce-dev,commerce-qa,commerce-production
  clusterResources: "false"
  config: |
    {"bearerToken":"$TOKEN","tlsClientConfig":{"insecure":false,"caData":"$CA"}}
EOF
```

The cluster is named `narx-local` and bound to the project `narx-commerce-local`, which you define in Part 7. Keep those two names identical in both places.

### 5.9 Checkpoint for Part 5

```bash
kubectl get nodes                                      # Ready
kubectl -n kube-system get pods -l k8s-app=cilium      # Running
kubectl -n argocd get pods                             # all Running
kubectl get crd | grep -E 'rollouts|analysistemplates' # both present
kubectl get ns commerce-dev commerce-qa commerce-production --show-labels
kubectl -n commerce-dev get secret commerce-runtime ghcr-pull
# prove Argo's key is narrow: both lines should say "no"
kubectl auth can-i create namespaces --as=system:serviceaccount:narx-system:argocd-manager
kubectl auth can-i create deployments -n kube-system --as=system:serviceaccount:narx-system:argocd-manager
# and this one should say "yes"
kubectl auth can-i create deployments -n commerce-dev --as=system:serviceaccount:narx-system:argocd-manager
```

If all of that holds, the platform is ready to receive applications. Nothing is deployed yet, and Argo has no Application to sync.

## Part 6: Write the Helm charts in platform-gitops

Now the Git side of deployment. `platform-gitops` is the repo Argo CD watches. It holds two charts, the per-environment files, the Argo objects and the delivery scripts. This part builds the charts. Part 7 adds the environments and Argo objects, and Part 8 the automation.

### 6.1 Repository layout

```text
platform-gitops/
├── charts/
│   ├── commerce-service/        # ONE generic chart: how any service is deployed
│   └── commerce/                # umbrella: 6 aliased services + shared pieces
├── environments/
│   ├── dev|qa|production/
│   │   ├── runtime.yaml         # hand-written: how this environment differs
│   │   ├── values.yaml          # hand-written: capacity profile
│   │   └── release.json         # machine-written: which digests run here
├── applications/                # AppProject, ApplicationSet, notifications (Part 7)
├── policy/                      # rulesets and the allowed builders list (Parts 1, 8)
├── scripts/                     # delivery.py, source_gate.py (Part 8)
└── .github/workflows/           # delivery workflows (Part 8)
```

### 6.2 Why two charts

`commerce-service` answers *"how do we run one service safely?"* (non-root, read-only filesystem, probes, a digest-pinned image, optional blue-green). It knows nothing about the shop. `commerce` answers *"what is a complete release?"*: it uses `commerce-service` six times under different names, and adds what does not belong to one service (settings, database, network policy, the post-sync smoke test). Fix a security default once in `commerce-service` and all six services get it.

### 6.3 `charts/commerce-service`

`Chart.yaml`:

```yaml
apiVersion: v2
name: commerce-service
description: Shared deployment contract for independently released commerce services
type: application
version: 0.1.0
```

`values.yaml` (defaults every service inherits):

```yaml
image: { repository: "", digest: "" }   # supplied by release.json
fullnameOverride: ""
imagePullSecrets: []
global: {}
replicaCount: 1
syncWave: 0
containerPort: 8080
service: { enabled: true, port: 80 }
serviceAccount: { annotations: {} }
podAnnotations: {}
env: []
resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits:   { cpu: 500m, memory: 256Mi }
probes: { livenessPath: /health/live, readinessPath: /health/ready }
autoscaling: { enabled: false, minReplicas: 2, maxReplicas: 4, targetCPUUtilizationPercentage: 70 }
podDisruptionBudget: { enabled: false, minAvailable: 1 }
progressive: { enabled: false, scaleDownDelaySeconds: 180 }   # true = blue-green Rollout
```

`templates/_helpers.tpl`:

```gotemplate
{{- define "commerce-service.fullname" -}}
{{- default .Release.Name .Values.fullnameOverride | trunc 63 | trimSuffix "-" -}}
{{- end -}}
```

`templates/deployment.yaml` is the heart of the chart. The kind switches between a plain `Deployment` and an Argo `Rollout` on one flag. Read the annotated copy below, it is the reference file with the repeated parts folded.

```yaml
apiVersion: {{ ternary "argoproj.io/v1alpha1" "apps/v1" .Values.progressive.enabled }}
kind:       {{ ternary "Rollout" "Deployment" .Values.progressive.enabled }}
metadata:
  name: {{ include "commerce-service.fullname" . }}
  annotations:
    argocd.argoproj.io/sync-wave: {{ .Values.syncWave | quote }}   # ordering, see Part 7
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  revisionHistoryLimit: 3
  progressDeadlineSeconds: 600
  strategy:
    {{- if .Values.progressive.enabled }}
    blueGreen:
      activeService:  {{ include "commerce-service.fullname" . }}
      previewService: {{ include "commerce-service.fullname" . }}-preview
      autoPromotionEnabled: true
      scaleDownDelaySeconds: {{ .Values.progressive.scaleDownDelaySeconds }}
      prePromotionAnalysis:
        templates: [{templateName: {{ include "commerce-service.fullname" . }}-verify}]
        args: [{name: target-url, value: {{ printf "http://%s-preview" (include "commerce-service.fullname" .) | quote }}}]
      postPromotionAnalysis:
        templates: [{templateName: {{ include "commerce-service.fullname" . }}-verify}]
        args: [{name: target-url, value: {{ printf "http://%s" (include "commerce-service.fullname" .) | quote }}}]
    {{- else }}
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
    {{- end }}
  selector:
    matchLabels:
      app.kubernetes.io/name: {{ .Chart.Name }}
      app.kubernetes.io/instance: {{ include "commerce-service.fullname" . }}
  template:
    metadata:
      labels:
        app.kubernetes.io/part-of: narx-commerce
        app.kubernetes.io/name: {{ .Chart.Name }}
        app.kubernetes.io/instance: {{ include "commerce-service.fullname" . }}
      annotations: {{- toYaml .Values.podAnnotations | nindent 8 }}   # a changed release id restarts pods
    spec:
      serviceAccountName: {{ include "commerce-service.fullname" . }}
      automountServiceAccountToken: false            # pods get no API token
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile: { type: RuntimeDefault }
      imagePullSecrets: {{- toYaml .Values.global.imagePullSecrets | nindent 8 }}
      containers:
        - name: app
          image: {{ printf "%s@%s" .Values.image.repository .Values.image.digest | quote }}   # digest, never a tag
          imagePullPolicy: IfNotPresent
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: [ALL] }
          ports: [{ name: http, containerPort: {{ .Values.containerPort }}, protocol: TCP }]
          env: {{- toYaml .Values.env | nindent 12 }}
          startupProbe:   { httpGet: { path: {{ .Values.probes.livenessPath }},  port: http }, failureThreshold: 150, periodSeconds: 2,  timeoutSeconds: 5 }
          readinessProbe: { httpGet: { path: {{ .Values.probes.readinessPath }}, port: http }, failureThreshold: 3,   periodSeconds: 5,  timeoutSeconds: 5 }
          livenessProbe:  { httpGet: { path: {{ .Values.probes.livenessPath }},  port: http }, failureThreshold: 3,   periodSeconds: 10, timeoutSeconds: 5 }
          resources: {{- toYaml .Values.resources | nindent 12 }}
          volumeMounts: [{ name: temporary, mountPath: /tmp }]
      volumes:
        - name: temporary
          emptyDir: { sizeLimit: 64Mi }
```

Every hard-coded number above (uid `10001`, `/tmp`, `/health/*`, `readOnlyRootFilesystem`) matches the Dockerfile contract from Part 2. If your apps differ, the pods will crash-loop on the first sync, so keep them in step.

`templates/service.yaml` creates the stable Service, plus a `-preview` Service only when `progressive.enabled`:

```yaml
{{- if .Values.service.enabled }}
apiVersion: v1
kind: Service
metadata: { name: {{ include "commerce-service.fullname" . }} }
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: {{ .Chart.Name }}
    app.kubernetes.io/instance: {{ include "commerce-service.fullname" . }}
  ports: [{ name: http, port: {{ .Values.service.port }}, targetPort: http }]
{{- end }}
{{- if and .Values.service.enabled .Values.progressive.enabled }}
---
apiVersion: v1
kind: Service
metadata: { name: {{ include "commerce-service.fullname" . }}-preview }
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: {{ .Chart.Name }}
    app.kubernetes.io/instance: {{ include "commerce-service.fullname" . }}
  ports: [{ name: http, port: {{ .Values.service.port }}, targetPort: http }]
{{- end }}
```

`templates/serviceaccount.yaml`, `hpa.yaml` and `pdb.yaml` are the usual few lines, each wrapped in `{{- if .Values.autoscaling.enabled }}` or `podDisruptionBudget.enabled`. Write them in the standard way. `templates/analysis.yaml` renders an `AnalysisTemplate` named `<service>-verify` only when `progressive.enabled`. It runs a Kubernetes Job from the **same image**, executing a short Node script that fetches `/health/ready`, `/` and `/api/products` three times in a row and checks the prices are positive INR amounts. It is how a bad build is stopped *before* users are switched over (pre-promotion) and checked *after* (post-promotion).

Add a `values.schema.json` that marks `image.repository` and `image.digest` as required strings and the digest pattern as `^sha256:[0-9a-f]{64}$`. A malformed release then fails at `helm lint`, not on the cluster.

### 6.4 `charts/commerce` (the umbrella)

`Chart.yaml` declares the **same** subchart six times with different aliases. Each alias becomes its own values block and its own set of resources:

```yaml
apiVersion: v2
name: commerce
version: 0.1.0
type: application
description: One immutable commerce release per environment
dependencies:
  - { name: commerce-service, version: 0.1.0, repository: "file://../commerce-service", alias: frontend,  condition: frontend.enabled }
  - { name: commerce-service, version: 0.1.0, repository: "file://../commerce-service", alias: catalogue, condition: catalogue.enabled }
  - { name: commerce-service, version: 0.1.0, repository: "file://../commerce-service", alias: orders,    condition: orders.enabled }
  - { name: commerce-service, version: 0.1.0, repository: "file://../commerce-service", alias: cart,      condition: cart.enabled }
  - { name: commerce-service, version: 0.1.0, repository: "file://../commerce-service", alias: publisher, condition: publisher.enabled }
  - { name: commerce-service, version: 0.1.0, repository: "file://../commerce-service", alias: worker,    condition: worker.enabled }
```

Run `helm dependency update charts/commerce` and **commit** `Chart.lock` and the packaged `charts/*.tgz` if your Argo repo server cannot resolve `file://` dependencies at render time. The reference commits `Chart.lock`, so check that its Argo build resolves local paths on your version.

`values.yaml` is where the application's real shape lives: which service listens on which port, which Secret keys it reads, and in which sync wave it starts. The important parts:

```yaml
global:
  imagePullSecrets: [{ name: ghcr-pull }]
externalDataCIDRs: []
podIdentity: { enabled: false }
environment: dev
publicOrigin: http://localhost:18080
cookieSecure: false
awsRegion: us-east-1
localData:
  enabled: true                  # run Postgres/Redis/ElasticMQ in-cluster
  storageClass: standard
  postgresImage: postgres:16@sha256:<digest>
  redisImage:    redis:7.4-alpine@sha256:<digest>
  queueImage:    softwaremill/elasticmq-native:1.7.1@sha256:<digest>
release:                         # the GATE: nothing renders until release.json sets ready: true
  ready: false
  id: ""
  components: {}
  previous: null

frontend:
  enabled: false                 # release.json flips these to true
  syncWave: 5
  fullnameOverride: commerce-frontend
  env:
    - { name: CATALOGUE_URL, value: 'http://commerce-catalogue' }
    - { name: CART_URL,      value: 'http://commerce-cart' }
    - { name: ORDERS_URL,    value: 'http://commerce-orders' }
    - { name: PUBLIC_ORIGIN, valueFrom: { configMapKeyRef: { name: commerce-settings, key: PUBLIC_ORIGIN } } }
    - { name: COOKIE_SECURE, valueFrom: { configMapKeyRef: { name: commerce-settings, key: COOKIE_SECURE } } }
    - { name: SESSION_SECRET, valueFrom: { secretKeyRef: { name: commerce-runtime, key: SESSION_SECRET } } }
  resources: { requests: { cpu: 25m, memory: 64Mi }, limits: { cpu: 250m, memory: 128Mi } }
catalogue:
  enabled: false
  syncWave: 1
  fullnameOverride: commerce-catalogue
  containerPort: 8081
  env: [{ name: COMMERCE_URL, value: 'http://commerce-orders' }]
cart:
  enabled: false
  syncWave: 1
  fullnameOverride: commerce-cart
  containerPort: 8082
  env: [{ name: REDIS_URL, valueFrom: { secretKeyRef: { name: commerce-runtime, key: REDIS_URL } } }]
orders:
  enabled: false
  syncWave: 0
  fullnameOverride: commerce-orders
  containerPort: 8083
  env:
    - { name: DATABASE_URL,      valueFrom: { secretKeyRef: { name: commerce-runtime, key: DATABASE_URL } } }
    - { name: DATABASE_USER,     valueFrom: { secretKeyRef: { name: commerce-runtime, key: DATABASE_USER } } }
    - { name: DATABASE_PASSWORD, valueFrom: { secretKeyRef: { name: commerce-runtime, key: DATABASE_PASSWORD } } }
    - { name: CART_URL, value: 'http://commerce-cart' }
    - { name: SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE, value: '4' }
    # payment keys come from an optional Secret you create by hand
    - { name: RAZORPAY_KEY_ID, valueFrom: { secretKeyRef: { name: commerce-payments, key: RAZORPAY_KEY_ID, optional: true } } }
publisher:                        # SAME image as orders, a different role
  enabled: false
  syncWave: 3
  fullnameOverride: commerce-publisher
  containerPort: 8083
  env: &deliveryEnv
    - { name: DELIVERY_ROLE, value: publisher }
    # plus DATABASE_*, DELIVERY_QUEUE_URL, DELIVERY_LOCAL, DELIVERY_ENDPOINT, AWS_REGION
worker:
  enabled: false
  syncWave: 4
  fullnameOverride: commerce-worker
  containerPort: 8083
  env:
    - { name: DELIVERY_ROLE, value: worker }
    # same DATABASE_* and delivery variables
rolloutsController: { enabled: false, ciliumAPI: false, apiServerCIDRs: [] }
```

Things to notice and to adapt:

- **Ports** come from how each app's Dockerfile and config start it: frontend 8080, catalogue 8081, cart 8082, orders 8083. Check your apps.
- **Orders, publisher and worker share one image.** The orders repo builds it once, and `DELIVERY_ROLE` decides what a container does. That is why `release.json` has the `orders` digest repeated under `publisher` and `worker`.
- **Sync waves** order startup: settings (`-2`), data stores (`-1`), orders (`0`), catalogue and cart (`1`), publisher (`3`), worker (`4`), frontend (`5`). Each wave waits for the previous one to be healthy.
- **`release.ready: false` is a safety catch.** Every shared template is wrapped in `{{- if .Values.release.ready }}`, so a half-finished environment renders *nothing*. Argo prunes nothing and creates nothing.
- The `commerce-payments` Secret is `optional: true`, so the app starts without payment keys. Create it by hand when you have credentials. Never put them in Git.

### 6.5 The shared templates in `charts/commerce/templates/`

**`settings.yaml`** is the ConfigMap read by the services. Wave `-2`, so it exists before any pod:

```yaml
{{- if .Values.release.ready }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: commerce-settings
  annotations: { argocd.argoproj.io/sync-wave: "-2" }
data:
  PUBLIC_ORIGIN: {{ required "publicOrigin is required" .Values.publicOrigin | quote }}
  COOKIE_SECURE: {{ .Values.cookieSecure | quote }}
  AWS_REGION: {{ .Values.awsRegion | quote }}
  DELIVERY_LOCAL: {{ .Values.localData.enabled | quote }}
  DELIVERY_ENDPOINT: {{ ternary "http://elasticmq:9324" "" .Values.localData.enabled | quote }}
{{- end }}
```

The reference version also lets `global.publicAccess` override the origin and the secure-cookie flag, and refuses to render a managed-data deployment unless the origin is HTTPS, cookies are secure and private data CIDRs are set.

**`data.yaml`** runs the dependencies in the cluster for the local build (`localData.enabled`): an `elasticmq-config` ConfigMap defining the `order-paid` queue and its dead-letter queue, three Services (`commerce-postgres:5432`, `commerce-redis:6379`, `elasticmq:9324`), and three StatefulSets at wave `-1`. Each runs non-root with a read-only root filesystem and digest-pinned images. Postgres reads its user and password from the `commerce-runtime` Secret you created in Part 5.

```yaml
# the shape of the Postgres StatefulSet (condensed)
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: commerce-postgres, annotations: { argocd.argoproj.io/sync-wave: "-1" } }
spec:
  serviceName: commerce-postgres
  replicas: 1
  selector: { matchLabels: { app.kubernetes.io/name: commerce-postgres } }
  template:
    metadata: { labels: { app.kubernetes.io/name: commerce-postgres } }
    spec:
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true, runAsUser: 999, runAsGroup: 999, fsGroup: 999, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: postgres
          image: {{ .Values.localData.postgresImage | quote }}
          args: [postgres, -c, shared_buffers=32MB, -c, max_connections=32]
          env:
            - { name: POSTGRES_DB, value: commerce }
            - { name: POSTGRES_USER,     valueFrom: { secretKeyRef: { name: commerce-runtime, key: DATABASE_USER } } }
            - { name: POSTGRES_PASSWORD, valueFrom: { secretKeyRef: { name: commerce-runtime, key: DATABASE_PASSWORD } } }
            - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
          securityContext: { allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: { drop: [ALL] } }
          # plus a PVC (volumeClaimTemplates) and a tmpfs/emptyDir for /var/run/postgresql
```

Write the Redis and ElasticMQ StatefulSets the same way. Redis needs only a small PVC (or none), and ElasticMQ mounts the config map and a `/data` volume. For a real cloud rebuild you turn `localData.enabled` off and point the secrets at RDS and ElastiCache (see the Appendix).

**`network.yaml`** is a `NetworkPolicy` named `commerce-isolation` that selects every pod. It allows traffic only from pods in the same namespace (plus the monitoring namespace on the metrics ports), and sends traffic only to the namespace, to DNS, and to the internet on port 443 with the private ranges excluded:

```yaml
{{- if .Values.release.ready }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: commerce-isolation }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
    - from: [{ podSelector: {} }]
    - from: [{ namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: monitoring } } }]
      ports: [{ protocol: TCP, port: 8080 }, { protocol: TCP, port: 8081 }, { protocol: TCP, port: 8082 }, { protocol: TCP, port: 8083 }, { protocol: TCP, port: 8090 }]
  egress:
    - to: [{ podSelector: {} }]
    - to: [{ namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } } }]
      ports: [{ protocol: UDP, port: 53 }, { protocol: TCP, port: 53 }]
    - to: [{ ipBlock: { cidr: 0.0.0.0/0, except: [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16] } }]
      ports: [{ protocol: TCP, port: 443 }]
{{- end }}
```

This is a flat, namespace-wide policy. Any pod in `commerce-production` can talk to any other, including the database. If you want real tier isolation, split it into per-service policies. It is a known simplification in the reference.

**`rollouts-controller.yaml`** packages a **namespaced** Argo Rollouts controller (ServiceAccount, Role, RoleBinding, Deployment, image pinned by digest) at wave `-1`, enabled only where `rolloutsController.enabled` is true (QA and production). A cluster-wide controller would need cluster-wide RBAC, which Argo is deliberately denied. Start from the upstream `install.yaml`'s namespaced controller pieces, restrict the Role to the namespace, and add `--namespaced` to the controller arguments. If `ciliumAPI` is true it also adds a `CiliumNetworkPolicy` letting only the controller reach the `kube-apiserver` entity.

**`smoke.yaml`** is the final gate. A ConfigMap holds a Node script, and a Job (`argocd.argoproj.io/hook: PostSync`) runs it from the frontend image. The script polls for up to 150 s until all six `/health/ready` endpoints return 200, the catalogue returns non-empty INR products, and the storefront answers. If the Job fails, Argo marks the sync **failed**, which is what stops a bad release being recorded as deployed.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: commerce-smoke-{{ .Values.release.id | trunc 12 }}     # new name per release
  annotations:
    argocd.argoproj.io/hook: PostSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation,HookSucceeded
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 180
  template:
    spec:
      restartPolicy: Never
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true, runAsUser: 10001, runAsGroup: 10001, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: verify
          image: {{ printf "%s@%s" .Values.frontend.image.repository .Values.frontend.image.digest | quote }}
          command: [node, /verify/smoke.mjs]
          securityContext: { allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: { drop: [ALL] } }
          volumeMounts: [{ name: script, mountPath: /verify, readOnly: true }]
      volumes: [{ name: script, configMap: { name: commerce-smoke } }]
```

The smoke script itself is the loop from the reference. Its core:

```javascript
import assert from 'node:assert/strict';
const deadline = Date.now() + 150000;
async function get(url) {
  const r = await fetch(url, { signal: AbortSignal.timeout(5000) });
  assert.equal(r.status, 200, `Unexpected status at ${url}`);
  return r;
}
while (true) {
  try {
    for (const s of ['frontend','catalogue','cart','orders','publisher','worker'])
      await get(`http://commerce-${s}/health/ready`);
    const products = await (await get('http://commerce-catalogue/products')).json();
    assert.ok(Array.isArray(products) && products.length > 0);
    await get('http://commerce-frontend/');
    console.log('release_smoke_passed');
    break;
  } catch (e) {
    if (Date.now() >= deadline) throw e;
    await new Promise(r => setTimeout(r, 3000));
  }
}
```

### 6.6 Validate the charts locally

Use a **dummy digest** to render everything without a real release. This is what `helm.yml` in platform-ci does for every environment.

```bash
helm lint charts/commerce-service \
  --set image.repository=ghcr.io/x/y --set image.digest=sha256:$(printf '0%.0s' {1..64})

helm dependency update charts/commerce
helm template t charts/commerce -f environments/dev/values.yaml -f environments/dev/runtime.yaml \
  --set release.ready=true --set release.id=local \
  --set frontend.enabled=true --set frontend.image.repository=ghcr.io/x/f --set frontend.image.digest=sha256:$(printf '0%.0s' {1..64}) \
  | kubeconform -strict -summary -kubernetes-version 1.34.0 -ignore-missing-schemas
```

Two behaviors are worth proving once, because they are the whole point of the design:

```bash
# 1. gate closed: renders (almost) nothing
helm template t charts/commerce -f environments/dev/runtime.yaml | grep -c '^kind:'
# 2. production switches the frontend to a Rollout
helm template t charts/commerce -f environments/production/runtime.yaml --set release.ready=true \
  --set frontend.enabled=true --set frontend.image.repository=ghcr.io/x/f --set frontend.image.digest=sha256:$(printf '0%.0s' {1..64}) \
  | grep -E '^kind: (Rollout|AnalysisTemplate)'
```

### 6.7 Checkpoint for Part 6

1. `helm lint` and `helm template` succeed for `dev`, `qa` and `production`, and `kubeconform` finds no errors.
2. With `release.ready=false`, nothing renders. With it `true`, you get a ConfigMap, the data stores, the NetworkPolicy, the smoke Job and one workload per enabled service.
3. In production values, the frontend renders as a `Rollout` with an `AnalysisTemplate`. In dev, it is a `Deployment`.
4. Every image reference contains `@sha256:`, and there is no `:latest` anywhere (`helm template ... | grep -n 'image:'`).

## Part 7: Environments, Argo CD objects, notifications and webhook

The charts say *how* to run things. This part says *where* (three environments), *who may deploy what* (the AppProject), *what to watch* (the ApplicationSet), how Argo reports back to GitHub (notifications), and how Git pushes reach Argo quickly (webhook).

### 7.1 The three files in each environment

Every `environments/<env>/` directory has three files with three different owners.

| File | Written by | Contains |
| --- | --- | --- |
| `runtime.yaml` | A human, via reviewed PR | How this environment differs: public URL, cookie security, autoscaling, blue-green on or off |
| `values.yaml` | A human | Capacity profile (replicas, HPA, PDB). The reference uses it for local rendering and validation, Argo does not load it |
| `release.json` | **Only the delivery workflow** | Which image digest of each service runs here, the release id, and the previous release |

Argo loads exactly two value files, in order: `runtime.yaml`, then `release.json` (JSON is valid YAML for Helm). That keeps human decisions and machine decisions in separate files.

**`environments/dev/runtime.yaml`**

```yaml
environment: dev
global:
  publicAccess:
    origin: https://narx-dev.YOUR_DOMAIN
    secureCookies: true
localData:
  enabled: true
  storageClass: standard
```

**`environments/qa/runtime.yaml`** adds a blue-green frontend and its controller:

```yaml
environment: qa
global:
  publicAccess:
    origin: https://narx-qa.YOUR_DOMAIN
    secureCookies: true
localData: { enabled: true, storageClass: standard }
frontend:
  progressive: { enabled: true }
  autoscaling: { enabled: true, minReplicas: 1, maxReplicas: 2, targetCPUUtilizationPercentage: 70 }
rolloutsController: { enabled: true, ciliumAPI: true }
```

**`environments/production/runtime.yaml`** is the same idea with more capacity:

```yaml
environment: production
global:
  publicAccess:
    origin: https://narx-prod.YOUR_DOMAIN
    secureCookies: true
podIdentity: { enabled: false }
externalDataCIDRs: []
awsRegion: us-east-1
localData: { enabled: true, storageClass: standard }
frontend:
  replicaCount: 2
  progressive: { enabled: true }
  podDisruptionBudget: { enabled: true, minAvailable: 1 }
  autoscaling: { enabled: true, minReplicas: 2, maxReplicas: 3, targetCPUUtilizationPercentage: 70 }
rolloutsController: { enabled: true, ciliumAPI: true }
```

**`environments/<env>/release.json`**, the starting state, committed by hand once. With `ready: false` the chart renders nothing, so Argo has nothing to deploy yet:

```json
{
  "release": { "ready": false, "id": "", "components": {}, "previous": null },
  "frontend": { "enabled": false }, "catalogue": { "enabled": false },
  "orders": { "enabled": false }, "cart": { "enabled": false },
  "publisher": { "enabled": false }, "worker": { "enabled": false }
}
```

After a real promotion the delivery workflow rewrites it. The shape is the *contract* between the delivery scripts and the chart, so learn it:

```json
{
  "release": {
    "ready": true,
    "id": "<sha256 of the component set>",
    "components": {
      "frontend": { "component": "frontend", "repository": "ORG/commerce-frontend", "commit": "<40 hex>",
                    "image": "ghcr.io/org/commerce-frontend", "digest": "sha256:<64 hex>", "runId": 123 },
      "catalogue": { "...": "..." }, "orders": { "...": "..." }, "cart": { "...": "..." }
    },
    "previous": { "environment": "production", "gitopsCommit": "<sha>", "components": { "...": "..." } }
  },
  "frontend": { "enabled": true,
    "image":  { "repository": "ghcr.io/org/commerce-frontend", "digest": "sha256:<64 hex>" },
    "podAnnotations": { "delivery.narx.space/release": "<release id>", "delivery.narx.space/source-commit": "<commit>" } },
  "catalogue": { "...": "..." },
  "orders":    { "...": "..." },
  "cart":      { "...": "..." },
  "publisher": { "enabled": true, "image": { "...orders image...": "" }, "podAnnotations": { "...": "" } },
  "worker":    { "enabled": true, "image": { "...orders image...": "" }, "podAnnotations": { "...": "" } }
}
```

Two things to notice. `release.components` is the **record** (who built it, from which commit and run). The per-service blocks are what the chart **consumes**. `previous` stores the last release plus the Git commit it was deployed from, which is what lets recovery roll back. `scripts/delivery.py` (Part 8) is the only thing that writes this file.

### 7.2 The AppProject: the permission boundary

`applications/local/commerce.yaml`, first document. This is what makes the earlier choice of *no cluster-wide rights* enforceable on the Argo side too.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: narx-commerce-local
  namespace: argocd
spec:
  description: Workloads on the dedicated local cluster
  sourceRepos:
    - https://github.com/YOUR_ORG/platform-gitops.git
  destinations:
    - { name: narx-local, namespace: commerce-dev }
    - { name: narx-local, namespace: commerce-qa }
    - { name: narx-local, namespace: commerce-production }
  clusterResourceWhitelist: []          # no Namespaces, CRDs, ClusterRoles...
  namespaceResourceWhitelist:           # an explicit list of what Argo may create
    - { group: '', kind: ConfigMap }
    - { group: '', kind: Service }
    - { group: '', kind: ServiceAccount }
    - { group: '', kind: PersistentVolumeClaim }
    - { group: apps, kind: Deployment }
    - { group: apps, kind: StatefulSet }
    - { group: batch, kind: Job }
    - { group: policy, kind: PodDisruptionBudget }
    - { group: autoscaling, kind: HorizontalPodAutoscaler }
    - { group: networking.k8s.io, kind: NetworkPolicy }
    - { group: argoproj.io, kind: Rollout }
    - { group: argoproj.io, kind: AnalysisTemplate }
    - { group: rbac.authorization.k8s.io, kind: Role }
    - { group: rbac.authorization.k8s.io, kind: RoleBinding }
    - { group: cilium.io, kind: CiliumNetworkPolicy }
  orphanedResources:
    warn: true
    ignore:                              # the Role/RoleBinding from Part 5 are not managed by Git
      - { group: rbac.authorization.k8s.io, kind: Role, name: narx-argocd-manager }
      - { group: rbac.authorization.k8s.io, kind: RoleBinding, name: narx-argocd-manager }
```

There are three independent guards now: the cluster Role (Part 5), the registered cluster's `namespaces` list, and this project's whitelist. A forged chart that tried to create a `ClusterRoleBinding` would be refused by all three. Two details matter when you copy it:

- Every kind your chart renders must be in the whitelist. **Add a kind to the chart and forget it here, and that sync fails with a permission error.**
- The `Secret` kind is deliberately absent. Argo can never create or read your credentials.

### 7.3 The ApplicationSet: three Applications from one definition

`applications/local/commerce.yaml`, second document. A list generator produces `narx-commerce-dev`, `-qa` and `-production`.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: narx-commerce-local
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: [missingkey=error]
  generators:
    - list:
        elements:
          - { environment: dev }
          - { environment: qa }
          - { environment: production }
  template:
    metadata:
      name: 'narx-commerce-{{.environment}}'
      labels:
        delivery.narx.space/environment: '{{.environment}}'     # read by the notification templates
      annotations:
        notifications.argoproj.io/subscribe.narx-pending.github: ''
        notifications.argoproj.io/subscribe.narx-healthy.github: ''
        notifications.argoproj.io/subscribe.narx-failed.github: ''
        notifications.argoproj.io/subscribe.narx-slack-deployed.slack: ''
        notifications.argoproj.io/subscribe.narx-slack-failed.slack: ''
    spec:
      project: narx-commerce-local
      source:
        repoURL: https://github.com/YOUR_ORG/platform-gitops.git
        targetRevision: main
        path: charts/commerce
        helm:
          releaseName: commerce
          valueFiles:
            - ../../environments/{{.environment}}/runtime.yaml
            - ../../environments/{{.environment}}/release.json
      destination:
        name: narx-local
        namespace: 'commerce-{{.environment}}'
      syncPolicy:
        automated: { prune: true, selfHeal: true, allowEmpty: false }
        syncOptions: [ServerSideApply=true, PruneLast=true, RespectIgnoreDifferences=true]
        retry: { limit: 3, backoff: { duration: 10s, factor: 2, maxDuration: 1m } }
      ignoreDifferences:
        - group: ''
          kind: Service
          jqPathExpressions: ['.spec.selector."rollouts-pod-template-hash"']
        - group: apps
          kind: StatefulSet
          name: commerce-postgres
          jqPathExpressions: ['.spec.volumeClaimTemplates[].status']
        - group: apps
          kind: StatefulSet
          name: elasticmq
          jqPathExpressions: ['.spec.volumeClaimTemplates[].status']
        - group: argoproj.io
          kind: Rollout
          name: commerce-frontend
          jsonPointers: [/spec/replicas]      # the HPA owns the replica count
  syncPolicy:
    applicationsSync: create-update            # never delete Applications automatically
    preserveResourcesOnDeletion: true          # deleting the Application keeps the workloads
```

Why each setting is there:

| Setting | Reason |
| --- | --- |
| `automated`, `prune`, `selfHeal` | Merging the PR *is* the deployment. Drift in the cluster is reverted. Removed resources are deleted |
| `allowEmpty: false` | An empty render (for example a broken chart) can never wipe an environment |
| `ServerSideApply`, `PruneLast` | Safer field ownership, and deletions happen only after the new objects are healthy |
| `ignoreDifferences` | Fields that Kubernetes or Argo Rollouts or the HPA mutate at runtime. Without these the app would show *OutOfSync* forever and `selfHeal` would fight the controllers |
| `preserveResourcesOnDeletion` | A mistake in the ApplicationSet cannot cascade-delete production |
| Label `delivery.narx.space/environment` | The notification templates build the GitHub status name `narx/deploy-<env>` from it |
| `targetRevision: main` | Argo follows `main`. That is why `main` protection (Part 1) is the deployment control |

The `env` of the `ApplicationSet` is the *only* place environment names are listed on the Argo side. Adding a fourth environment means one more list element, a new namespace (Part 5), a new `environments/<env>/` directory and a new entry in the delivery scripts.

Do **not** apply this file yet. An ApplicationSet starts syncing the moment it exists, so you apply it at the end of Part 10, after the notification and webhook wiring below.

### 7.4 Notifications: Argo reports deployment results to GitHub

Part 8's delivery logic needs proof that a release *actually became healthy*. Argo CD Notifications provides it by writing a **commit status** called `narx/deploy-<env>` on the Git commit that was deployed, using the Observer GitHub App from Part 1.

Three triggers give the three states:

| Trigger | Fires when | Posts |
| --- | --- | --- |
| `narx-pending` | A sync is `Running` against a known revision | `pending` |
| `narx-healthy` | Sync `Succeeded`, `Synced`, `Healthy`, **and the PostSync smoke Job `commerce-smoke-*` succeeded with an image** | `success` |
| `narx-failed` | Sync `Error` or `Failed`, or health `Degraded` | `failure` |

The success condition is the important one. It does not trust "Healthy" alone. It requires the smoke Job hook to have run and succeeded.

`applications/notifications.yaml` (the real structure; one of the three shown in full, the others follow the same pattern):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  template.narx-healthy: |
    github:
      repoURLPath: "{{.app.spec.source.repoURL}}"
      revisionPath: "{{.app.status.operationState.syncResult.revision}}"
      status:
        state: success
        label: 'narx/deploy-{{index .app.metadata.labels "delivery.narx.space/environment"}}'
  trigger.narx-healthy: |
    - description: Commerce healthy deployment evidence
      oncePer: "app.status.operationState.startedAt + ':' + (app.status.health.lastTransitionTime ?? '')"
      send: [narx-healthy]
      when: "app.status.operationState != nil && app.status.operationState.phase == 'Succeeded' && app.status.sync.status == 'Synced' && app.status.health.status == 'Healthy' && app.status.operationState.syncResult != nil && app.status.operationState.syncResult.revision != '' && app.status.operationState.syncResult.resources != nil && any(app.status.operationState.syncResult.resources, { #.kind == 'Job' && #.hookType == 'PostSync' && #.hookPhase == 'Succeeded' && #.name startsWith 'commerce-smoke-' && #.images != nil && len(#.images) > 0 })"
  # template.narx-pending / trigger.narx-pending  -> state: pending, phase == 'Running'
  # template.narx-failed  / trigger.narx-failed   -> state: failure, phase in ['Error','Failed'] or health == 'Degraded'
```

Copy `narx-pending` and `narx-failed` from the pattern, changing `state`, the `when` expression and the revision path as the comments say. The failed template falls back to the operation's revision if no sync result exists yet.

The optional Slack summary adds `service.webhook.slack` (`url: $narx-slack-webhook`), two templates (`narx-slack-deployed`, `narx-slack-failed`) and two triggers. Skip Slack on a first build.

**Installing it.** The `service.github` block and its private-key Secret are *not* in Git, since they hold a credential. The reference installs them with `bootstrap.py configure-observer`, which merges only the project-owned keys, refuses to overwrite an existing different integration, and checks the key is an unencrypted PEM. The equivalent by hand:

```bash
# 1. the Observer App private key (from Part 1), kept outside the repo
kubectl -n argocd patch secret argocd-notifications-secret --type merge \
  -p "$(jq -n --rawfile k observer-app.pem '{stringData:{"narx-github-privateKey":$k}}')" \
  || kubectl -n argocd create secret generic argocd-notifications-secret --from-file=narx-github-privateKey=observer-app.pem

# 2. the GitHub service, referencing that secret key
kubectl -n argocd patch configmap argocd-notifications-cm --type merge -p "$(jq -n \
  --arg svc "appID: $OBSERVER_APP_ID\ninstallationID: $OBSERVER_INSTALLATION_ID\nprivateKey: \$narx-github-privateKey\n" \
  '{data:{"service.github":$svc}}')"

# 3. the Narx templates and triggers from Git
kubectl -n argocd patch configmap argocd-notifications-cm --type merge --patch-file <(python3 -c \
  "import yaml,json;print(json.dumps({'data':yaml.safe_load(open('applications/notifications.yaml'))['data']}))")
```

Find the installation id with `gh api /orgs/YOUR_ORG/installations` or from the App's installation URL. Use the **Observer** App here, not the Release App. The Observer has only `statuses: write`, so a leaked Argo secret can mark commits green but cannot push code or open PRs.

### 7.5 The GitHub push webhook

Argo polls Git every 3 minutes by default. A signed webhook makes a merge show up in seconds and is what keeps delivery fast. It needs Argo to be reachable from GitHub (Part 9 covers the tunnel), and it uses a random shared secret stored in `argocd-secret`.

```bash
SECRET=$(openssl rand -hex 32)
kubectl -n argocd patch secret argocd-secret --type merge \
  -p "{\"stringData\":{\"webhook.github.secret\":\"$SECRET\"}}"

gh api --method POST repos/YOUR_ORG/platform-gitops/hooks --input - <<JSON
{ "name": "web", "active": true, "events": ["push"],
  "config": { "url": "https://argocd.YOUR_DOMAIN/api/webhook", "content_type": "json", "insecure_ssl": "0", "secret": "$SECRET" } }
JSON
```

The reference script does the same but is idempotent: it reuses the existing secret, patches the existing hook instead of creating a duplicate, and refuses to proceed if two hooks point at the same URL. Patch only the `webhook.github.secret` key. Replacing the whole `argocd-secret` would delete the admin password hash and the signing key.

### 7.6 Checkpoint for Part 7

1. `kubectl apply --dry-run=server -f applications/local/commerce.yaml` is accepted (AppProject and ApplicationSet). Do not apply for real yet.
2. `kubectl -n argocd get cm argocd-notifications-cm -o yaml | grep -E 'trigger.narx|service.github'` lists the three Narx triggers and the GitHub service.
3. `kubectl -n argocd logs deploy/argocd-notifications-controller` shows no authentication errors for the GitHub service.
4. The webhook shows in the repo settings with a recent *ping* delivery once Part 9's tunnel is up. A 4xx there usually means the secret does not match.

## Part 8: Build the delivery automation

This is the brain of the platform. After CI publishes signed images, this automation decides **what** may be deployed, **opens PRs** that change `release.json`, **waits** for Argo's proof that each environment is healthy, and **rolls back** on failure. It is a workflow set plus two Python scripts in `platform-gitops`.

### 8.1 Files to create

```text
platform-gitops/
├── .github/workflows/
│   ├── commerce.yml                 # the master graph (repository_dispatch: ci-started)
│   ├── reusable-verify.yml          # read-only evidence checks
│   ├── reusable-release-stage.yml   # the ONLY job that can write release state
│   ├── release-verification.yml     # PR gate: pull_request_target
│   ├── recovery.yml                 # rollback proposals
│   └── ci.yml                       # chart validation, calls platform-ci helm.yml
├── .github/actions/business/action.yml   # end-to-end test of the exact images
├── policy/builders.json             # which platform-ci commits may sign images
└── scripts/
    ├── delivery.py                  # about 1150 lines: all release logic
    └── source_gate.py               # about 190 lines: reads CI evidence
```

Be honest about effort: `delivery.py` is the largest single file in the system. Rebuild it **in the order of its functions below**, testing each with the fixtures from 8.9. Do not try to write it in one pass.

### 8.2 `policy/builders.json`: who is allowed to sign

Verification trusts an image only if it was signed by `service.yml` at one of these `platform-ci` commits. Put in the SHA you pinned in Part 4:

```json
{ "workflowCommits": [ "<full 40-char platform-ci SHA used by the app repos>" ] }
```

When you upgrade platform-ci, **add** the new SHA here first (a reviewed PR), then bump the app repos, and only later remove the old one. Images signed by the old pipeline then stay deployable and rollbackable.

### 8.3 `scripts/delivery.py`, piece by piece

**Constants.** These tables are the allowlist for the entire system. Change the org name and repo names:

```python
COMPONENTS = {            # component -> source repository
    "frontend": "commerce-frontend", "catalogue": "commerce-catalogue",
    "orders": "commerce-orders", "cart": "commerce-orders",
}
ALIASES = {               # Helm alias -> component whose image it runs
    "frontend": "frontend", "catalogue": "catalogue", "orders": "orders",
    "cart": "cart", "publisher": "orders", "worker": "orders",
}
ENVIRONMENTS = ("dev", "qa", "production")
PREDICATE = "https://narx.space/attestations/release/v1"   # same URI as service.yml
```

**A `run()` wrapper** that runs commands as argument lists (never `shell=True`), returns stripped stdout, and raises on failure. Also `require(cond, msg)` that raises `ValueError`. Every other function uses these two.

**`facts_valid(fact)`** checks one component record. Exact keys, no extras, strict formats:

```python
require(set(fact) == {"component","image","digest","repository","commit","runId"}, "unexpected release fact fields")
require(fact["repository"] == "ORG/" + COMPONENTS[fact["component"]], "unexpected source repository")
require(re.fullmatch("[a-f0-9]{40}", fact["commit"]), "invalid source commit")
require(type(fact["runId"]) is int and fact["runId"] > 0, "invalid workflow run")
require(re.fullmatch("sha256:[a-f0-9]{64}", fact["digest"]), "mutable or invalid digest")
require(fact["image"] == "ghcr.io/<org lowercase>/commerce-" + fact["component"], "unexpected registry or image")
```

**`release_id` and `bundle`** turn four facts into the whole `release.json`. This is the deterministic function behind the contract from Part 7. Same facts always give the same id, so a retry cannot create a second release.

```python
def release_id(components):
    return hashlib.sha256(json.dumps(components, sort_keys=True, separators=(",", ":")).encode()).hexdigest()

def bundle(components, previous=None):
    require(set(components) == set(COMPONENTS), "a deployable release requires all four components")
    for name, fact in components.items():
        facts_valid(fact, name)
    result = {"release": {"ready": True, "id": release_id(components),
                          "components": components, "previous": previous}}
    for alias, component in ALIASES.items():
        fact = components[component]
        result[alias] = {"enabled": True,
            "image": {"repository": fact["image"], "digest": fact["digest"]},
            "podAnnotations": {"delivery.narx.space/release": result["release"]["id"],
                               "delivery.narx.space/source-commit": fact["commit"]}}
    return result
```

A release is **always all four components together**, even if only one service changed. The others are carried over from the last released facts. This is what "promote the exact bundle" means.

**`validate(value)`** is the schema check for a `release.json`. It rebuilds the bundle from `release.components` and requires the file to equal it byte for byte (as JSON). It means nobody can hand-edit an image digest in a way that does not match its recorded provenance. It also accepts the bootstrap form `{"release": {"ready": false, "id": "", "components": {}, "previous": null}, "frontend": {"enabled": false}, ...}` for every alias. **That means the stub in Part 7 must be the full bootstrap form, not the shorter one.** Use this for the three starting `release.json` files:

```json
{
  "release": { "ready": false, "id": "", "components": {}, "previous": null },
  "frontend": { "enabled": false }, "catalogue": { "enabled": false },
  "orders": { "enabled": false }, "cart": { "enabled": false },
  "publisher": { "enabled": false }, "worker": { "enabled": false }
}
```

**`verify_image(fact)`** is the supply-chain gate. It runs `cosign verify-attestation` on `image@digest` and demands that the signature came from *this* identity: `platform-ci`'s `service.yml` at an approved commit, run by GitHub Actions, in the right source repo, on `main`, triggered by `push`, at the exact source commit. Then it checks the signed provenance equals what the release record says, and that an SBOM attestation exists.

```python
for builder in builders:                      # each SHA from policy/builders.json
    common = ["cosign", "verify-attestation",
        "--certificate-identity", f"https://github.com/ORG/platform-ci/.github/workflows/service.yml@{builder}",
        "--certificate-oidc-issuer", "https://token.actions.githubusercontent.com",
        "--certificate-github-workflow-repository", fact["repository"],
        "--certificate-github-workflow-ref", "refs/heads/main",
        "--certificate-github-workflow-sha", fact["commit"],
        "--certificate-github-workflow-trigger", "push"]
    output = run(*common, "--type", PREDICATE, reference)       # reference = image@digest
    # decode each DSSE envelope, require subject digest == fact digest and
    # statement["predicate"] == {repository, commit, component, runId, workflow, ref}
    run(*common, "--type", "cyclonedx", reference)              # SBOM must verify too
```

This is why Part 3 signed with the **keyless** flow and attached a **custom attestation**. An image that someone pushed by hand, or built from a branch, cannot satisfy this.

**`successful_run(fact)`** asks the GitHub API that the source run `fact.runId` concluded `success`, was a `push` to `main`, at `fact.commit`, from `.github/workflows/ci.yml` of the right repo.

**`released_facts()`** collects the newest valid fact for each component. For every repo it lists GitHub Releases whose tag matches `<component>-<40 hex>`, downloads the `release.json` asset (the one from Part 3.8), validates it, checks its source run succeeded, keeps the newest by `compare/...` (`status == ahead`), and verifies the image signature. The result is the set of four facts the next release is made from.

**`healthy(revision, environment)`** is the second gate and the one that closes the loop with Argo. It looks for a commit status named `narx/deploy-<env>` on that Git revision (or the nearest earlier commit that touched `charts`, `environments/<env>` or the Argo application files) and requires state `success` **created by the Observer bot**:

```python
statuses = api(f"repos/ORG/platform-gitops/commits/{rev}/statuses?per_page=100")
match = next((s for s in statuses if s["context"] == "narx/deploy-" + environment), None)
return bool(match) and match["state"] == state and match["creator"]["login"] == os.environ["NARX_DEPLOYMENT_BOT_LOGIN"]
```

This is why `NARX_DEPLOYMENT_BOT_LOGIN` is a variable (Part 1): a status posted by anyone else, including a person, does not count.

**`next_bundle`, `rollback`**:

- `next_bundle(current, facts, revision, env)` requires the current environment to be healthy, stores it as `previous` (with the GitOps commit it ran from), and returns the new bundle.
- `rollback(current, env)` requires `previous` to be in the same environment **and** to have healthy evidence, and returns `bundle(previous.components)` (with no new `previous`, so there is no ping-pong loop).

**`open_pr(environment, value, reason)`** writes the file on a branch `release/<env>-<first 16 of id>` and opens a PR as the Release App bot. If the PR already exists it merges current `main` into it (resolving conflicts only inside the generated file) and pushes. For production it requests a reviewer. For dev and QA it turns on **auto-merge** with a `--match-head-commit` guard, so a changed PR can never merge unseen:

```python
run("git", "switch", "-c", branch, "origin/main")
write(ROOT / path, value)                       # environments/<env>/release.json
run("git", "add", path)
run("git", "-c", "user.name=<release app>[bot]", "-c", "user.email=<id>+<release app>[bot]@users.noreply.github.com",
    "commit", "-m", f"{reason}: {environment} {value['release']['id'][:16]}")
run("git", "push", "origin", branch)
run("gh", "pr", "create", "--repo", "ORG/platform-gitops", "--base", "main", "--head", branch,
    "--title", f"{reason}: {environment} {value['release']['id'][:16]}", "--body-file", body)   # + --reviewer for production
# dev and qa only:
run("gh", "pr", "merge", branch, "--repo", "ORG/platform-gitops", "--auto", "--squash", "--match-head-commit", expected_sha)
```

**`verify_candidate(value, environment, base_revision, states)`** is what the PR gate (8.5) calls. It reads the candidate as **data**, never executing it. Rules: a rollback must equal the trusted rollback of the current state. Otherwise, for QA the facts must equal Dev's current facts and Dev must be healthy, for production they must equal QA's and QA must be healthy, and `previous` must record the current healthy state. Every fact then needs a successful source run and a verified signature.

**`advance_stage(environment, expected)`** is one step of the pipeline:

- For **dev**: wait for the source run to finish, compute `released_facts()`, refuse a stale event (a newer commit superseded this one), and open the Dev release PR if the computed release id differs from the current one.
- For **qa** and **production**: require that the upstream environment still has the expected release id and is healthy, take its facts, and open the promotion PR.
- It returns outputs `release-id`, `active`, `pr-number`, `pr-url` for the workflow to use. `active=false` means nothing is left to do.

**`wait_for_deployment`** polls `origin/main` until `environments/<env>/release.json` has the expected id, then until `healthy()` is true. It fails immediately if a trusted *failure* status appears. Network blips only retry, they never count as success.

**`wait_for_approval`** watches the production PR until it is merged. It checks that the PR is the expected internal branch (`release/production-<id16>`) and touches only `environments/production/release.json`. It can only *observe*. It cannot approve or merge.

**`recover_stage`, `observe_production`** and `current_recovery_event`: see 8.7.

The `main()` function exposes the operations used by the workflows: `validate`, `fixtures`, `verify-candidate`, `stage`, `wait`, `wait-approval`, `recover`, `rollback`, `observe-production`.

### 8.4 `scripts/source_gate.py`: trust evidence, not job status

The master workflow does not read the app repo's job results. It reads the `gate.json` artifacts from Part 3.8 and validates them strictly. The three gates are `tests`, `quality` and `publication`.

```python
REPOS = {"ORG/commerce-" + n for n in ("frontend", "catalogue", "orders")}

def identity(event):            # from the repository_dispatch client_payload
    repo, commit, run_id = (event["client_payload"][k] for k in ("repository", "commit", "runId"))
    # repo must be in REPOS, commit 40 hex, run_id a positive int

def validate(record, repo, commit):
    # the run must be: head_sha == commit, event == push, head_branch == main,
    # path == .github/workflows/ci.yml, head_repository == repo

def evidence(gate, record, repo, commit, run_id):
    # download artifact narx-ci-v1-<gate>-<run_attempt> from repos/<repo>/actions/runs/<run_id>/artifacts
    # it must be unique, < 64 KB, belong to this run, hold only gate.json
    # gate.json must equal {schemaVersion:1, gate, repository, commit, runId, runAttempt, result:"success", releases:[...]}
    # releases only allowed for gate == publication; image must be ghcr.io/<org>/commerce-<component>;
    # digest must match sha256:<64 hex>; component must be allowed for that repo
```

It polls every 15 seconds until the artifact appears. If the source run finished but the artifact is missing it allows 60 seconds for indexing, then fails. For `publication` it also writes `deploy=true|false` to `GITHUB_OUTPUT`, depending on whether the run published any image. That output is what skips the whole rollout for docs-only changes.

### 8.5 The workflows

**`release-verification.yml`** gates every PR to `platform-gitops`. It uses `pull_request_target`, which runs with write-capable tokens, so it is built to never run PR code:

```yaml
name: Trusted release verification
on:
  pull_request_target:
    types: [opened, synchronize, reopened, ready_for_review]
permissions: { contents: read }
jobs:
  verify:
    runs-on: ubuntu-24.04
    permissions: { contents: read, pull-requests: read, statuses: write, packages: read }
    steps:
      # SECURITY: check out the reviewed BASE commit. Never the PR head.
      - uses: actions/checkout@<sha>
        with: { ref: "${{ github.event.pull_request.base.sha }}", fetch-depth: 0, persist-credentials: false }
      - name: Mark pending, then fetch candidate release JSON as data only
        run: |
          gh api --method POST "repos/$GITHUB_REPOSITORY/statuses/$HEAD_SHA" \
            -f state=pending -f context=narx/release-verification -f description='Checking immutable release policy'
          # list PR files; call delivery.validate_review_scope(files, author, head_repo);
          # for each environments/<env>/release.json in the PR: fetch it from the HEAD commit through the
          # contents API as DATA (size <= 64 KB), save to $RUNNER_TEMP, refuse delete or rename.
      - uses: sigstore/cosign-installer@<sha>
      - name: Apply trusted policy to candidate JSON
        run: python3 scripts/delivery.py verify-candidate "$candidate" --environment "$env" --revision "$BASE_SHA"
      - name: Publish result on the candidate commit
        if: always()
        run: |
          state=failure; [ "$RESULT" = success ] && state=success
          gh api --method POST "repos/$GITHUB_REPOSITORY/statuses/$HEAD_SHA" -f "state=$state" -f context=narx/release-verification -f description='Trusted immutable release validation'
```

The context name `narx/release-verification` is the required check you listed in Part 1. Because the **script that judges the PR comes from `main`**, a malicious PR cannot rewrite its own rules.

`validate_review_scope` adds one more rule. A PR that changes only the Dev or QA `release.json` must change exactly one file, be authored by the Release App bot (by login, numeric id and type `Bot`), come from a branch inside the same repo, and only *modify* an existing file. Anything else needs human review, which is what the ruleset's file patterns demand.

**`reusable-verify.yml`** is a read-only job with `contents: read`, `statuses: read` and `pull-requests: read`. It installs `PyYAML==6.0.3` and dispatches on an `operation` input:

```yaml
- name: Verify source or deployment evidence
  env: { GH_TOKEN: "${{ github.token }}", NARX_DEPLOYMENT_BOT_LOGIN: "${{ vars.NARX_DEPLOYMENT_BOT_LOGIN }}", OPERATION: "${{ inputs.operation }}" }
  run: |
    case "$OPERATION" in
      tests|quality|publication) python3 scripts/source_gate.py "$OPERATION" ;;
      wait)               python3 scripts/delivery.py wait "$TARGET_ENVIRONMENT" --bundle "$RELEASE_ID" --timeout "$WAIT_TIMEOUT" ;;
      wait-approval)      python3 scripts/delivery.py wait-approval --pr-number "$PR_NUMBER" --bundle "$RELEASE_ID" --timeout "$WAIT_TIMEOUT" ;;
      observe-production) python3 scripts/delivery.py observe-production ;;
      *) echo 'Unsupported verification operation.' >&2; exit 1 ;;
    esac
```

**`reusable-release-stage.yml`** is the **only** job that can write release state. It carries the App key (through the `gitops-release` environment), and it is serialized, so two releases cannot race.

```yaml
jobs:
  advance:
    if: github.repository == 'ORG/platform-gitops' && github.ref == 'refs/heads/main' && vars.DELIVERY_ENABLED == 'true'
    concurrency: { group: release-state-mutation, cancel-in-progress: false, queue: max }
    environment: gitops-release
    permissions: { contents: read, packages: read }
    steps:
      - uses: actions/checkout@<sha>
        with: { persist-credentials: false, fetch-depth: 0 }
      - run: python3 -m pip install --disable-pip-version-check PyYAML==6.0.3
      - name: Authenticate read-only GHCR verification
        run: printf '%s' "$REGISTRY_TOKEN" | docker login ghcr.io --username "$GITHUB_ACTOR" --password-stdin
      - uses: sigstore/cosign-installer@<sha>
        with: { cosign-release: v3.1.4 }
      - id: app
        uses: actions/create-github-app-token@<sha>
        with:
          app-id: ${{ vars.NARX_RELEASE_APP_ID }}
          private-key: ${{ secrets.NARX_RELEASE_APP_PRIVATE_KEY }}
          owner: YOUR_ORG
          repositories: platform-gitops
          permission-contents: write
          permission-pull-requests: write
      - run: gh auth setup-git
        env: { GH_TOKEN: "${{ steps.app.outputs.token }}" }
      - id: stage
        env: { GH_TOKEN: "${{ steps.app.outputs.token }}", NARX_DEPLOYMENT_BOT_LOGIN: "${{ vars.NARX_DEPLOYMENT_BOT_LOGIN }}" }
        run: |
          case "$OPERATION" in
            stage) python3 scripts/delivery.py stage "$TARGET_ENVIRONMENT" --bundle "$EXPECTED_BUNDLE" ;;
            recover|rollback) python3 scripts/delivery.py "$OPERATION" "$TARGET_ENVIRONMENT" ;;
          esac
```

Its `workflow_call` declares inputs `environment`, `operation` (`stage` by default), `release-id` and outputs `release-id`, `active`, `pr-number`, `pr-url` (copied from `steps.stage.outputs`). The queue setting means human approval never holds the lock: only these short mutations are serialized.

**`commerce.yml`** is the master graph. It starts on the `ci-started` dispatch from Part 3.8 and runs the whole journey as a chain of `needs`:

```yaml
name: Commerce CI/CD
on: { repository_dispatch: { types: [ci-started] } }
permissions: { contents: read, statuses: read, pull-requests: read }
jobs:
  tests:        { uses: ./.github/workflows/reusable-verify.yml, with: { operation: tests } }          # 01
  quality:      { needs: tests,   uses: ./.github/workflows/reusable-verify.yml, with: { operation: quality } }      # 02
  publication:  { needs: quality, uses: ./.github/workflows/reusable-verify.yml, with: { operation: publication } }  # 03
  dev:                                                                                                  # 04 open Dev release PR
    needs: publication
    if: needs.publication.outputs.deploy == 'true'      # plus the repo, main and DELIVERY_ENABLED guards
    uses: ./.github/workflows/reusable-release-stage.yml
    secrets: { NARX_RELEASE_APP_PRIVATE_KEY: "${{ secrets.NARX_RELEASE_APP_PRIVATE_KEY }}" }
    with: { environment: dev }
  verify-dev:                                                                                           # 05 wait for Argo + smoke
    needs: dev
    if: needs.dev.outputs.active == 'true'
    uses: ./.github/workflows/reusable-verify.yml
    with: { environment: dev, release-id: "${{ needs.dev.outputs.release-id }}" }
  business:                                                                                             # E2E on the exact images
    needs: [dev, verify-dev]
    if: needs.dev.outputs.active == 'true'
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@<sha>
      - uses: ./.github/actions/business
  qa:           { needs: [dev, verify-dev, business], uses: ./.github/workflows/reusable-release-stage.yml, with: { environment: qa, release-id: "${{ needs.dev.outputs.release-id }}" } }   # 06
  verify-qa:    { needs: [dev, qa], uses: ./.github/workflows/reusable-verify.yml, with: { environment: qa, release-id: "${{ needs.dev.outputs.release-id }}" } }                  # 07
  production-pr:{ needs: [dev, verify-qa], uses: ./.github/workflows/reusable-release-stage.yml, with: { environment: production, release-id: "${{ needs.dev.outputs.release-id }}" } }  # 08
  approval:                                                                                             # 09 human approves + merges
    needs: [dev, production-pr]
    if: needs.production-pr.outputs.pr-number != ''
    uses: ./.github/workflows/reusable-verify.yml
    with: { operation: wait-approval, pr-number: "${{ needs.production-pr.outputs.pr-number }}", release-id: "${{ needs.dev.outputs.release-id }}", timeout-seconds: 3600 }
  production:                                                                                           # 10
    needs: [dev, production-pr, approval]
    if: ${{ !cancelled() && needs.production-pr.result == 'success' && (needs.approval.result == 'success' || needs.approval.result == 'skipped') }}
    uses: ./.github/workflows/reusable-verify.yml
    with: { environment: production, release-id: "${{ needs.dev.outputs.release-id }}", timeout-seconds: 3600 }
```

Copy the `secrets:` line onto the `qa` and `production-pr` jobs too, and add a final `summary` job (`if: always()`) that writes the stage table to the step summary. Every `if:` in the real file also repeats `github.repository == 'ORG/platform-gitops' && vars.DELIVERY_ENABLED == 'true' && github.ref == 'refs/heads/main'`. Keep those, they make a fork or a branch run inert.

The production-approval job times out after one hour. If nobody merges the PR, the *run* fails, but the PR stays open. If it is merged later, `recovery.yml`'s `production-observation` job continues the verification (8.7).

### 8.6 The business end-to-end gate

Between Dev and QA, `.github/actions/business/action.yml` runs the **exact Dev images** (by digest, with no rebuild) in an isolated Docker Compose sandbox with disposable databases and a *fixture* payment provider, then runs a Python test that drives checkout, payment, refund and queue recovery. You need three things to reproduce it:

1. A `local/compose.yaml` that starts frontend, catalogue, cart, orders, publisher, worker, Postgres, Redis, ElasticMQ and a payment fixture. Keep it in `platform-gitops` or in the orders repo.
2. A test module (`tests/test_local_stack.py`) with the business flows.
3. The action itself, whose core idea is to **rewrite the Compose config to substitute the release digests**:

```python
config = json.loads(compose_config_json)
for service, component in {"frontend":"frontend","catalogue":"catalogue","cart":"cart","orders":"orders",
                           "outbox-publisher":"orders","receipt-worker":"orders"}.items():
    config["services"][service].pop("build", None)
    config["services"][service]["image"] = facts[component]["image"] + "@" + facts[component]["digest"]
```

Then `docker compose up --no-build --wait` and `python3 -m unittest discover -s tests -p test_local_stack.py`. It generates fresh random secrets for each run, removes everything after (`down --volumes --remove-orphans`), and logs out of GHCR. If you have no such tests yet, replace this job with a stub that exits 0 and write it as a follow-up. Be explicit in the team's notes that the gate is then missing.

### 8.7 Recovery and production observation

`recovery.yml` has three entry points:

| Trigger | What it does |
| --- | --- |
| `repository_dispatch: recovery-requested` | Sent by the recovery dispatcher (Part 9) when Argo reports a failed rollout in QA or production. Calls `delivery.py recover <env>` |
| `workflow_dispatch` (choose env) | A human requests a **rollback** to the previous release |
| `pull_request: closed` on `environments/production/release.json` | A human-approved production PR was merged. Continues verification (`observe-production`), including if the master run already timed out |

`recover_stage` re-checks, **under the writer lock**, that the event really came from the Release App bot (login **and** numeric id), that the payload has exactly the keys `environment`, `revision`, `statusId`, and that the failure status is still the newest one and was created by the Observer bot (login and id). A stale or forged event only prints "no rollback proposed". If valid, it computes `rollback()`, re-verifies the previous images, and opens a rollback PR. **A rollback is itself a normal PR.** It goes through the same gates, with Dev and QA automatic and production reviewed.

Two hard rules inside: rollback never rolls back a **second** time (the new bundle has `previous = null`), and it never touches data or schema. If a release ran a database migration, a human decides.

### 8.8 Chart validation workflow (`ci.yml` in platform-gitops)

A short workflow that runs on every PR touching charts or environments. It calls `platform-ci/.github/workflows/helm.yml` (Part 3) and runs `python3 scripts/delivery.py validate` to check all three `release.json` files. Add it to the required checks.

```yaml
name: Validate GitOps
on: { pull_request: {}, push: { branches: [main] } }
permissions: { contents: read }
jobs:
  charts:
    uses: YOUR_ORG/platform-ci/.github/workflows/helm.yml@<platform-ci SHA>
  releases:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@<sha>
        with: { persist-credentials: false }
      - run: python3 -m pip install PyYAML==6.0.3 && python3 scripts/delivery.py validate
```

### 8.9 Test it without a cluster

`delivery.py fixtures <path>` writes a full valid bundle with dummy digests. Use it with a small `unittest` file so that every rule above has a failing case:

```bash
python3 scripts/delivery.py fixtures /tmp/bundle.json
python3 -c "import sys; sys.path.insert(0,'scripts'); import delivery, json; print(delivery.validate(json.load(open('/tmp/bundle.json'))))"   # True
# flip one digest by hand, and validate() must raise: 'rendered images/annotations do not match canonical release facts'
```

Write tests for: a missing component, a wrong image path, a mutable digest (`:latest` or a short hash), `previous` pointing to another environment, and rollback to something that is not healthy.

### 8.10 Checkpoint for Part 8

1. `python3 scripts/delivery.py validate` passes on the three bootstrap `release.json` files.
2. The unit tests for `facts_valid`, `bundle`, `validate` and `rollback` pass.
3. `actionlint` is clean on every workflow in `platform-gitops`.
4. Open a throwaway PR that edits `environments/production/release.json`. The `narx/release-verification` status appears as `failure` (the file is not a valid promotion), and the PR cannot merge. That is the gate working.
5. Nothing deploys yet. `DELIVERY_ENABLED` is still unset, so the master workflow is inert.

## Part 9: Monitoring, public access and the recovery dispatcher

Three separate host-level pieces, all in `platform-infrastructure/local/`. None is needed for the pipeline logic, but without them you have no dashboards, no public URL, no webhook delivery and no automatic rollback proposals.

### 9.1 Monitoring stack

The reference installs three Helm charts into the cluster, each pinned by version and archive SHA256, through `observability.py`. It renders and lints by default and only touches the cluster with `--install`. `observability-charts.json` lists them:

| Release | Chart | Namespace | What it gives you |
| --- | --- | --- | --- |
| `narx-metrics-server` | `metrics-server` 3.14.0 | `kube-system` | The metrics API the HPAs in Part 6 need |
| `narx-probes` | `prometheus-blackbox-exporter` 11.20.3 | `monitoring` | HTTP probing of each service's `/health/ready` |
| `narx-monitoring` | `kube-prometheus-stack` 92.7.0 | `monitoring` | Prometheus, Alertmanager, Grafana, default alert rules |

Use the current stable chart versions when you rebuild. Then install them in this order:

```bash
kubectl create namespace monitoring
kubectl label namespace monitoring pod-security.kubernetes.io/enforce=baseline --overwrite

helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install narx-metrics-server metrics-server/metrics-server --version 3.14.0 \
  -n kube-system -f local/metrics-values.yaml --wait
helm upgrade --install narx-probes prometheus-community/prometheus-blackbox-exporter --version 11.20.3 \
  -n monitoring -f local/probes-values.yaml --wait
helm upgrade --install narx-monitoring prometheus-community/kube-prometheus-stack --version 92.7.0 \
  -n monitoring -f local/monitoring-values.yaml --wait --timeout 10m
```

The values that matter, from the reference:

```yaml
# metrics-values.yaml: kind kubelets use self-signed certs
fullnameOverride: narx-metrics-server
args: [--kubelet-insecure-tls]
livenessProbe: { initialDelaySeconds: 120, timeoutSeconds: 5 }
```

```yaml
# probes-values.yaml: one probe module
fullnameOverride: blackbox-exporter
config:
  modules:
    http_ready:
      prober: http
      timeout: 5s
      http: { valid_status_codes: [200], method: GET, preferred_ip_protocol: ip4 }
serviceMonitor: { enabled: false }
```

```yaml
# monitoring-values.yaml (the parts to keep)
fullnameOverride: narx-monitoring
kubeEtcd: { enabled: false }          # kind hides these, so these alerts would always fire
kubeScheduler: { enabled: false }
kubeControllerManager: { enabled: false }
kubeProxy: { enabled: false }
prometheus:
  prometheusSpec:
    replicas: 1
    retention: 6h                     # a laptop-sized footprint
    retentionSize: 1GB
    scrapeInterval: 30s
    externalLabels: { project: narx-commerce }   # Alertmanager routes on this label
    storageSpec: { volumeClaimTemplate: { spec: { storageClassName: standard, accessModes: [ReadWriteOnce], resources: { requests: { storage: 2Gi } } } } }
alertmanager:
  config:
    route:
      receiver: 'null'
      group_by: [alertname, environment, namespace]
      routes:
        - receiver: narx-slack
          matchers: ['project="narx-commerce"', 'severity=~"warning|critical"']
    receivers:
      - name: 'null'
      - name: narx-slack
        slack_configs:
          - api_url_file: /etc/alertmanager/secrets/narx-monitoring-slack/webhook-url
            send_resolved: true
  alertmanagerSpec:
    secrets: [narx-monitoring-slack]   # created by hand, never in Git
```

The Slack webhook and the Grafana admin password live in Secrets that you create before installing:

```bash
kubectl -n monitoring create secret generic narx-monitoring-slack --from-file=webhook-url=slack-webhook.txt
kubectl -n monitoring create secret generic narx-monitoring-grafana \
  --from-literal=admin-user=admin --from-literal=admin-password="$(openssl rand -hex 16)"
```

If you do not use Slack, point the route at the `'null'` receiver and skip the first Secret.

Two NetworkPolicies complete it. The `commerce-isolation` policy from Part 6 already lets the `monitoring` namespace reach the app ports. `monitoring-network.yaml` is the other half: it isolates the `monitoring` namespace and allows egress to the three commerce namespaces on the app ports, and to DNS. `argocd-metrics.yaml` lets only the Prometheus pods scrape the Argo CD application controller on port 8082.

```bash
kubectl apply -f local/monitoring-network.yaml -f local/argocd-metrics.yaml
```

Add `ServiceMonitor` or `Probe` resources that watch the six services' `/health/ready` through the blackbox exporter, and a few `PrometheusRule` alerts (pod crash loops, deployment not available, a probe failing for 5 minutes, Argo app `OutOfSync` or `Degraded`). The reference does this inside `observability.py`. If you rebuild by hand, keep alerts few and actionable. The default kube-prometheus rules are loud.

A good first dashboard check is Grafana's built-in *Kubernetes / Compute Resources / Namespace (Pods)* for `commerce-production`.

### 9.2 Public access (the reference's approach, with a caveat)

The cluster has no ingress controller and no LoadBalancer. Instead, each public hostname is a Cloudflare Tunnel route to a loopback port on the host, and each loopback port is a `kubectl port-forward` run by systemd. The mapping is in `access.json`:

```json
{
  "dev":        { "namespace": "commerce-dev",        "service": "commerce-frontend", "localPort": 18080, "servicePort": 80,   "hostname": "narx-dev.YOUR_DOMAIN" },
  "qa":         { "namespace": "commerce-qa",         "service": "commerce-frontend", "localPort": 18081, "servicePort": 80,   "hostname": "narx-qa.YOUR_DOMAIN" },
  "production": { "namespace": "commerce-production", "service": "commerce-frontend", "localPort": 18082, "servicePort": 80,   "hostname": "narx-prod.YOUR_DOMAIN" },
  "grafana":    { "namespace": "monitoring", "service": "narx-monitoring-grafana",      "localPort": 13000, "servicePort": 80,   "hostname": "narx-grafana.YOUR_DOMAIN" },
  "prometheus": { "namespace": "monitoring", "service": "narx-monitoring-prometheus",   "localPort": 19090, "servicePort": 9090, "hostname": "narx-prometheus.YOUR_DOMAIN" },
  "alertmanager": { "namespace": "monitoring", "service": "narx-monitoring-alertmanager", "localPort": 19093, "servicePort": 9093, "hostname": "narx-alerts.YOUR_DOMAIN" }
}
```

One **templated** systemd unit, `narx-access@.service`, runs a port-forward per entry. `%i` is the entry name, and its parameters come from `/etc/narx-access/<name>.env`:

```ini
[Unit]
Description=Narx %i loopback access for Cloudflare Tunnel
Wants=network-online.target
After=network-online.target docker.service
StartLimitIntervalSec=0

[Service]
Type=simple
EnvironmentFile=/etc/narx-access/%i.env
ExecStart=/usr/bin/kubectl --kubeconfig=/root/.kube/config --context=kind-narx-commerce --cache-dir=/run/narx-access-%i/cache --namespace=${NAMESPACE} port-forward --address=127.0.0.1 service/${SERVICE} ${LOCAL_PORT}:${SERVICE_PORT}
Restart=always
RestartSec=5
RuntimeDirectory=narx-access-%i
RuntimeDirectoryMode=0700
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=read-only
CapabilityBoundingSet=
UMask=0077

[Install]
WantedBy=multi-user.target
```

Create the env files and start the units:

```bash
sudo mkdir -p /etc/narx-access
for name in dev qa production grafana prometheus alertmanager; do
  python3 - "$name" <<'PY' | sudo tee /etc/narx-access/$name.env >/dev/null
import json, sys
e = json.load(open('local/access.json'))[sys.argv[1]]
print(f"NAMESPACE={e['namespace']}\nSERVICE={e['service']}\nLOCAL_PORT={e['localPort']}\nSERVICE_PORT={e['servicePort']}")
PY
  sudo systemctl enable --now narx-access@$name.service
done
```

Argo CD needs its own unit, because its origin is `argocd-server:443` and the webhook must reach it. Use the reference unit with port `8080:443` (`narx-argocd-forward.service`, same hardening as above, no env file).

The tunnel itself (`cloudflared`) is **not** in the reference repo, so the following is a generic sketch, not a copy of their file. Create a named tunnel in your Cloudflare account, add DNS routes, and map hostnames to the loopback ports:

```yaml
# /etc/cloudflared/config.yml (sketch)
tunnel: <tunnel-id>
credentials-file: /etc/cloudflared/<tunnel-id>.json
ingress:
  - { hostname: narx-dev.YOUR_DOMAIN,  service: "http://127.0.0.1:18080" }
  - { hostname: narx-qa.YOUR_DOMAIN,   service: "http://127.0.0.1:18081" }
  - { hostname: narx-prod.YOUR_DOMAIN, service: "http://127.0.0.1:18082" }
  - { hostname: argocd.YOUR_DOMAIN,    service: "https://127.0.0.1:8080", originRequest: { noTLSVerify: true } }
  - { hostname: narx-grafana.YOUR_DOMAIN, service: "http://127.0.0.1:13000" }
  - service: http_status:404
```

A word of caution you should pass on to your team. A tunnel to Grafana, Prometheus, Alertmanager and the Argo UI makes admin interfaces internet-reachable. Put **Cloudflare Access** (SSO) in front of every hostname **except** the three storefront ones and the Argo `/api/webhook` path. For the webhook path GitHub's signed secret is the protection. Also note that `kubectl port-forward` is a convenience for a single laptop or VM, not a production ingress. See the Appendix for the real-cluster replacement.

### 9.3 The recovery dispatcher

Argo and the notifications controller run **inside** the cluster, but the rollback workflow runs in GitHub. Something has to carry a failure from one to the other. The reference does it with a small, dependency-free Python script on a timer on the host. It was chosen over a notification webhook, because a polling timer needs no inbound access and sends nothing to GitHub when everything is healthy.

How `recovery_dispatcher.py` works, step by step:

1. Under a file lock, it runs `kubectl -n argocd get applications -o json`.
2. `candidates()` keeps only `narx-commerce-qa` and `narx-commerce-production` that belong to the right project, and whose operation phase is `Error` or `Failed`, or whose health is `Degraded`. It extracts the 40-char Git revision.
3. For each, it reads the public commit statuses for that revision from the GitHub API (no token needed) and calls `trusted_failure()`. The **newest** `narx/deploy-<env>` status must be `failure` and created by the Observer bot (login **and** numeric id). A newer pending or success status, or one from anybody else, means nothing is sent.
4. It compares with its saved state (`/var/lib/narx-recovery/state.json`). The same environment, revision and status id is never sent twice.
5. It checks `main` really contains the `recovery-requested` trigger, then mints a short-lived Release App installation token (an RS256 JWT signed with `openssl dgst -sha256 -sign`, restricted to `platform-gitops` and `contents: write`) and sends:

```python
api(f"repos/{REPOSITORY}/dispatches", token,
    {"event_type": "recovery-requested",
     "client_payload": {"environment": env, "revision": rev, "statusId": status_id}})
```

The three constants at the top (`REPOSITORY`, `OBSERVER` and `OBSERVER_ID`) must be changed to your org and your Observer App's bot login and numeric id. Without the change, `trusted_failure` never matches and the dispatcher sends nothing. The dispatch comes from the Release App, which is exactly what `recovery.yml` (Part 8) checks as `github.event.sender.login/id`.

Install it as a timer:

```ini
# /etc/systemd/system/narx-recovery-dispatch.timer
[Unit]
Description=Check Narx recovery candidates without creating empty Actions runs
[Timer]
OnBootSec=2min
OnUnitInactiveSec=2min
AccuracySec=10s
Unit=narx-recovery-dispatch.service
[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/narx-recovery-dispatch.service
[Unit]
Description=Dispatch only verified Narx QA/Production recovery events
Wants=network-online.target
After=network-online.target docker.service
[Service]
Type=oneshot
Environment=KUBECONFIG=/root/.kube/config
ExecStart=/usr/bin/python3 /opt/narx-recovery/recovery_dispatcher.py --state /var/lib/narx-recovery/state.json --config /etc/narx-recovery/config.json --dispatch
StateDirectory=narx-recovery
StateDirectoryMode=0700
RuntimeDirectory=narx-recovery
RuntimeDirectoryMode=0700
TimeoutStartSec=90
MemoryMax=96M
CPUQuota=25%
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=read-only
CapabilityBoundingSet=
UMask=0077
```

```bash
sudo install -d -m 700 /opt/narx-recovery /etc/narx-recovery
sudo install -m 755 local/recovery_dispatcher.py /opt/narx-recovery/
# private config: the Release App id, installation id and key path
sudo tee /etc/narx-recovery/config.json >/dev/null <<EOF
{ "appId": $RELEASE_APP_ID, "installationId": $RELEASE_INSTALLATION_ID, "privateKeyFile": "/etc/narx-recovery/release-app.pem" }
EOF
sudo install -m 600 release-app.pem /etc/narx-recovery/release-app.pem
sudo chmod 600 /etc/narx-recovery/config.json
# first try WITHOUT --dispatch (the default is a dry run):
sudo python3 /opt/narx-recovery/recovery_dispatcher.py --state /tmp/narx-state.json
sudo systemctl enable --now narx-recovery-dispatch.timer
```

The script refuses to run `--dispatch` unless the key file is owner-only. Note that it uses the **Release** App key, which the Observer must never hold.

There is a design trade-off to name. Recovery is **detection plus proposal**. The timer only reports a failure. A rollback PR is then created by the normal pipeline and reviewed like any other. The system never rolls itself back silently.

### 9.4 Checkpoint for Part 9

1. `kubectl -n monitoring get pods` is all Running, and `kubectl top pods -n commerce-dev` works (metrics-server).
2. Grafana opens locally through the port-forward unit (`curl -I http://127.0.0.1:13000/login`).
3. `systemctl status narx-access@production narx-argocd-forward` is `active (running)` for each, and they survive a restart (`Restart=always`).
4. Through the tunnel, `curl -I https://argocd.YOUR_DOMAIN/api/webhook` returns a response from Argo (a 4xx for a bare GET is fine), and the repo's webhook *Recent deliveries* shows a green ping.
5. The recovery dry run prints nothing (or *no event sent* lines) when everything is healthy, and `systemctl list-timers | grep narx-recovery` shows the next run.

## Part 10: The first end-to-end run and troubleshooting

Everything is built but switched off. This part turns it on in a safe order, walks one change from a PR to production, and lists the failures you will most likely meet.

### 10.1 Activation order

Order matters, because each step depends on the previous one being proven.

1. **Apply the Argo objects with the gate closed.** All three `release.json` files are still the bootstrap form, so Argo has nothing to render.

   ```bash
   kubectl apply -f applications/local/commerce.yaml
   kubectl -n argocd get applications          # narx-commerce-dev|qa|production
   ```

   Each app should show `Synced`/`Healthy` with **zero** resources. A sync error here is almost always an AppProject or cluster-registration name mismatch (Part 5.8 and 7.2).
2. **Install the notification templates and the webhook** (Part 7.4 and 7.5), if you have not already.
3. **Seed all four components.** The delivery graph refuses to deploy unless it can find a signed release for *all four* components (`frontend`, `catalogue`, `orders`, `cart`). Orders and cart come from one repo, so three pushes are needed. Set `DELIVERY_ENABLED=true` in the three app repos **and** in `platform-gitops`, then push a small real change (a comment in the README does not count, since docs-only changes skip the build) to each app repo's `main` through a normal PR.

   ```bash
   for r in commerce-frontend commerce-catalogue commerce-orders platform-gitops; do
     gh variable set DELIVERY_ENABLED --body true -R $ORG/$r
   done
   ```

   Do the three app merges **one after another**, waiting for each CI run to finish. After each, check GHCR for the new `commerce-<component>` image and a GitHub Release named `<component>-<sha>`.

   While you seed, the master workflow (`commerce.yml`) will start on each `ci-started` dispatch. The first two runs fail at `dev` with *all four signed components are required*. **That is expected.** Only the last run, after all four exist, can proceed.
4. **Watch the final run.** It does its work in the order in Part 8.5.

### 10.2 What a healthy first run looks like

| Stage | You should see |
| --- | --- |
| 01 to 03 | Green. Each reads a `gate.json` from the source CI run |
| 04 Dev | A PR titled `release: dev <id16>` from the Release App bot. `narx/release-verification` goes pending then success, and auto-merge merges it |
| Argo | `narx-commerce-dev` syncs in waves: settings, data stores, orders, catalogue and cart, publisher, worker, frontend, then the PostSync smoke Job |
| 05 | `narx/deploy-dev` shows `pending` then `success` on the merge commit. The job turns green |
| Business E2E | Passes (or is the stub you chose in 8.6) |
| 06 and 07 | The same for QA. The Rollout runs pre-promotion analysis, switches, then runs post-promotion analysis |
| 08 | A production PR requests your reviewer. It does **not** auto-merge |
| 09 | The job waits, up to an hour, for the PR to be merged |
| 10 | After you review and merge, `narx/deploy-production` goes green and the stage turns green |

Watch it from the cluster:

```bash
watch -n3 'kubectl -n argocd get applications; echo; kubectl -n commerce-dev get pods'
kubectl argo rollouts get rollout commerce-frontend -n commerce-qa --watch   # needs the kubectl-argo-rollouts plugin
gh api repos/$ORG/platform-gitops/commits/<merge-sha>/statuses --jq '.[] | [.context,.state,.creator.login] | @tsv'
```

### 10.3 Prove the safety nets once

A pipeline you have not seen fail is a pipeline you do not understand. Try these deliberately, on Dev or QA, and see that each stops as designed.

1. **Bad image.** Make the frontend return 500 from `/health/ready` in a test branch. CI fails at the integration job or at the smoke gate, so nothing is promoted.
2. **Unsigned image.** Push an image to GHCR by hand and put its digest in a Dev `release.json` PR. `narx/release-verification` fails with *image lacks trusted, source-bound provenance and SBOM*.
3. **Failed rollout.** Break the production Rollout analysis (for example point `target-url` at a non-existing service on a test branch). Argo reports `Degraded`, the Observer posts `narx/deploy-production = failure`, and within about two minutes the dispatcher sends `recovery-requested` and a rollback PR appears.
4. **Rollback.** Run *03 - Recovery* manually for QA (`workflow_dispatch`). A rollback PR for the previous release opens and, for QA, auto-merges.
5. **Argo drift.** `kubectl -n commerce-dev scale deploy commerce-catalogue --replicas=3`. `selfHeal` returns it to 1 within seconds.

### 10.4 Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Unexpected component, repository or build context` in build | Repo name not in the `expected` table of `build.yml` | Part 3.4, match org and repo names exactly |
| `Required coverage report is missing or empty` | The Dockerfile `analysis` stage does not output the coverage file | Part 2 table of coverage files |
| Trivy fails the build | A HIGH or CRITICAL CVE in the base image or dependencies | Update the base image or dependency. The ignore file is empty on purpose |
| `intake` job: *Resource not accessible by integration* | The Release App is not installed on `platform-gitops`, or lacks Contents write | Part 1, app permissions and installation |
| `commerce.yml` never starts | `DELIVERY_ENABLED` unset, or the dispatch went to the wrong repo, or `commerce.yml` is not on the default branch | Check the repo variable and the dispatch in the app repo's `intake` log |
| *all four signed components are required* | One of the four components has no Release yet | Merge one real change in each app repo (10.1 step 3) |
| *image lacks trusted, source-bound provenance and SBOM* | Builder SHA not in `policy/builders.json`, wrong org in the `--certificate-identity`, or different attestation URI | Compare the signing identity with `cosign verify-attestation` run by hand. Check `PREDICATE` matches in both repos |
| *deployment observer identity is not configured* | `NARX_DEPLOYMENT_BOT_LOGIN` unset or does not end in `[bot]` | Part 1 variables |
| `wait` job times out but Argo is Healthy | No `narx/deploy-<env>` status. Notifications not configured, wrong Observer installation id, or the smoke Job did not run with an image | `kubectl -n argocd logs deploy/argocd-notifications-controller`. Confirm the `commerce-smoke-*` Job ran |
| Status exists but `healthy()` is false | The status creator is not the configured bot | The login in `NARX_DEPLOYMENT_BOT_LOGIN` must be exactly `<app-slug>[bot]` |
| Argo app `OutOfSync` forever | A mutated field that needs `ignoreDifferences` | Look at the diff in the Argo UI, then add a precise path |
| Sync fails with *resource not permitted* | A kind is missing in the AppProject whitelist | Part 7.2 |
| Sync fails with *no matches for kind Rollout* | Rollouts CRDs not installed | Part 5.5 |
| Pods `CreateContainerConfigError` | Secret `commerce-runtime` or a key missing | Part 5.6. Compare the keys with the chart's `secretKeyRef` list |
| Pods rejected by `PodSecurity` | Image runs as root, or a chart change dropped a security field | Part 2 and 6.3 |
| `ImagePullBackOff` | Private GHCR package and no `ghcr-pull`, or an expired token | Part 5.7 |
| Postgres pod `CrashLoopBackOff` | Read-only root plus a missing writable `/var/run/postgresql` | Add an `emptyDir` mount for it |
| Prometheus alerts always firing for etcd or scheduler | Those components are not scrapeable in kind | Part 9.1, disable them |
| The production approval stage fails after 1 hour | Nobody merged the PR in time | Merge it later. `recovery.yml` picks up the merge and verifies production |
| Two release PRs for one release | Rare, after a retry | The branch name is deterministic (`release/<env>-<id16>`), so the code refreshes the same PR |

### 10.5 Daily operations

- **Ship a change:** open a PR in the app repo, merge, then watch *Commerce CI/CD* in `platform-gitops` until the production PR appears. Review that PR for the release id and the source commits listed in its body, and merge.
- **Change a chart or environment value:** a PR to `platform-gitops` touching `charts/` or `environments/*/runtime.yaml`. The ruleset requires the platform team for these. Argo applies it on merge.
- **Rotate the GHCR pull token** before it expires (Part 5.7) and the App private keys if they leak. Generate a new key in the App settings, update the secret, delete the old key.
- **Upgrade platform-ci:** merge the change, add the new SHA to `policy/builders.json`, then open PRs in the three app repos that bump the pin. Remove the old SHA later.
- **Pause deployment:** set `DELIVERY_ENABLED=false` in `platform-gitops`. Builds still run, but the delivery graph becomes inert.

## Appendix: master checklist, simplifications and adapting to a real cloud

### A. The whole build as one ordered checklist

| # | Do this | Part | Done when |
| --- | --- | --- | --- |
| 1 | Create `platform-ci`, `platform-gitops`, `platform-infrastructure` and the app repos. Create both GitHub Apps. Set variables, secrets, environments, rulesets | 1 | An App-token smoke workflow succeeds |
| 2 | Add the Dockerfile contract to every app (`test`, `analysis`, `runtime`, uid 10001, health endpoints) | 2 | Local `docker build --target runtime` passes and the image is non-root |
| 3 | Write the reusable workflows and the integration harness in `platform-ci`. Note the SHA | 3 | `actionlint` clean |
| 4 | Add the thin `ci.yml` to each app repo, pinned to that SHA | 4 | PR checks go green, no publish yet |
| 5 | Create the kind cluster, Cilium, Argo CD, Rollouts CRDs, namespaces, secrets, scoped registration | 5 | Argo's key can create in `commerce-*` only |
| 6 | Write `commerce-service` and `commerce` charts | 6 | `helm lint`, `template`, `kubeconform` pass |
| 7 | Add environments, AppProject, ApplicationSet (not applied), notifications, webhook | 7 | Dry-run apply is accepted |
| 8 | Write `delivery.py`, `source_gate.py`, `builders.json` and the workflows | 8 | `delivery.py validate` passes. A bad release PR is rejected |
| 9 | Install monitoring, access units, tunnel, recovery timer | 9 | Dashboards open, webhook ping is green |
| 10 | Apply the ApplicationSet, set `DELIVERY_ENABLED`, seed four components, watch the first run | 10 | Production healthy through a reviewed PR |

If you must plan the work, a realistic split for one engineer is: parts 1 to 4 about three to five days, part 5 about two days, part 6 about three days, part 7 about two days, part 8 about one to two weeks (it is the hard part), parts 9 and 10 about three days. Treat these as rough guesses, not a commitment. They depend heavily on the apps being ready for the Dockerfile contract.

### B. Everything that is hard-coded in the reference

Search for each of these in your copy and replace them. Missing one gives the kind of failure listed in 10.4.

| What | Where it appears |
| --- | --- |
| Org name | `build.yml` `expected` table, `delivery.py` (`COMPONENTS` checks, `api()` paths, `open_pr`, image path), `source_gate.py` `REPOS`, `commerce.yml` guards, `release-verification` identity, the AppProject `sourceRepos`, the ApplicationSet `repoURL`, `argocd.json` webhook, `recovery_dispatcher.py` |
| Release App bot login and id | `delivery.py` (`validate_review_scope`, `open_pr` git identity, `current_recovery_event`), `recovery.yml` condition |
| Observer App bot login and id | `delivery.py` `current_recovery_event`, `recovery_dispatcher.py`, and the `NARX_DEPLOYMENT_BOT_LOGIN` variable |
| Production reviewer | `open_pr` (`--reviewer`), `policy/review-ruleset.json` team id |
| Attestation URI | `service.yml` and `delivery.py` `PREDICATE` |
| `platform-ci` SHAs | the app `ci.yml` files, `policy/builders.json`, `platform-gitops` `ci.yml` |
| Domain names | `runtime.yaml` origins, `access.json`, tunnel config, `argocd.json`, Argo CD external URLs |
| Port numbers | the chart `containerPort`s, `access.json`, Dockerfiles |

A useful safeguard: put these in **one** small module or file per repo (for example `policy/identity.json`) from the start, instead of repeating them like the reference does.

### C. Choices in the reference that you may want to do differently

These are honest observations from reading the code and are not defects in the reading. Each is a judgment call.

1. **Backends are single replicas, even in production.** Only the frontend has replicas, an HPA and a PDB. A pod restart on orders, catalogue or cart is downtime. Raise `replicaCount` and add PDBs once the apps are stateless enough.
2. **In-cluster Postgres and Redis on one node.** Fine for a lab. Use managed databases for anything real (see E below).
3. **The NetworkPolicy is namespace-flat.** Any pod in a namespace can reach the database. Split it per tier if you need real isolation.
4. **Two different `platform-ci` pins exist in the reference repos at the time of reading.** Pins drift unless you automate the bump with Dependabot or Renovate on the `uses:` line.
5. **The `port-forward` plus tunnel path is a single point of failure** and exposes admin tools. Use a real ingress and SSO.
6. **The release is always all four components.** It is simple and safe, but one failing service blocks the rest. If you want independent service releases, you would change the `bundle` model, which is a big redesign.
7. **Rollback does not undo data migrations.** Add a migration policy (expand and contract) to the app teams' rules.
8. **Some application-level issues noticed earlier in the code review** are not pipeline concerns, but belong on the backlog: stock is not released for abandoned checkouts, the cart is cleared only by the browser after payment, checkout locks the whole products table, and the global auth throttle can lock out users.

### D. What you can leave out to get to a working system faster

If the aim is a first working loop in a day or two, build this reduced version and add the rest later.

- Skip Sonar (remove the `quality` job and its evidence, and have `source_gate.py` stop requiring the `quality` gate).
- Skip the integration harness (keep unit tests and Trivy).
- Skip the business E2E job.
- Run **one** environment (dev), with a single-item ApplicationSet list and no Rollouts.
- Skip Slack, the monitoring stack, the tunnel and the recovery timer. Use `kubectl port-forward` by hand and poll Argo.
- **Do not skip:** digest pinning, cosign signing and verification, the `release.json` contract and validation, the observer status, the AppProject whitelist, and the path-scoped review rule. These are the parts that make it a platform rather than a script.

### E. Adapting this to a real cloud cluster (EKS, AKS or GKE)

The Git and Argo model carries over unchanged. Only the base layer changes.

| Layer | Kind lab | Real cluster |
| --- | --- | --- |
| Cluster and CNI | `kind` plus Cilium | Managed control plane. Enable NetworkPolicy support (VPC CNI network policy, Cilium or Calico) |
| Argo CD | In the same cluster, cluster registered by container DNS name | Either in-cluster (`https://kubernetes.default.svc`) or a management cluster that registers workload clusters. Keep the namespace-scoped registration pattern from Part 5.8 |
| Registry | GHCR with a pull secret | The cloud registry with node or workload identity. Then no pull token to rotate. Keep digests and cosign verification as they are (`verify_image` only needs the image path and issuer to change) |
| Data | In-cluster StatefulSets | Managed Postgres and Redis. Set `localData.enabled: false`, `externalDataCIDRs`, an HTTPS origin and `cookieSecure: true`. The chart already refuses unsafe combinations. Replace ElasticMQ with the cloud queue |
| Secrets | `kubectl create secret` by hand | External Secrets Operator or the cloud CSI driver. Add `ExternalSecret` to the AppProject whitelist |
| Access | port-forward and tunnel | Ingress controller or gateway, TLS, WAF, and SSO in front of Grafana and Argo |
| Argo Rollouts | Namespaced controller from the chart | Same. Or cluster-wide, installed by the platform team, and drop `rolloutsController` from the chart |
| Observability | 6-hour Prometheus retention | Managed Prometheus or remote write, with real retention |
| Recovery dispatcher | systemd timer on the host | A Kubernetes `CronJob` in the cluster, or an Argo CD notification webhook calling a small relay. The trust checks in `current_recovery_event` stay the same |
| Terraform | Not used. The reference keeps `bootstrap/` and `delivery/` modules as helpers | Use them (or your own) for the cluster, registry, OIDC roles and state bucket |

The parts that do **not** change are the important ones: the source CI, the signed-digest rule, `release.json` and its validation, the AppProject boundary, the observer status and the promotion graph.

### F. Glossary

| Term | Meaning here |
| --- | --- |
| Digest | The `sha256:` hash of an image. It names exact bytes, unlike a tag |
| Keyless signing | Cosign signs with a short-lived certificate tied to the GitHub workflow identity, so there is no key to manage |
| Attestation | A signed statement attached to an image (here: provenance and SBOM) |
| SBOM | The list of software in an image, as CycloneDX JSON |
| ApplicationSet | An Argo CD object that generates Applications from a template |
| AppProject | An Argo CD boundary: allowed repos, destinations and resource kinds |
| Sync wave | An ordering number. Argo applies lower waves first and waits for them to be healthy |
| PostSync hook | A Job that Argo runs after a sync. Its failure fails the sync |
| Blue-green Rollout | Argo Rollouts runs the new version beside the old one, tests it, then switches the Service |
| Observer status | The `narx/deploy-<env>` commit status written by Argo CD Notifications, used as proof of a healthy deployment |
| Release bundle | The four component digests plus metadata, stored as `release.json` and treated as one unit |
