# Service Catalog

**Role:** The Pattern (Blueprints)  
**Artifact:** OCI Helm blueprint charts published to GHCR  
**Consumers:** `../global-argocd` (directly) and `../fleet` (indirectly)

This repository defines the reusable deployment patterns that ArgoCD consumes.
It does not deploy workloads itself. Instead, it publishes blueprint Helm charts
that render ArgoCD `Application` objects.

Canonical cross-repo contract lives in
`../governance/docs/decisions/DR-009-gitops-runtime-ownership-contract.md`.

## Identity And Responsibility Breakdown

`catalog` is the pattern layer between runtime state and workload artifacts.

| Repo | Identity | Primary responsibility |
| ---- | -------- | ---------------------- |
| `fleet` | Runtime state | Decide which workloads exist, where they run, and which versions/overrides are live |
| `catalog` | Pattern | Compile Fleet values into ArgoCD child `Application` objects |
| `global-argocd` | Control plane | Sync the root app that consumes Fleet plus Catalog |
| `stack` | Workload artifact | Publish the `jetscale` chart and shared workload values |
| `observability` | Platform artifact | Publish the optional cluster-wide telemetry chart and the `ops-dashboard` chart |

That means Catalog should change only when the reusable render contract changes.
If the goal is just to promote a workload version or tweak one runtime, edit
`fleet` instead.

## What These Artifacts Are

Each chart in `catalog` is a blueprint:

- it describes how a class of cluster should deploy workloads
- it renders ArgoCD `Application` manifests rather than application pods directly
- it keeps cloud/platform concerns in one place
- it leaves live instance state to `../fleet`

Current charts:

- `charts/blueprint-aws-standard/`: AWS EKS blueprint used by the MVP
- `charts/blueprint-azure-standard/`: Azure AKS scaffold for future parity

## How The Layers Fit

```text
iac
  └─ creates runtime clusters + publishes registration metadata
       │
       ▼
global-argocd
  └─ registers runtime clusters + syncs one root app per Fleet path
       │
       ▼
fleet
  └─ provides cluster-specific values.yaml
       │
       ▼
catalog (this repo)
  └─ publishes blueprint OCI charts to GHCR
       │
       ▼
stack / observability
  └─ publish deployable workload OCI charts
       │
       ▼
runtime cluster
  └─ runs one or more stack apps, optional shared observability, and an
     optional ops-dashboard platform app
```

For the current AWS shape:

1. `../iac` creates the runtime cluster and publishes non-sensitive registration
   metadata
2. `global-argocd` registers that runtime cluster and creates one root
   `Application` for its Fleet path
3. that root app uses `../fleet/clusters/<runtime-id>/values.yaml`
4. it renders `blueprint-aws-standard` from `oci://ghcr.io/jetscale-ai/catalog`
5. `blueprint-aws-standard` then renders:
   - one child ArgoCD app per `stackApps[]` entry
   - zero or one shared `observability-core` child app for the cluster
   - zero or one `ops-dashboard` platform child app when Fleet sets
     `enabled.opsDashboard` and `versions.opsDashboard`
6. those child apps pull the actual workload charts from `../stack` and
   `../observability` (`observability-core` and `ops-dashboard`)

The identity split is:

- runtime ID: `<provider>-<env>-<client>` such as `aws-prod-jetscale`
- physical cluster name: `cluster.name` from `../iac`, such as `jetscale-prod`
- root app name: `root-<runtime.id>`
- child app name: `<runtime.id>-<workload>`

So this repo is the pattern bridge between control-plane bootstrap and workload
deployment.

## Why Catalog Exists

The workload chart in `../stack` should remain as cloud-agnostic as possible,
but the platform envelope is still cloud-specific:

- AWS uses ALB annotations, ACM, IRSA, and AWS Secrets Manager wiring
- Azure will use AKS-specific ingress, identity, and secret-store contracts
- GCP will have its own platform envelope later

`catalog` isolates that difference without forking the app itself.

## Release Model

This repo is released as OCI Helm charts to GHCR.

- current OCI base: `oci://ghcr.io/jetscale-ai/catalog`
- current active chart: `blueprint-aws-standard`
- versioning is repo-wide semantic versioning via `go-semantic-release`
- AWS is implemented first
- Azure will join the same repo version stream later

That means future releases should aim for:

- one repo semantic version such as `0.2.0`
- `blueprint-aws-standard:0.2.0`
- `blueprint-azure-standard:0.2.0`

even if only AWS is active today.

## Developer Workflow

Catalog does not own live version pins for workloads.

- blueprint chart versions are published from this repo
- workload chart versions are injected into blueprint values by `../fleet`
- cluster-specific values belong in `../fleet`
- the reusable contract is `1..n` stack apps, optional cluster-wide
  observability, and an optional `ops-dashboard` platform app

`ops-dashboard` runs only on the Intranet EKS cluster's runtime, never on
`aws-prod-jetscale`
([DR-115](https://github.com/Jetscale-ai/Governance/blob/main/docs/decisions/DR-115-INFRA-ops-dashboard-placement-and-access.md)
Rules 1, 8 and 9). That cluster needs its Fleet path and `global-argocd` root
app before the dashboard syncs there. Fleet enables `ops-dashboard` with:

- `enabled.opsDashboard: true`
- `versions.opsDashboard`: released `ops-dashboard` chart version
- `opsDashboard.releaseName` and `opsDashboard.createNamespace`;
  `opsDashboard.namespace` stays `ops-dashboard`, the namespace the IRSA trust
  is bound to (Rule 6)
- optional `opsDashboard.valueFiles` (paths inside the OCI chart, for example
  `values-aws.yaml`)
- optional `opsDashboard.values` for non-secret settings: the IRSA role ARN,
  the cookie-secret container and region, and the Intranet ACM certificate ARN

Catalog owns the chart source (`repositories.opsDashboard.repoURL` =
`ghcr.io/jetscale-ai/charts`, chart `ops-dashboard`). The child Application
name is `<runtime.id>-ops-dashboard`. Both the enable flag and a non-empty
version are required; otherwise the blueprint renders no ops-dashboard
Application. The render fails for `runtime.id: aws-prod-jetscale` or another
namespace. `global-argocd` consumes that behavior only after it pins a
released Catalog chart that contains this template.

When Fleet provides inline overrides, Catalog applies this value precedence:

1. `../stack` chart defaults
2. shared stack value files
3. app-specific stack value files
4. Fleet inline `stackApps[].values`

That precedence is the additive migration path: Fleet can take over live runtime
state without forcing an immediate rewrite of the existing stack overlays.

### Adding a new capability

1. Update the appropriate blueprint chart in `charts/`
2. Keep client-specific values out of this repo
3. Verify with `helm lint` and `helm template`
4. Merge via PR using conventional commits
5. Let GitHub Actions publish a new OCI chart version
6. Bump the consumed blueprint version in `../global-argocd` when ready

Change Catalog only when the render contract changes. If you only need to change
what is live in a cluster, edit Fleet instead.

## Repository Layout

```text
catalog/
├── charts/
│   ├── blueprint-aws-standard/    # AWS EKS blueprint chart
│   └── blueprint-azure-standard/  # Azure AKS blueprint chart
├── .release.yml                   # go-semantic-release config
└── .github/workflows/
    ├── ci.yaml                    # lint + render checks
    └── release.yaml               # OCI publish workflow
```
