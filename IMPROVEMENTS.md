# Suggested Feature Improvements

These are proposed enhancements to Kubescan that stay within the project's contribution constraints:
deterministic scanning, explicit internal models, unit tests for every new rule and collector
behavior, and no documentation claims before the code path exists.

Ranked by amount of code change required, smallest first.

---

## 1. Thread `now` into `EvaluateWithProfile` (~5 lines)

**Why**

`EvaluateWithProfile` currently calls `time.Now().UTC()` internally, meaning findings from the
same scan can have slightly different timestamps depending on when each rule runs. This breaks
determinism for callers that want reproducible output (CI baselines, diff tools, snapshot tests).
`EvaluateWithProfileAt` was added as a workaround but the default public path still has the
problem.

**What it takes**

- Change `EvaluateWithProfile(inventory, profile)` to accept a `now time.Time` parameter
- Remove the internal `time.Now()` call and pass `now` down to `makeFindingAt`
- Update the three call sites in `pkg/cli/` to pass `time.Now().UTC()`
- One test asserting all findings from a single call share the same timestamp

**Files touched:** `pkg/policy/evaluator.go`, `pkg/cli/scan.go`, `pkg/cli/pathscan.go`, `pkg/cli/vm.go`

---

## 2. KS059 - Namespace without ResourceQuota (~40 lines)

**Why**

A namespace with no `ResourceQuota` allows any workload to consume unbounded CPU and memory,
which can starve other tenants and cause node pressure. This is a common misconfiguration in
multi-tenant clusters and is detectable purely from the existing inventory model since
`ResourceQuota` absence is inferred from namespace data already collected.

**What it takes**

- Add a `ResourceQuotas []ResourceQuota` field to `Inventory` (or infer absence from namespace names)
- Alternatively, collect `ResourceQuota` objects via `client-go` `CoreV1().ResourceQuotas()`
- Add rule `KS059` in `pkg/policy/rules.go` that fires for any namespace containing workloads
  but no `ResourceQuota`
- Add unit test covering: namespace with quota (no finding), namespace without quota (finding),
  system namespaces excluded

**Files touched:** `pkg/policy/types.go`, `pkg/policy/rules.go`, `pkg/policy/profile.go`,
`pkg/k8s/collector.go`, `pkg/k8s/manifest.go`, `pkg/policy/rules_test.go`

---

## 3. KS057 - ServiceAccount `automountServiceAccountToken` at the SA object level (~50 lines)

**Why**

Currently `KS012` checks `automountServiceAccountToken` on the workload `PodSpec`. However, the
Kubernetes API resolves this field at the `ServiceAccount` object level first - if the SA sets
`automountServiceAccountToken: true`, a workload that omits the field will still mount a token
even if the intent was to disable it. Checking only the workload spec misses this case entirely.

**What it takes**

- Add a `ServiceAccount` struct to `pkg/policy/types.go` with `AutomountServiceAccountToken *bool`
- Add `ServiceAccounts []ServiceAccount` to `Inventory`
- Collect `ServiceAccount` objects in `pkg/k8s/collector.go` via `CoreV1().ServiceAccounts()`
- Add parsing support in `pkg/k8s/manifest.go`
- Add rule `KS057` that fires when a SA object explicitly sets `automountServiceAccountToken: true`
  and is referenced by at least one workload
- Add unit tests for: SA with explicit true (finding), SA with explicit false (no finding),
  SA with nil (no finding)

**Files touched:** `pkg/policy/types.go`, `pkg/policy/rules.go`, `pkg/policy/profile.go`,
`pkg/k8s/collector.go`, `pkg/k8s/manifest.go`, `pkg/policy/rules_test.go`

---

## 4. Init container misconfiguration coverage - KS056 (~80 lines)

**Why**

Kubernetes `initContainers` run before the main containers and share the same security context
model, yet the current collector only captures `spec.containers`. A privileged init container,
one running as root, or one with dangerous capabilities is just as dangerous as the same
misconfiguration in a regular container - and is currently invisible to all 50+ existing rules.

Adding `InitContainers` to the `Workload` model means every existing container rule
(`KS001`, `KS003`, `KS004`, `KS005`, `KS015`, `KS022`, `KS023`, etc.) automatically covers
init containers with zero rule changes.

**What it takes**

- Add `InitContainers []Container` to the `Workload` struct in `pkg/policy/types.go`
- Populate `InitContainers` in `workloadFromPodSpec` in `pkg/k8s/collector.go` by iterating
  `spec.initContainers` with the existing `containerFromCore` function
- Add the same iteration in `pkg/k8s/manifest.go` for manifest-based scanning
- Update all existing container rules to iterate `append(workload.Containers, workload.InitContainers...)`
  or extract a helper - a single one-line helper covers all rules
- Add unit tests: privileged init container triggers `KS001`, missing seccomp in init container
  triggers `KS023`, clean init container produces no extra findings

**Files touched:** `pkg/policy/types.go`, `pkg/k8s/collector.go`, `pkg/k8s/manifest.go`,
`pkg/policy/rules.go`, `pkg/policy/rules_test.go`

---

## 5. KS058 - Ingress without TLS (~120 lines)

**Why**

An `Ingress` resource without `spec.tls` routes HTTP traffic in plaintext, exposing credentials,
session tokens, and sensitive data to network interception. This is one of the most common
production misconfigurations in Kubernetes clusters that expose services externally, and it is
currently undetectable by Kubescan because `Ingress` resources are not collected.

Adding `Ingress` to the inventory also unlocks future rules such as wildcard host detection,
missing auth annotations, and cross-namespace backend references.

**What it takes**

- Add `Ingress` struct to `pkg/policy/types.go`:
  ```go
  type Ingress struct {
      Resource ResourceRef
      TLS      []IngressTLS
      Rules    []IngressRule
  }
  type IngressTLS struct {
      Hosts      []string
      SecretName string
  }
  type IngressRule struct {
      Host string
  }
  ```
- Add `Ingresses []Ingress` to `Inventory`
- Collect `Ingress` objects in `pkg/k8s/collector.go` via `NetworkingV1().Ingresses()`
- Add parsing support in `pkg/k8s/manifest.go`
- Add rule `KS058` in `pkg/policy/rules.go` that fires for any `Ingress` with no `spec.tls`
  block, or where a host defined in `spec.rules` has no matching TLS entry
- Add unit tests: ingress with full TLS (no finding), ingress with no TLS (finding), ingress
  with partial TLS coverage (finding for uncovered hosts)

**Files touched:** `pkg/policy/types.go`, `pkg/policy/rules.go`, `pkg/policy/profile.go`,
`pkg/k8s/collector.go`, `pkg/k8s/manifest.go`, `pkg/policy/rules_test.go`,
`api/v1alpha1/types.go` (if CRD coverage is desired)
