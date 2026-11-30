# Cluster-Specific Manifest Overrides for ManifestWorkReplicaSet

## Release Signoff Checklist

- [ ] Enhancement is `implementable`
- [ ] Design details are appropriately documented from clear requirements
- [ ] Test plan is defined
- [ ] Graduation criteria for dev preview, tech preview, GA
- [ ] User-facing documentation is created in [website](https://github.com/open-cluster-management-io/open-cluster-management-io.github.io/)

## Summary

`ManifestWorkReplicaSet` (MWRS) distributes one `manifestWorkTemplate` to every cluster
selected by its `placementRefs`. The payload is copied verbatim: only the `ManifestWork`'s
namespace, labels and annotations differ per cluster. Users who need a small per-cluster
difference — a `nodeSelector` value that matches the local node pool, a pod label that lets
a service mesh distinguish copies — have to abandon MWRS and maintain one `ManifestWork`
per cluster.

This proposal introduces a new namespaced resource, `ManifestOverridePolicy`, which selects
manifests by resource identity and clusters by `ManagedCluster` labels, and applies ordered
patches (JSON Patch, JSON Merge Patch, or strategic merge patch) to the matched manifests as
they are rendered for each cluster. An MWRS lists the policies that apply to it in a new
`spec.overridePolicies` field, so the MWRS spec states exactly what shapes its payload, and
only the listed policies are applied. A platform team can define an override once and have
many workloads reference it.

A companion cluster-scoped resource, `ResourceOverrideSchema`, supplies the list-merge metadata
(`x-kubernetes-list-type` and `x-kubernetes-list-map-keys`) that strategic merge patching needs
for custom resources. A CRD schema already carries this metadata, but the hub often does not
have the CRD, because the type is installed only on the managed clusters. The registered schema
fills that gap, and also overrides parts of a hub CRD schema when needed.

## Motivation

The request originates in [ocm#1175][ocm-1175] and was carried into
[enhancements#198][issue-198]. Two distinct needs appear in those threads, and separating
them explains the shape of this proposal.

**Values that are facts about a cluster.** The application node pool is tagged
`nodepool: apps-a` on `cluster-a` and `nodepool: apps-b` on `cluster-b`. A Deployment's
`nodeSelector` must match whichever one it lands on. This is true of every workload on that
cluster, not just this one. Region-scoped settings — a higher `priorityClassName` in
`region-a` — have the same shape. These are naturally expressed as "for clusters matching
this label, patch this field", which is what this proposal provides.

**Values derived from cluster identity.** Each cluster's copy of a Deployment needs a
distinguishing pod label so Envoy or Istio can route to the copies individually. Nothing
about `cluster-a` says the label should be any particular string, only that it must differ
from `cluster-b`'s. Expressing this with static patches means one override entry per cluster,
which does not survive fleet growth. This need is **out of scope here** and is deferred to a
separate templating enhancement (see [Non-Goals](#non-goals)); the API below is shaped so
that templated patch values can be added without a breaking change.

### Current Limitations

Verified against `open-cluster-management-io/api` and `open-cluster-management-io/ocm` at
`main`:

- `ManifestWorkReplicaSetSpec` (`work/v1alpha1/types_manifestworkreplicaset.go`) has three
  fields — `manifestWorkTemplate`, `placementRefs`, `cascadeDeletionPolicy`. There is no
  customization surface.
- Delivery is a literal struct copy: `Spec: mwrSet.Spec.ManifestWorkTemplate` in
  `manifestworkreplicaset_deploy_reconcile.go`.
- The MWRS controller watches `ManifestWorkReplicaSet`, `ManifestWork`, `Placement` and
  `PlacementDecision` (`manifestworkreplicaset_controller.go`). None of them carries cluster
  labels: `ClusterDecision` has just `clusterName`, `reason` and `score`. No `ManagedCluster`
  attribute is reachable from the controller today.

### Goals

- Let users keep one shared `manifestWorkTemplate` in MWRS and declare per-cluster
  differences separately.
- Select target clusters by `ManagedCluster` label, and target manifests by resource identity.
- Support JSON Patch (RFC 6902), JSON Merge Patch (RFC 7396) and Kubernetes strategic merge
  patch, including for custom resources.
- Make the applied result deterministic: the same inputs always produce the same rendered
  `ManifestWork`.
- Make override failures visible per cluster, and surface them to the MWRS rollout machinery
  rather than silently stalling.
- Make it possible to tell which policies were applied to a given `ManifestWork`.

### Non-Goals

- **Templating or CEL expressions in patch values.** Deferred to a separate enhancement
  covering both MWRS and `ManifestOverridePolicy`. The consensus on [#198][issue-198] is that
  it should use CEL with the full `ManagedCluster` object as context rather than fixed
  placeholders such as `{{CLUSTER_NAME}}`.
- **`forEach`-style iteration** over a list to generate repeated patches. Keeping `overrides`
  a list leaves syntactic room, but iteration source, variable scope and execution order are
  genuinely undecided; see [Open Questions](#open-questions).
- **Overriding anything outside the manifest payload.** `manifestConfigs`, `deleteOption` and
  the other `ManifestWorkSpec` fields are not patchable by this proposal.
- **Changing a manifest's identity.** A patch may not change `apiVersion`, `kind`, `name` or
  `namespace`; see [Identity invariant](#identity-invariant).
- **Selecting clusters by `Placement` or `ManagedClusterSet`.** Only a label selector in the
  first iteration; see [Alternatives](#alternatives).

## Proposal

### User Stories

#### Story 1: node pool differs per cluster

As a platform engineer, I distribute one Deployment to twenty clusters. Each cluster tags its
application node pool with a `nodepool` label on its `ManagedCluster`. I write one
`ManifestOverridePolicy` with one override per distinct node pool value. Each MWRS that lists
it gets the right `nodeSelector` on every cluster, without one copy of the Deployment per node
pool.

#### Story 2: more replicas in production

As an application owner, I want `replicas: 5` on clusters labelled `env: prod` and the
template's `replicas: 2` everywhere else, without maintaining two copies of the Deployment.

#### Story 3: a shared override reused by many workloads

As a platform engineer, I want every Deployment my team distributes to carry a compliance
label and run with `priorityClassName: eu-critical` on clusters in `region: eu`. I define
one policy that sets `metadata.labels.compliance` and patches
`spec.template.spec.priorityClassName`, and each Deployment's MWRS lists it by name.
I use a separate policy for CronJobs, whose pod spec is at
`spec.jobTemplate.spec.template.spec`: every patch in a policy applies to all manifests
matched by its resource selectors.

An earlier draft of this story also added a toleration. That part was removed because no
patch type can append to `tolerations` on every workload; see the known limitation under
[Patch application](#patch-application).

#### Story 4: different overrides for different workloads

As a batch platform owner, I run jobs whose priority depends on both the job and the cluster
(from [@everpeace on #202][pr-202-everpeace]):

| Job | `cluster-x` | `cluster-y` |
| --- | --- | --- |
| A | low (template) | low (template) |
| B | high | middle |
| C | middle | low (template) |

I write one policy per (priority, cluster) pair I need — `x-high`, `x-middle`, `y-middle` —
and each job's MWRS lists the ones it wants: B lists `x-high` and `y-middle`, C lists
`x-middle`, A lists none. Adding a new policy for job D changes nothing for A, B or C.

#### Story 5: patching a custom resource

As a platform engineer, I distribute a Knative `Service` and need to add one environment
variable to its container on clusters in `region: east`, leaving the image and the sidecar
container intact. I register a `ResourceOverrideSchema` for `serving.knative.dev/v1 Service`
once, and strategic merge patches on that type then merge the container list by name instead
of replacing it.

### API Design

#### ManifestOverridePolicy

Namespaced. Applies only to a `ManifestWorkReplicaSet` in the same namespace that lists it in
`spec.overridePolicies`.

```go
// ManifestOverridePolicy defines patches applied to manifests distributed by the
// ManifestWorkReplicaSets that reference it, for the clusters it selects.
//
// +genclient
// +kubebuilder:object:root=true
type ManifestOverridePolicy struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec ManifestOverridePolicySpec `json:"spec"`
}

// ManifestOverridePolicySpec selects manifests and clusters, and the patches to apply
// where both match.
type ManifestOverridePolicySpec struct {
    // ResourceSelectors selects the manifests this policy patches. A manifest is
    // selected if it matches any selector. Name and namespace accept "*" to match any
    // value, as elsewhere in ManifestWork. The namespace comes from the template;
    // a manifest with no namespace matches an empty namespace or "*".
    // +kubebuilder:validation:MinItems=1
    // +kubebuilder:validation:MaxItems=32
    ResourceSelectors []workv1.ResourceIdentifier `json:"resourceSelectors"`

    // Overrides are evaluated in list order. Every override whose ClusterSelector
    // matches the cluster contributes its patches, in order.
    // +kubebuilder:validation:MinItems=1
    // +kubebuilder:validation:MaxItems=32
    Overrides []Override `json:"overrides"`
}

// Override applies a list of patches on the clusters matched by ClusterSelector.
type Override struct {
    // ClusterSelector selects clusters by ManagedCluster labels. An omitted selector and
    // an empty one ({}) both match every cluster selected by the MWRS placements.
    // +optional
    ClusterSelector *metav1.LabelSelector `json:"clusterSelector,omitempty"`

    // Patches are applied in list order to each selected manifest.
    // +kubebuilder:validation:MinItems=1
    // +kubebuilder:validation:MaxItems=32
    Patches []Patch `json:"patches"`
}

// Patch is a single patch applied to a selected manifest.
type Patch struct {
    // Type is the patch format.
    Type PatchType `json:"type"`

    // Patch is the patch body, written as an object or array rather than a string so
    // it stays readable in the resource. The controller validates it against Type.
    //
    // It is apiextensionsv1.JSON rather than runtime.RawExtension because
    // controller-gen renders RawExtension as "type: object", and an RFC 6902 patch body
    // is a JSON array, so every JSONPatch would be rejected at admission.
    Patch apiextensionsv1.JSON `json:"patch"`
}

// PatchType is the format of a Patch body.
// +kubebuilder:validation:Enum=JSONPatch;JSONMergePatch;StrategicMergePatch
type PatchType string

const (
    // PatchTypeJSONPatch is an RFC 6902 JSON Patch.
    PatchTypeJSONPatch PatchType = "JSONPatch"
    // PatchTypeJSONMergePatch is an RFC 7396 JSON Merge Patch.
    PatchTypeJSONMergePatch PatchType = "JSONMergePatch"
    // PatchTypeStrategicMergePatch is a Kubernetes strategic merge patch.
    PatchTypeStrategicMergePatch PatchType = "StrategicMergePatch"
)

// ManifestOverridePolicyList is a list of ManifestOverridePolicy.
// +kubebuilder:object:root=true
type ManifestOverridePolicyList struct {
    metav1.TypeMeta `json:",inline"`
    metav1.ListMeta `json:"metadata,omitempty"`

    Items []ManifestOverridePolicy `json:"items"`
}
```

`ManifestOverridePolicy` has no status in alpha. A policy does not render on its own: it is
rendered once per MWRS and cluster, inside the reconcile of each MWRS that lists it, and each
of those reconciles sees only its own result. A per-policy condition written from there would
have many writers and would flip with reconcile order. The outcome is reported where it is
produced, on the MWRS (see [Observability](#observability)). Whether the policy should carry
an aggregate is [open question 10](#open-questions).

`clusterSelector` treats an omitted selector and `{}` alike. The implementation has to
special-case the omitted one, because `metav1.LabelSelectorAsSelector(nil)` returns a selector
that matches nothing.

#### ResourceOverrideSchema

Cluster-scoped and administrator-managed. Schema selection has to be unambiguous, so
uniqueness is defined explicitly rather than left to "one per type".

**The uniqueness key is `(spec.target.group, spec.target.resource, spec.version)`.** Two
objects sharing that triple conflict, whatever they are named.

`spec.kind` is deliberately *not* part of the key. Within one group/version a resource maps to
exactly one kind, so admitting `kind` into the key would permit two objects that disagree
about the kind for the same resource — precisely the ambiguity the rule exists to prevent. The
reverse mapping must be unique for the same reason: two objects mapping the same
`(group, version, kind)` to different resources also conflict.

Different versions of one resource are *not* a conflict. A type served at both `v1` and
`v1beta1` may legitimately carry different list metadata per version, and the manifest's
`apiVersion` selects which schema applies. Managed clusters can serve different definitions
of a resource. Their registrations are checked independently per version, including when
the kind differs. A group/resource selector matches either version.

`spec.target` has only `group` and `resource` — it names a type, not an instance. It is a
type of its own rather than `ResourceIdentifier`, because `ResourceIdentifier` requires a
`name` (`manifestConfigs` needs one) and a schema has none to give.

The Hub mapping is authoritative. Report `Conflicting` on registrations that disagree
with it or with another registration in either mapping direction, even when no MWRS
references the type. A conflicting registration cannot supply a fallback mapping. If
it claims the manifest's kind or resource, a custom-resource strategic merge fails
even when the Hub has a schema. JSON Patch and JSON Merge Patch can still use the
authoritative Hub mapping.

```go
// ResourceOverrideSchema supplies list-merge metadata for a resource type, so that
// strategic merge patches can merge lists instead of replacing them. It affects
// override rendering only: it does not modify any CRD or API server validation.
//
// +genclient
// +genclient:nonNamespaced
// +kubebuilder:object:root=true
// +kubebuilder:resource:scope=Cluster
// +kubebuilder:subresource:status
type ResourceOverrideSchema struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   ResourceOverrideSchemaSpec   `json:"spec"`
    Status ResourceOverrideSchemaStatus `json:"status,omitempty"`
}

// ResourceOverrideSchemaSpec names a resource type and describes how its lists merge.
type ResourceOverrideSchemaSpec struct {
    // Target is the resource type this schema describes, using the same group/resource
    // identity as ManifestOverridePolicy resourceSelectors.
    Target ResourceTypeIdentifier `json:"target"`

    // Kind is the manifest kind served for Target. With Version, it gives the hub the
    // kind-to-resource mapping for a type that is installed only on managed clusters,
    // where the hub has no RESTMapper entry.
    // +kubebuilder:validation:MinLength=1
    Kind string `json:"kind"`

    // Version is the served version this schema describes.
    // +kubebuilder:validation:MinLength=1
    Version string `json:"version"`

    // OpenAPIV3Schema describes strategic merge for a custom resource. This fragment
    // overlays the Hub CRD schema when present and supplies the full schema otherwise.
    // A registration used only to map a built-in type can supply type: object.
    OpenAPIV3Schema apiextensionsv1.JSON `json:"openAPIV3Schema"`
}

// ResourceTypeIdentifier names a resource type by group and resource.
type ResourceTypeIdentifier struct {
    // Group is the API group of the resource. Empty means the core group.
    // +optional
    Group string `json:"group,omitempty"`

    // Resource is the plural resource name, for example "services".
    // +kubebuilder:validation:MinLength=1
    Resource string `json:"resource"`
}

// ResourceOverrideSchemaStatus is the observed state of a ResourceOverrideSchema.
type ResourceOverrideSchemaStatus struct {
    // ObservedGeneration is the generation of the schema that Conditions describe.
    // +optional
    ObservedGeneration int64 `json:"observedGeneration,omitempty"`

    // Conditions describe the state of the schema. The known type is Conflicting.
    // +listType=map
    // +listMapKey=type
    // +optional
    Conditions []metav1.Condition `json:"conditions,omitempty"`
}

const (
    // ResourceOverrideSchemaConditionConflicting is True when this registration's
    // mapping conflicts with a Hub mapping or another registration. The message
    // identifies the conflict.
    ResourceOverrideSchemaConditionConflicting string = "Conflicting"
)

// ResourceOverrideSchemaList is a list of ResourceOverrideSchema.
// +kubebuilder:object:root=true
type ResourceOverrideSchemaList struct {
    metav1.TypeMeta `json:",inline"`
    metav1.ListMeta `json:"metadata,omitempty"`

    Items []ResourceOverrideSchema `json:"items"`
}
```

Making `ResourceOverrideSchema` carry the mapping resolves two things at once. It gives the
API a single resource-identification scheme, as @kahirokunn asked for on [#198][issue-198]
and as review feedback on [#155][pr-155] preferred. And it closes a hole that group/resource
selection would otherwise have: the hub cannot discover a type it does not have installed, so
without this the Knative example below could not be selected at all.

Example, declaring that a Knative `Service`'s containers and their environment variables
merge by `name`:

```yaml
apiVersion: work.open-cluster-management.io/v1alpha1
kind: ResourceOverrideSchema
metadata:
  name: knative-service
spec:
  target:
    group: serving.knative.dev
    resource: services
  kind: Service
  version: v1
  openAPIV3Schema:
    type: object
    properties:
      spec:
        type: object
        properties:
          template:
            type: object
            properties:
              spec:
                type: object
                properties:
                  containers:
                    type: array
                    x-kubernetes-list-type: map
                    x-kubernetes-list-map-keys: ["name"]
                    items:
                      type: object
                      properties:
                        name:
                          type: string
                        env:
                          type: array
                          x-kubernetes-list-type: map
                          x-kubernetes-list-map-keys: ["name"]
                          items:
                            type: object
                            properties:
                              name:
                                type: string
```

Knative is installed only on the managed clusters, so the hub has no `Service` schema to
inherit from and this document is the whole of the type information. It is written out in
full for that reason: every ancestor carries `type: object`, every map list declares its
`items` and the scalar property named by `x-kubernetes-list-map-keys`. A key that is named
but not declared cannot be honoured.

For example, an MWRS template can include a Knative `Service` with a container named
`app`. A policy targeting `serving.knative.dev/services` can use a strategic merge patch
for that container. This excerpt adds `TARGET=east` while preserving the container's
image and other entries. The name needs to be in the template because rendering runs
before admission in the managed cluster.

```yaml
type: StrategicMergePatch
patch:
  spec:
    template:
      spec:
        containers:
          - name: app
            env:
              - name: TARGET
                value: east
```

The markers are the structural ones, `x-kubernetes-list-type` and
`x-kubernetes-list-map-keys`, because those are what `structured-merge-diff` reads.

The [Kustomize custom OpenAPI schema example][kustomize-openapi] uses the older
`x-kubernetes-patch-strategy` and `x-kubernetes-patch-merge-key` markers that
`strategicpatch` reads. These markers leave a list without merge rules in
`structured-merge-diff`, which treats that list as atomic.

`ResourceOverrideSchema` therefore rejects the legacy markers at validation. The error
gives the structural equivalent where one exists:

| Legacy marker | Structural equivalent |
| --- | --- |
| `x-kubernetes-patch-strategy: merge` + `x-kubernetes-patch-merge-key: name` | `x-kubernetes-list-type: map` + `x-kubernetes-list-map-keys: ["name"]` |
| `x-kubernetes-patch-strategy: merge` on a scalar list, with no merge key | `x-kubernetes-list-type: set` |
| `x-kubernetes-patch-strategy: retainKeys` | No structural equivalent |

Accepting both forms and converting internally was considered and rejected: it puts two ways
of expressing one thing on a brand-new API, and commits us to keeping the conversion correct
forever, to save the author a one-line edit that the validation error spells out.

#### Effective schema

For a custom resource, use the structural schema of the established Hub CRD that maps
the manifest's version. A compatible registration can overlay merge markers.
Without a Hub CRD schema, use the registered schema on its own. A strategic merge patch
fails when neither source supplies a usable schema.

An overlay inherits omitted structure and recursively extends `properties`, `items`
and schema-valued `additionalProperties`. It can supply or change merge markers on
that structure. It cannot change an existing JSON type or replace a CRD's explicit
`additionalProperties` constraint. A list that stays a map inherits omitted keys.
Changing it to `atomic` or `set` drops inherited map keys. Validate the resulting markers
and scalar map keys against the combined structure and report an invalid path.

Convert the result with structured-merge-diff's preserve-unknown-fields behavior,
respecting explicit `additionalProperties` constraints. At paths without merge metadata,
the deduced type merges maps field by field and treats lists as atomic. To merge a
container list by name, for example, describe that list and its `name` field in the schema.

#### ManifestWorkReplicaSet references

An MWRS names the policies that apply to it. This is the only change to an existing API in
this proposal.

```go
// ManifestWorkReplicaSetSpec gains one optional field. Existing fields are unchanged.
type ManifestWorkReplicaSetSpec struct {
    // ... ManifestWorkTemplate, PlacementRefs and CascadeDeletionPolicy ...

    // OverridePolicies lists the ManifestOverridePolicy objects, in the same namespace,
    // applied to this ManifestWorkReplicaSet. Each policy sees the result of the
    // preceding entries. See Ordering.
    // +listType=atomic
    // +kubebuilder:validation:MaxItems=16
    // +optional
    OverridePolicies []LocalOverridePolicyReference `json:"overridePolicies,omitempty"`
}

// LocalOverridePolicyReference names a ManifestOverridePolicy in the same namespace.
type LocalOverridePolicyReference struct {
    // Name is the name of the ManifestOverridePolicy.
    // +kubebuilder:validation:MinLength=1
    Name string `json:"name"`
}
```

The policies applied to an MWRS are exactly the ones listed in `spec.overridePolicies`. Nothing
is added to the list, and nothing outside it is applied. The MWRS spec then shows every policy
that shapes its payload, following the Kubernetes object model. This follows @everpeace's
proposal on [#202][pr-202-everpeace], and @kahirokunn's decision as approver on
[#202][pr-202-kahirokunn-declarative] to keep the alpha API declarative.

The MWRS validating webhook rejects duplicate names on create and when an update changes
`spec.overridePolicies`. Updates that leave that list unchanged, including finalizer
removal, can proceed even if the stored list has duplicates. The controller also checks for
duplicates before rendering, including objects stored while that webhook was disabled.
A duplicate fails rendering with `DuplicateOverridePolicy` naming the repeated policy.
Server-side apply treats the ordered list as one atomic field, so a field manager that
changes another manager's order must take ownership of the list. References are validated
independently of policy existence so a GitOps tool can write the MWRS and its policies in
either order. Rendering requires all listed policies. The MWRS reports the first missing
policy in reference order as described under [Failure handling](#failure-handling).

Adding policies to an MWRS automatically (default policies), and making some policies
mandatory, are out of scope for alpha; see [open question 8](#open-questions).

### Example

```yaml
apiVersion: work.open-cluster-management.io/v1alpha1
kind: ManifestOverridePolicy
metadata:
  name: nodepool-per-cluster
  namespace: team-a
spec:
  resourceSelectors:
    - group: apps
      resource: deployments
      namespace: "*"
      name: "*"
  overrides:
    - clusterSelector:
        matchLabels:
          nodepool: apps-a
      patches:
        - type: JSONMergePatch
          patch:
            spec:
              template:
                spec:
                  nodeSelector:
                    nodepool: apps-a
    - clusterSelector:
        matchLabels:
          nodepool: apps-b
      patches:
        - type: JSONMergePatch
          patch:
            spec:
              template:
                spec:
                  nodeSelector:
                    nodepool: apps-b
```

The `ManifestWorkReplicaSet` lists the policy it uses:

```yaml
apiVersion: work.open-cluster-management.io/v1alpha1
kind: ManifestWorkReplicaSet
metadata:
  name: web-app
  namespace: team-a
spec:
  manifestWorkTemplate:
    workload:
      manifests:
        - apiVersion: apps/v1
          kind: Deployment
          metadata:
            name: web-app
            namespace: default
          spec:
            replicas: 2
            # ...
  placementRefs:
    - name: web-app-placement
  overridePolicies:
    - name: nodepool-per-cluster
```

On a cluster labelled `nodepool: apps-a` the Deployment gets `nodeSelector: {nodepool: apps-a}`,
on `nodepool: apps-b` it gets `apps-b`, and on any other cluster it is the plain template.

### Why explicit references

Three models were discussed on [#198][issue-198] and [#202][pr-202]:

1. **Implicit application with an opt-out.** Every policy in the namespace applies to every
   MWRS, unless the MWRS sets `overrideMode: Disabled`. This was an earlier draft of this
   proposal. @kahirokunn's point behind it was that "policies will inevitably be missed in
   enumeration".
2. **Explicit references with defaults.** The MWRS lists its policies, a mutating webhook adds
   policies marked `default: true` when the MWRS is created, and an MWRS can skip one with
   `disabled: true`. This was the draft after (1).
3. **Explicit references only.** The MWRS lists its policies and nothing else applies.

This proposal takes (3).

- (1) cannot express Story 4. An all-or-nothing switch cannot give a job some policies but
  not others. A deny list could, but then every new policy reaches every existing MWRS until
  each one is updated to deny it.
- (2) was dropped on review. @everpeace asked whether a default that MWRS can skip is really a
  default, and pointed out a race between changing `default` and creating an MWRS. It also
  meant the stored MWRS differs from what the user wrote, which shows up as drift in GitOps
  tools, and it needed a new mutating webhook that fails MWRS creation when unavailable.
  @kahirokunn agreed to keep alpha declarative.

What (3) gives up: an author can forget to list a platform policy, which was the concern
behind (1). Users who need policies added or enforced automatically can use existing
Kubernetes admission mechanisms or GitOps tooling for now, as @kahirokunn noted. OCM support
for it is open question 8.

### Implementation Details

#### Feature gate

`ManifestOverridePolicy` is a hub Work feature gate, off by default in alpha. Override
rendering requires both this gate and `ManifestWorkReplicaSet`, a non-empty policy list
and the `kube` Work driver. If both gates are enabled and an MWRS lists policies with
an unsupported driver, report `OverridesRendered=False` with reason
`UnsupportedWorkDriver` and skip Work changes for that MWRS. Finalization still runs
when the MWRS is deleted.

With the gate off, the controller uses the plain template and starts no override
informers. The MWRS webhook rejects a create or update that adds a policy reference.
Keeping, reordering or removing references is allowed, subject to duplicate validation.
The `ManifestOverridePolicy` and `ResourceOverrideSchema` webhooks validate their objects
whenever the APIs are served.

Removing the last policy reference or disabling the gate makes the plain template the
desired payload again. Clear `OverridesRendered` and restore existing Works in their
rollout order, clearing policy provenance as each Work returns to the plain template.

#### Render, compare and write

For each selected cluster, render a fresh copy of `spec.manifestWorkTemplate` using the
cluster labels, the ordered policies and the resource mappings and schemas available for
that reconcile. A patch can append to a list without accumulating entries across
reconciles because rendering always starts with the template. The renderer returns the
desired Work spec and, in order, the names of policies that ran at least one patch.

Use the same result for creation, drift detection and status. Compare the desired and live
specs after applying the Work API defaults and normalizing embedded object metadata as the
[API server does][crd-embedded-metadata]. Disregard generated timestamps as in the
[existing comparison][sdk-work-comparison]. Preserve explicit `null` outside object
metadata and preserve array order. For example, an omitted `updateStrategy.type` and the
default `Update` compare equal. If the spec and policy provenance match the desired values,
make no Work write. A spec match with an older agent observation still waits for the current
generation to be applied.

An unsuccessful render yields no desired payload. Keep the existing Work for the selected
cluster and report the policy and affected manifest or type, as available. Diagnostics may
include structural field paths and operation indices. Omit manifest values, patch bodies
and raw library errors from status and logs.

#### Ordering

1. Apply policies in `spec.overridePolicies` order. Each MWRS sets its own order, so two MWRS
   can apply the same policies in different orders.
2. Within a policy, `overrides` are evaluated in list order; an override contributes only if
   its `clusterSelector` matches the cluster.
3. Within an override, `patches` are applied in list order.

Later patches see the result of earlier ones. A later successful write to the same field
determines its value. If a patch fails, the cluster's render fails at that patch. Identical
inputs produce identical rendered bytes.

Policies have no `priority` field. An earlier draft had one, because policies then applied
implicitly and there was no list to take an order from. With explicit references the list is
that order, per @everpeace and @kahirokunn on [#202][pr-202-priority]. Adding or removing a
priority later would change the rendered result of existing MWRS, so this is decided before
alpha rather than after.

#### Resource selection

`resourceSelectors` reuses `ManifestWork`'s existing `ResourceIdentifier`
(group / resource / namespace / name), the same type `manifestConfigs` uses, with the same
`"*"` wildcard support for name and namespace. This keeps one resource-addressing concept in
the work API and lets the implementation reuse the matching that `manifestConfigs` already
has. That is `resourceMatch` in `pkg/work/helper`, which is unexported today and has to be
exported or moved.

The resolver maps each manifest's `apiVersion` and `kind` to its resource. It first uses
authoritative Hub mappings: the accepted plural and kind of an established Hub CRD for
its served versions, or the discovery-backed `RESTMapper` for other APIs. If the Hub
confirms that it has no mapping, use an unambiguous `kind`/`version`/`target` mapping
from a `ResourceOverrideSchema`. This is also how an administrator supplies a mapping
for a built-in API that the Hub does not serve. Failed discovery leaves the mapping
unknown, as described in [Controller wiring](#controller-wiring).

A manifest whose type cannot be resolved has no resource name to match against, but its
group is still known from its `apiVersion`. The rule uses that:

- If no selector names the manifest's group, the manifest cannot be a target and is left
  unpatched.
- If a selector does name its group, the controller cannot tell whether it was meant to
  match the manifest. Unknown discovery blocks the render until there is an authoritative
  observation. A confirmed missing or conflicting mapping fails the render and identifies
  the manifest's `apiVersion` and `kind`.

Only the selectors of policies that have an override matching the cluster are considered,
since the others contribute no patch there.

Selectors always match the original identity of each manifest in the template. A selector
compares the namespace as written: an omitted manifest namespace matches an empty
selector namespace or `*`, and does not match `default`. This also covers cluster-scoped
manifests. The renderer does not perform managed-cluster namespace defaulting.
A shared policy may select a type absent from a given template. Deleting the Knative
`ResourceOverrideSchema` fails the MWRS whose template holds a `serving.knative.dev` manifest,
and leaves alone the ones that list the same policy but ship only Deployments.

#### Patch application

- **JSONPatch** — RFC 6902, using `github.com/evanphx/json-patch/v5`. Parents of `add`
  targets and the targets of `remove` and `replace` must exist. Validate RFC 6901 pointers
  and interpret array indices against the result of the preceding operations. Reject
  negative indices and leading zeros on arrays. Support empty object keys and exact
  numeric equality for `test`; an absent value cannot satisfy a test for JSON `null`.
  Enforce these rules where the library's behavior differs. Charge each `copy` against a
  per-Patch-entry budget equal to the Work manifest size limit, shared across all selected
  manifests. Reject an over-budget copy before allocating its result.
- **JSONMergePatch** — RFC 7396. Merge objects recursively and delete object members marked
  `null`. Replace arrays in full, preserving any `null` within the replacement array. The
  renderer uses a JSON Merge Patch implementation that preserves those array contents.
- **StrategicMergePatch** — for built-in resources the merge keys come
  from the Go types in `client-go`'s scheme, extended with `apiextensions.k8s.io/v1`
  `CustomResourceDefinition`. The Go type supplies the merge keys even when a
  registration supplies the resource mapping.
  Custom resources use the [effective schema](#effective-schema). A GVK with neither a Go
  type in the renderer's scheme nor a usable custom resource schema fails with an error
  naming the GVK.

For custom resources the implementation uses typed conversion plus merge from
`sigs.k8s.io/structured-merge-diff`, which is already vendored in OCM, rather than
`strategicpatch`. This is the approach Kubernetes' own `MutatingAdmissionPolicy`
`ApplyConfiguration` takes. It is necessary because a raw CRD schema declares list semantics
with `x-kubernetes-list-type` and `x-kubernetes-list-map-keys`, which `strategicpatch` does
not read; handing it a CRD schema is not sufficient on its own. A composite
`x-kubernetes-list-map-keys` must be honoured in full and must never be silently reduced to
its first field.

**What the result is defined as.** The two engines do not agree everywhere, so this proposal
states what each one promises instead of claiming they are the same.

- For a built-in type, the renderer uses Kubernetes strategic merge with the Go types
  compiled into the Hub controller. A managed API server with the same patch metadata
  produces the same merge. The managed API server still validates the rendered object.
- For a custom resource, which the API server does not accept strategic merge patches for at
  all, the result is defined by the structural markers in the
  [effective schema](#effective-schema).

The same patch can therefore merge differently when a custom resource embeds a structure that
a built-in type also has. Examples:

| Field | Built-in (`strategicpatch`) | Custom resource (typed merge) |
| --- | --- | --- |
| `containers[].ports` | merged by `containerPort` | merged by `containerPort` and `protocol`, when the schema declares both |
| `Service` `spec.ports` | merged by `port` | merged by `port` and `protocol`, when the schema declares both |
| `topologySpreadConstraints` | merged by `topologyKey` | merged by `topologyKey` and `whenUnsatisfiable`, when the schema declares both |
| `nodeSelector` and other maps marked atomic | merged key by key | treated as one value |
| `metadata.finalizers` and `metadata.ownerReferences` | merged using the built-in metadata | atomic if the effective schema omits list merge metadata |
| Deletion-only patch under a missing keyed entry | can add the entry, retaining the deletion marker when appended to an existing list | leaves the entry absent |
| Deleting an item from a scalar list with `$deleteFromPrimitiveList` | supported for mergeable scalar lists | unsupported directive, including on a `set` list |

In the first three rows, a patch entry that shares the first key with an existing entry and
differs in the second overwrites that entry on a built-in, and is added next to it on a custom
resource. An author who needs one exact outcome on every type should use a JSON Patch.
Whether to run built-ins through the typed merge as well, which would remove the table,
is [open question 9](#open-questions).

**Replacing an atomic value.** A strategic merge patch fails with the field path if it
would replace an existing non-empty atomic value with a different value. For built-ins,
this covers lists that strategic merge cannot merge. For custom resources, it covers
lists marked atomic or without list merge metadata, and maps and structs marked
`x-kubernetes-map-type: atomic`. The renderer allows setting an absent or empty value,
keeping the same value, and supported explicit deletions. Compare decoded JSON values,
ignoring object key order and preserving array order. On built-ins, `$patch: replace`
can still replace a mergeable map or list. The atomic value check applies when that
directive would replace an existing non-empty atomic value.

Use `JSONMergePatch` to intentionally replace an entire array. For example, this entry
replaces the Deployment's `tolerations` with one entry:

```yaml
type: JSONMergePatch
patch:
  spec:
    template:
      spec:
        tolerations:
          - key: dedicated
            operator: Equal
            value: apps-a
            effect: NoSchedule
```

Use `JSONPatch` with `replace` to replace an existing map at a specific path. A policy can
list a strategic merge patch and a separate replacement patch in the order they should run.

**Known limitation: appending to an atomic list.** `tolerations` is an atomic list with no
merge key, on built-ins and custom resources alike. JSON Merge Patch sets the list as a
whole. A JSON Patch `add` to `/spec/template/spec/tolerations/-` appends, but fails when
the template has no `tolerations` field, because `add` does not create the parent. So
"append this entry, creating the list if needed" cannot be written as one patch that works on every workload,
which is what a shared policy needs. Alpha does not solve this. A template that declares
`tolerations: []` makes the `add` form work, at the cost of touching every template. Turning
on `EnsurePathExistsOnAdd` would also work, but it makes `add` succeed where RFC 6902 says it
fails, and strictness is the reason v5 was chosen. It is recorded here so that it is a known
gap, not a surprise.

**Deletion in strategic merge.** Both paths support `null` to delete an object field
and `$patch: delete` to remove a keyed list entry. Built-ins delegate to
`strategicpatch`. Custom resources require explicit deletion handling, because
`structured-merge-diff`'s `TypedValue.Merge` does not interpret these forms as removals.

On the custom-resource path, apply those deletions before merging the rest of the patch.
Use the full set of keys for a map-list entry. Deleting from a missing parent or entry
does not create it. If a patch also re-adds a deleted entry, the new entry does not
inherit the old fields. An explicit deletion under an atomic object removes just the
targeted member. Apply the atomic replacement check to any remaining writes under that object.
Preserve explicitly provided empty values when separating deletions from merge input.
Other strategic merge directives, including `$patch: replace`, fail with the directive
and path on the custom-resource path. Built-in patches follow native merge semantics,
including the missing-parent cases shown above.

**Saving a policy that contains `null`.** Policy creation, full object replacement (`PUT`)
and JSON Patch updates that replace the policy's patch body preserve explicit `null` values
in that body. For example, a `JSONMergePatch` body of `{"data":{"legacy":null}}` remains
unchanged through those writes, and rendering removes `data.legacy` from the target.
The API server's [JSON Merge Patch library][apiserver-json-merge-patch] can instead
[prune an added `null`][json-patch-v4-pruning] within the `overrides` array. A policy update
sent as JSON Merge Patch can therefore succeed while dropping the deletion from the policy.
This applies to client-side apply and `kubectl edit` when they send JSON Merge Patch for the
CRD. The [Work update](#observability) preserves the result of rendering a stored
policy, including any explicit `null` in the rendered manifest.

#### Validation

The policy webhook validates `clusterSelector`, the patch body for its declared type and
the existing 64 KiB body limit. JSON Patch bodies contain up to 256 operations with valid
pointers and required members. A present JSON `null` is a value. Merge patch bodies are
objects. The schema webhook validates the OpenAPI fragment and its declared merge markers.
Rules that need an inherited type or key property are checked against the
[effective schema](#effective-schema) at render time.

Admission bounds the number of references, selectors, overrides and patches in each
object. The [render budget](#render-limits) bounds their combined cost on a template.
For example, a valid 200-operation patch matched against two manifests consumes 400
operations of the cluster's render budget.

#### RBAC

The work hub controller's `ClusterRole` gains:

- `get`, `list`, `watch` on `manifestoverridepolicies` and `resourceoverrideschemas`
  (`work.open-cluster-management.io`);
- `update`, `patch` on `resourceoverrideschemas/status`, for the `Conflicting` condition;
- `get`, `list`, `watch` on `managedclusters` (`cluster.open-cluster-management.io`) and on
  `customresourcedefinitions` (`apiextensions.k8s.io`). The controller has neither today.

These permissions belong to the existing controller role. Administrators grant users read
or write access to namespaced policies through explicit RBAC. Policy access is excluded
from the standard `admin`, `edit` and `view` role aggregations. A user who can change a policy
can change the payload of every MWRS that lists it, including a MWRS they cannot edit directly.
MWRS authors choose policies whose writers they trust to modify their workloads.
`ResourceOverrideSchema` is cluster-scoped and managed by Hub administrators.

#### Identity invariant

After each Patch entry, compare `apiVersion`, `kind`, `metadata.name` and `metadata.namespace`
with the original manifest. A changed identifier fails the cluster's render at that entry.
The next policy therefore cannot see a manifest temporarily renamed to another target.

#### Controller wiring

Requeue an MWRS when a referenced policy changes, when a selected `ManagedCluster` is
added, removed or changes labels, or when a relevant resource mapping or schema changes.
Use the existing Placement-to-MWRS lookup and index policy references by name. For both
mapping and schema changes, use one index of policies by selector API group. For each
affected group, requeue MWRS that both reference a matching policy and contain a manifest
from that group. A mapping change for `Gadget` can affect an MWRS with a `Widget` selector
and a `Gadget` manifest in the same group. If an update moves between groups, check both
the old and new group. Requeue each matching MWRS once. If a render produces the same
desired Work, no write is needed. Recompute registration conflicts on mapping changes
and registration events, even when no MWRS uses a registration.

Use a shared Hub discovery snapshot for APIs outside established CRDs. For an affected
group/version, discovery can confirm a mapping, confirm its absence, or fail to observe it.
Use a registered mapping only after the Hub confirms absence. If discovery
fails, leave that group/version unknown until a successful refresh. Established CRDs
continue to provide their own mappings. After a CRD withdraws a mapping, wait for a fresh
observation before relying on discovery for that group/version.

Refresh the shared snapshot periodically to observe aggregated APIs, and requeue affected
registrations and MWRS when a mapping or its availability changes. If a selected manifest's
mapping is unknown, report the group/version and retry after refresh. A discovery failure
in another group/version does not block type resolution for this manifest.

#### Failure handling

A failed render leaves the selected cluster's existing Work as it is. It writes no new
Work for that cluster and cannot count it as updated. A missing listed policy fails
rendering for every selected cluster. Report the missing policy even when there are no
selected clusters. A missing `ManagedCluster` fails that cluster's render, since evaluating
its selectors against empty labels could remove a required override.

On `409 Conflict`, read the latest Work and compare again before retrying the update.
Report other API write rejections as apply errors and retry through the controller queue.
Rejected writes leave the existing Work in place.

#### Rollout

`All` writes each successful render. In `Progressive` and `ProgressivePerGroup`, use the
existing stage order and concurrency rules. The override path supplies render outcomes
through an opt-in SDK entry point. Plain-template MWRS and add-on callers keep using the
existing entry point.

- Count Works awaiting agent observation, still progressing or soaking before selecting
  new candidates, even if their next render fails or awaits discovery.
  Compare `Applied.observedGeneration` with `metadata.generation` to recognize an
  unobserved write. Report the Placement and cluster waiting for observation.
  Use the workload deadline once the current generation
  has been observed. Keep the SDK's existing [soak calculation][sdk-rollout-soak] from
  `Progressing.lastTransitionTime`, which can predate the current generation.
- Plan progressive spec writes from a current read of the MWRS's owned Works. The
  informer can still show the previous generation after a successful write. If that read
  fails, retry without creating or updating Work specs from the stale plan.
- At the point where the strategy would select a cluster, charge a failed render against
  that stage's `maxFailures` without using a concurrency slot. Count a cluster with both
  a render failure and a workload timeout once. A render failure adds no entry to
  `ClustersTimeOut`. A stage that exceeds its budget returns no new writes. Mandatory
  groups have zero failure budget. Breaching that budget returns `MaxFailureBreach`
  and blocks later groups even with empty candidate and workload timeout lists.
- If a selected candidate is waiting for discovery, pause further selection in that
  stage until the inputs change. Later stages wait as usual. Discovery pending neither
  consumes the failure budget nor starts a workload deadline. Report the blocked cluster
  and API group/version in `PlacementRolledOut`.

Keep the existing Placement assignment and cleanup behavior. A Work can be deleted when
its cluster is no longer selected or the owning Placement reference is removed, even if
another Placement will distribute to the same cluster. Finalization and duplicate cleanup
continue independently of rendering.

#### Render limits

Use the [Work webhook's manifest size limit and accounting][ocm-manifest-limit], with
its 500 KiB default. Check the whole Work after each patch and JSON Patch operation.
For one cluster, allow up to 256 executed operations and cumulative input of 16 times
the manifest limit. Charge each operation for the serialized manifest it patches and
the operation input. Reject operations that would exceed a count, input or copy budget
before applying them.

Validate the final result before rollout selection, including the API server's rules for
[embedded object metadata][crd-embedded-validation]. Reject unknown metadata fields and
invalid values such as a malformed label or an embedded `generateName`. Admission can
still reject a locally valid result, which the controller reports as an apply error.

#### Observability

The controller records the policies that ran at least one patch in the Work annotation
`work.open-cluster-management.io/override-policies`, in application order. For example,
`base,prod,prod-hotfix` lists three policies. Omit the key if none applied. A policy list
can change without changing the spec when a later policy writes the same fields, so
compare and repair the annotation independently of the spec.

When updating an existing Work on the override path, or restoring one that still carries
policy provenance, copy the live Work and use the Kubernetes API's `Update` operation.
Keep the `resourceVersion` from the read so the API server rejects stale writes. On the
copy, set the rendered spec and the `override-policies` annotation as needed. If only the
annotation differs, leave the spec as read. Other labels and annotations on the Work
object keep their live values. A spec update replaces any edits to embedded manifests,
including their labels and annotations, with the rendered values. `Update` preserves
explicit `null` values in the rendered manifests. Newly created Works still use the
existing MWRS ownership and Placement metadata.

The MWRS `OverridesRendered` condition summarizes selected clusters:

| Status | Reason | Meaning |
|---|---|---|
| `True` | `AsExpected` | All selected clusters rendered. |
| `False` | `UnsupportedWorkDriver` | The configured Work driver cannot render overrides. |
| `False` | `DuplicateOverridePolicy` | A policy name appears more than once. |
| `False` | `OverridePolicyNotFound` | A listed policy is missing. |
| `False` | `RenderFailed` | At least one cluster failed to render. |
| `Unknown` | `DiscoveryPending` | Discovery is pending for at least one cluster and no render failed. |

Report the affected clusters and reasons within the
[existing condition message bound][ocm-condition-message]. If both a render failure and
a discovery wait occur, `OverridesRendered` reports `RenderFailed` and `PlacementRolledOut`
still identifies the discovery wait when it blocks selection. Use `ManifestworkApplied`
with reason `NotAsExpected` for failures and `Processing` for discovery waits alone.
Preserve Placement verification and the existing status aggregation. For a selected
Work, a failed render or a mismatched spec cannot count toward rollout completion.
A current Work must still satisfy the rollout strategy for its observed generation.

#### Interaction with rollback and rollout plugins

In combination with [MWRS rollback][enh-229], revisions still identify templates. A
policy edit updates the Work using the same rollout path and does not create a revision.
An abort targets Works on the aborted revision, renders the stable template with current
policies, and writes the spec and stable revision identifier together. When that render
or write fails, keep the existing Work and report the failure. To undo a policy edit, change
the policy itself. A render failure never appears in `ClustersTimeOut`. Using render
failures as a separate abort trigger is [open question 11](#open-questions).

In combination with [MWRS rollout plugins][enh-231], `MutateManifestWork()` receives the
rendered Work before apply. Work identity and policy provenance remain controller-owned.
Validation and recognition of a previously applied plugin result belong to that
integration.

### Risks and Mitigation

- **`ManagedCluster` informer cost.** Memory grows with fleet size and label churn triggers
  re-render. Needs measurement at realistic fleet scale before this graduates. Mitigated by an
  informer `transform` and event filtering.
- **One policy edit changes many workloads.** A shared policy is listed by many MWRS, so
  editing it re-renders all of them. This is the point of sharing, but the blast radius is
  real. Mitigated by policies being namespaced, by provenance on each `ManifestWork`, and by
  MWRS rollout strategies applying to the change like any other.
- **Unconfirmed Hub discovery can pause rollout.** A pending stage waits for Hub discovery
  rather than applying a payload whose resource matches are unknown. The
  MWRS reports the unavailable API group version. Rollout can resume when the Hub
  confirms that version's resources or its absence.
- **An unobserved Work can hold a rollout slot.** A disconnected agent can keep a stage
  pending until it observes the Work's generation. The `PlacementRolledOut` message
  identifies the Placement and cluster awaiting observation.
- **A platform policy is not listed.** Policies apply only where they are listed, so an MWRS
  author can forget one. This is the cost of a declarative spec. Teams that need policies
  added or enforced automatically can use Kubernetes admission (for example a
  `MutatingAdmissionPolicy`) or their GitOps tooling until OCM support is decided in open
  question 8.
- **Replacement can remove existing fields.** Strategic merge rejects changes that would
  replace an existing non-empty atomic value. JSON Merge Patch replaces an array in full.
  A patch that sets `containers` must include every container that needs to stay.
- **One strategic merge patch, two results.** A custom resource that embeds a structure a
  built-in also has can merge it differently, because the two types go through different
  engines. Mitigated by defining what each engine promises, listing the known differences
  under [Patch application](#patch-application), and pinning each with a test. Removing the
  difference is open question 9.
- **Two overlapping customisation mechanisms.** If templating lands later, users will have
  patches and templates to choose between, with a permanent documentation cost. Keeping
  templating out of this proposal limits the combined surface for now, but the interaction
  must be designed when templating is proposed.
- **A new CRD is a permanent commitment.** Install, RBAC, bundle packaging downstream,
  upgrade handling, QE matrix and support burden. This is the main argument for the
  MWRS-embedded alternative below.
- **Divergence from the `ManagedCluster` as source of truth.** A fleet-wide value such as a
  node pool name is a fact about the cluster and is already recorded on the `ManagedCluster`.
  Restating the cluster-to-value mapping inside policies duplicates it, and the duplicate can
  go stale. Templating would remove this duplication; until then, label selectors group
  clusters so that the mapping is written per distinct value, not per cluster.

## Design Details

### Open Questions

1. ~~**Where do CRD schemas come from?**~~ **Resolved.** Reading a CRD schema requires the
   CRD on the hub, but a type such as Knative may only be installed on managed clusters.
   Options discussed on [#198][issue-198]:
   a. require a `ResourceOverrideSchema` and error otherwise — no new machinery, but the
      administrator must supply the schema;
   b. add discovery on the hub — only works for types installed on the hub;
   c. collect schemas from managed clusters and keep a content-hash-deduplicated cache on the
      hub, with small per-cluster references, as proposed by @kahirokunn. This handles clusters
      whose schemas genuinely differ for the same type, but requires an agent-to-hub schema
      reporting channel that does not exist in `work` today, plus a refresh and
      garbage-collection story. That is arguably its own enhancement.

   The [November 6 discussion][issue-198-schema-source] agreed on explicit registration
   in alpha and deferred automatic collection. Alpha requires registration for custom
   resources without a Hub CRD schema. When a Hub CRD schema is available, the proposal
   uses it for strategic merge directly. Option (c) gates beta graduation.

   The disagreement was about sequencing, not destination. @kahirokunn's objection was that
   manual registration is a poor first experience and does not handle clusters whose schemas
   genuinely differ for the same type, which is correct, and (c) remains the intended normal
   path. The counter-position was that (c) is a new hub/agent contract carrying its own skew,
   refresh and garbage-collection design, so making it a prerequisite couples this proposal's
   delivery to a second and larger one. Gating graduation keeps both true: no user meets
   manual registration as the permanent answer, and neither design blocks the other. See
   [Graduation Criteria](#graduation-criteria).

2. ~~**One identifier scheme or two?**~~ **Resolved.** Group/resource identity is used
   throughout — `resourceSelectors` as `ResourceIdentifier`, and
   `ResourceOverrideSchema.spec.target` as the same group and resource without a name — per
   @kahirokunn on [#198][issue-198] and review feedback on [#155][pr-155]. The objection
   that group/resource needs hub discovery for types the hub does not have installed is
   answered by `ResourceOverrideSchema` carrying `kind` and `version`, so registering a
   schema also registers the mapping. See [Resource selection](#resource-selection).

3. **How is `forEach` added later, if at all?** Keeping `overrides` a list leaves room, but
   the loop boundary determines variable scope and execution order. Given
   `forEach: [{region: [east, west]}]` with two patches appending `--start=$region` and
   `--end=$region`, an override-level loop yields
   `["--start=east", "--end=east", "--start=west", "--end=west"]` while a patch-level loop
   yields `["--start=east", "--start=west", "--end=east", "--end=west"]`. Also undecided:
   what may drive iteration (literal lists, `ManagedCluster` data, fields in the matched
   manifest), and whether a loop variable may be used in `clusterSelector` — which in turn
   decides whether expansion happens before or after cluster matching. Recorded here so the
   templating enhancement inherits the questions rather than rediscovering them.

4. ~~**Scope of the first implementation.**~~ **Resolved.** Built-in types and
   `ResourceOverrideSchema`-backed custom resources ship together in alpha, per the same
   [#198][issue-198] agreement. This follows from question 1: with (a) as the alpha answer
   there is no reason to hold custom resources back, and splitting them would have put one
   behaviour through two rounds of review. Delivery is still expected to be several PRs.

5. ~~**Implicit application versus explicit `overridePolicies` references.**~~
   **Resolved.** Explicit references only, per @everpeace and @kahirokunn on
   [#202][pr-202-kahirokunn-declarative]. Default policies and a per-entry `disabled` field
   were in an earlier draft and were removed. See
   [Why explicit references](#why-explicit-references).

6. **Should policies be namespaced or cluster-scoped?** The proposed alpha API is
   **namespaced**, as suggested on [#198][issue-198].
   - References resolve within the MWRS namespace. [RBAC](#rbac) controls who can see or
     edit the policies that shape its payload.
   - It matches `placementRefs`, which also name objects in the MWRS namespace.
   - The cost: a platform team wanting a fleet-wide override creates one policy per
     namespace. A cluster-scoped kind can be added later without changing this one, if field
     experience shows that cost matters.

7. ~~**How does `clusterSelector` combine with other targeting added later?**~~
   **Resolved.** Alpha selects clusters only by `clusterSelector`. If ClusterSet or Placement
   targeting is added to `Override` later, the conditions are combined with AND: a cluster
   must match every condition set on the same override, per @kahirokunn on
   [#202][pr-202-kahirokunn].

8. **Should OCM add policies to an MWRS automatically, or enforce them?** Out of scope for
   alpha, per @kahirokunn and @everpeace on [#202][pr-202-kahirokunn-declarative]. Two
   separate needs:
   - *Default policies*: added to new MWRS so authors don't have to remember them. An
     earlier draft did this with `default: true` and a mutating webhook, and it was dropped:
     a default that MWRS can skip is not really a default, changing `default` races with
     MWRS creation, and webhook-added entries show up as GitOps drift.
   - *Required policies*: applied whether or not the MWRS lists them, for compliance. This
     is enforcement rather than convenience, and needs its own design.

   Until then, Kubernetes admission or GitOps tooling can cover both. Since policies apply
   in list order, either design also has to say where an added policy goes in the list.

9. **One merge engine for built-ins and custom resources?** Alpha uses `strategicpatch` for
   built-in types and typed merge for custom resources, and
   [Patch application](#patch-application) lists where the two differ. Running built-ins
   through the typed merge too, with their schema read from the hub's OpenAPI, would make one
   patch mean one thing on every type. The costs: the hub's OpenAPI becomes an input that has
   to be fetched and refreshed, every strategic merge directive has to be reimplemented on
   the typed path, and a built-in would no longer merge the way `kubectl patch` merges it. To
   be decided before beta, with the divergence tests as evidence of how often it matters.

10. **Should a policy carry status?** An earlier draft gave `ManifestOverridePolicy` a
    `Rendered` condition summarising every render that used it. It was removed because nothing
    could write it correctly: renders happen inside per-MWRS reconciles, and an aggregate
    needs a single writer and per-cluster results stored in a structured form, which the MWRS
    condition message is not. If field experience shows that policy authors need "is my policy
    failing anywhere?" answered on the policy itself, that takes a per-policy reconcile and a
    stored result, designed together.

11. **Should a render failure trigger an automatic abort?** Render failures are separate
    from the workload failures used by [229][enh-229] and [231][enh-231] (see
    [Interaction with rollback and rollout plugins](#interaction-with-rollback-and-rollout-plugins)).
    Any future abort rule needs to link the failure to a cluster being moved to an active
    template revision and verify that the previous template renders with the current policies
    for the affected clusters. `MaxFailureBreach` alone does not establish either condition.
    The owners of 229 and 231 will decide this interaction in a separate design.

### Test Plan

**Renderer unit tests**

- Apply all three patch types, ordered policies and selectors, including wildcard,
  omitted and non-matching selectors. Reordering policies changes the winning value.
  Rendering the same template twice with a JSON Patch append produces the same payload.
- Test the [documented merge behavior](#patch-application), including `null`, `$patch: delete`,
  composite list keys, overlay precedence, unresolved kinds and conflicts in either mapping
  direction. Strategic merge rejects replacement of non-empty atomic values. Cover absent,
  empty and unchanged values and supported explicit deletions. Verify that `JSONMergePatch`
  replaces the `tolerations` list and JSON Patch `replace` replaces an existing atomic map.
  A type with no selector in its group is left alone.
- Check the JSON Patch edge cases and render limits. In particular, a missing member
  cannot match a test for `null`, and copies shared across manifests cannot exceed the
  budget or hide an oversized intermediate Work. Reject identity changes and invalid
  embedded metadata.

**Hub controller and API integration tests**

- **Inputs and writes.** Editing a policy, cluster label or relevant schema causes a new
  render. An MWRS applies only its listed policies. A second reconcile with the same
  desired Work performs no write, including after the API defaults the live spec. A
  provenance-only change leaves the Work spec and generation alone. Reconcile an edit to
  an embedded manifest back to the rendered spec, while retaining a label that another
  writer adds to the Work object during a write conflict. Explicit `null` in embedded
  manifests survives `Update`, a subsequent read, and the next reconcile.
- **Failures and cleanup.** A missing policy, missing cluster or invalid patch leaves
  the selected cluster's Work unchanged. An API write rejection reports an apply error
  separately. `All` updates other successful clusters. Removing a Placement reference
  and MWRS deletion still use the existing cleanup path. A later successful reconcile
  clears the failure.
- **Stage order.** Cover failure budgets of zero and one, mandatory groups in both
  progressive strategies, and failure of a cluster whose previous Work is still in
  flight. With a concurrency limit of one, a Work written but not yet observed by the
  agent occupies a slot even if the informer is stale. Selection resumes after the Work
  is observed and satisfies the configured rollout rules.
- **Discovery and schema changes.** A relevant CRD, `APIService` or registration mapping
  change requeues the affected MWRS. A schema-only change uses the same group lookup. If a
  registration changes groups, both groups are checked and each matching MWRS is queued
  once. An unchanged result produces no Work write. For a built-in API that the Hub does
  not serve, verify that a selected manifest needs an explicit mapping registration and
  that strategic merge still uses the Go type. A discovery failure for one group/version
  blocks fallback for that group/version and leaves unrelated mappings usable. A progressive
  stage reports the blocking cluster, waits without spending its failure budget and resumes
  after refresh. Cover a discovery wait and a render failure in the same reconcile.
- **API and gate.** Verify the admission bounds and duplicate policy rejection. Server-side
  apply can reorder the list as one field. Round-trip policy patches containing `null`
  through create, replace and patch. Disabling the gate or removing the last reference
  restores the plain payload in rollout order and clears provenance. An unsupported
  driver reports the condition and leaves existing Works alone.

**E2E**: Distribute different payloads to two managed clusters from one MWRS. Include a
custom resource that uses a registered schema.

**Scale**: Measure hub memory, reconcile time and the API read cost of progressive rolls
at realistic fleet size before graduation.

### Graduation Criteria

#### Alpha

- `ManifestOverridePolicy` served at `v1alpha1`, with rendering behind the
  `ManifestOverridePolicy` feature gate, off by default, on hubs using the `kube` Work driver
  (see [Feature gate](#feature-gate)).
- Renderer used by every MWRS site that copies the template; unit and integration tests above
  passing with this feature enabled by itself. Combined-feature tests apply to the
  corresponding integration.
- Per-cluster failure reporting, provenance, opt-in rollout handling and Work updates
  implemented.
- `ResourceOverrideSchema` and custom-resource strategic merge implemented, using Hub CRD
  schemas and explicitly registered schemas.

#### Beta

- Schema collection from managed clusters, with the content-hash-deduplicated hub cache of
  open question 1 option c, implemented and serving as the normal path. Explicit
  `ResourceOverrideSchema` registration remains available as an override.
- E2E coverage on a real multi-cluster setup.
- Scale measurements published for the `ManagedCluster` informer.
- Decisions on open questions 9 (one merge engine) and 10 (policy status).
- Feature gate on by default.

#### GA

- No API changes for one release.
- User-facing documentation on the OCM website.
- A decision on open question 8, based on field experience with explicit references.

### Upgrade / Downgrade Strategy

The feature starts off on upgrade. Enabling it affects only MWRS with explicit policy
references. Removing the last reference or disabling the gate restores the plain
template through the rollout strategy and can change workloads across the fleet. An older
controller can still restore the plain template, but it does not clear the provenance
annotation left by the newer controller.

A controller-only downgrade retains the references while the installed CRD still declares
`overridePolicies`. With an older CRD schema, reading through that schema can hide the
field without changing the [stored bytes][crd-storage-decoder]. A write under that schema
can drop the field, including a persisted status write. If the references survive, they
take effect again when the schema and controller serve the feature.

### Version Skew Strategy

Rendering happens entirely on the hub, and the agent receives an ordinary `ManifestWork`. An
`n-2` klusterlet that knows nothing about this feature is unaffected. Option (c) in open
question 1, which gates beta, will introduce a genuine hub/agent contract and will need its
own skew analysis.

Alpha supports the `kube` Work driver, including hosted mode. The
[MWRS builder][ocm-work-names] relies on the Kubernetes API to assign Work names. The
[CloudEvents driver][sdk-cloudevents-work-create] requires an explicit name, and the
[event-based Work proposal][enh-224] gives the source responsibility for message versions.
Supporting that driver needs its own Work identity and observation design.

Built-in strategic merge follows the Hub's compiled Kubernetes patch metadata. A managed
cluster may serve a field that the Hub's Go type does not know. If strategic merge needs
metadata for that field and cannot find it, rendering fails with the field path.
For a resource with a known mapping, JSON Patch and JSON Merge Patch remain available
because they work on JSON without those Go types.

## Implementation History

- 2026-10-07: [enhancements#198][issue-198] opened by @kahirokunn, from
  [ocm#1175][ocm-1175].
- 2026-10-13 to 2026-10-15: discussion converges on a separate override resource rather than
  fields on MWRS; @mikeshng rejects attaching overrides to `Placement` on the grounds that
  `Placement` must stay workload-agnostic.
- 2026-10-22 to 2026-10-23: implicit application, priority ordering, per-cluster failure
  isolation and provenance agreed; templating and `forEach` moved out of scope.
- 2026-10-30: renderer prototype opened as [ocm#1792][ocm-1792].
- 2026-11-02: atomic-list rejection agreed as the default; `ResourceOverrideSchema` and the
  cross-cluster schema cache proposed; this proposal opened.
- 2026-11-03: identifier question resolved on `ResourceIdentifier` throughout, with
  `ResourceOverrideSchema` carrying the kind/version mapping so the hub can resolve types it
  does not have installed. Patch body changed from `runtime.RawExtension` to
  `apiextensionsv1.JSON` so JSON Patch arrays pass CRD validation. Deletion-semantics
  divergence between `strategicpatch` and typed merge identified and specified away. A
  `ResourceOverrideSchema` watch added to the controller wiring.
- 2026-11-06: [explicit registration agreed for alpha][issue-198-schema-source], with
  automatic schema collection deferred.
- 2026-11-11: `ResourceOverrideSchema` uniqueness defined; structural list markers required;
  effective-schema resolution defined for types the hub does not have; `overrideMode` opt-out
  added.
- 2026-11-13 to 2026-11-16: @everpeace shows a per-workload case that an all-or-nothing
  opt-out cannot express; with @kahirokunn, the proposal moves to an explicit
  `spec.overridePolicies` list with `default: true` policies added at creation, replacing
  implicit application and `overrideMode`. @kahirokunn assigned as approver.
- 2026-11-20: hub `CustomResourceDefinition` watch added to the controller wiring, since hub
  CRDs drive both resource mapping and the effective schema. Open question 7 added.
- 2026-11-20: @kahirokunn confirms the separate policy resource and strategic merge in alpha,
  resolves open question 7 with AND, and suggests a per-entry `disabled` field in place of
  `defaultOverridePolicies: Add | Skip`, so an author can skip one default and keep the rest.
- 2026-11-23: status types defined for both new resources; the `OverridesRendered` MWRS
  condition and the `override-policies` ManifestWork annotation specified; the
  `ManifestOverridePolicy` feature gate named, with webhook and controller behaviour when it
  is off; a proposed answer recorded for open question 6.
- 2026-11-25: @everpeace asks whether a default that MWRS can skip is really a default;
  @kahirokunn agrees and decides to keep alpha declarative. `default`, `disabled` and the
  mutating webhook are removed; MWRS apply exactly the policies they list. Default and
  required policies become open question 8.
- 2026-11-26: review against `api`, `ocm` and `sdk-go` at `main`.
  - Statements about current code corrected: the controller's informers, the gate-off
    webhook, `resourceMatch`, and what `ManifestWorkEqual` compares. The `override-policies`
    annotation is compared exactly.
  - An earlier draft reported a render failure to the rollout as `TimeOut`.
    A missing policy and a missing `ManagedCluster` used the same
    path.
  - `ResourceOverrideSchema.spec.target` gets a group/resource-only type. The `atomicLists`
    field becomes `atomicValues` and covers atomic maps and structs. The unresolvable-type
    rule is restated from the manifest's group.
  - Known differences between the two merge engines, the `tolerations` limitation and the
    loss of `null` on merge-patch updates are documented. Story 3 no longer adds a toleration.
  - The policy `Rendered` condition is removed (open question 10). The hub CRD trigger moves
    to the `Established` condition. Interaction with rollback and rollout plugins added.
  - A rendered work over the manifest size limit is a render failure. The policy webhook
    checks, `MaxItems` bounds and RBAC are defined. Whether a render failure triggers an
    abort becomes open question 11.
- 2026-11-27: `priority` removed, per @everpeace and @kahirokunn. Policies apply in the order
  `spec.overridePolicies` lists them.
- 2026-11-30: specified Work updates, bounded patch execution, and discovery
  handling. The opt-in rollout path accounts for render failures separately from
  workload timeouts.
- 2026-12-01: switched existing Work writes on the override path to Kubernetes `Update`,
  removed `atomicValues`, and used the same group lookup for mapping and schema changes.

## Drawbacks

The strongest argument against this proposal is cost against benefit. It adds two CRDs, a
second cluster-selection mechanism alongside `Placement`, and a `ManagedCluster` informer in
the work hub — and it still does not solve the per-copy-uniqueness need that started
[ocm#1175][ocm-1175], which needs the templating enhancement. A reviewer could reasonably
hold that the narrower MWRS-embedded alternative below delivers most of the value for a
fraction of the permanent surface, and that users who need more should use a GitOps tool.

The counter-argument is that overrides are genuinely shared across workloads — the point
@everpeace raised — and that a field inside MWRS cannot express sharing without being
restated in every MWRS. A separate resource that each MWRS references by name gives sharing
while keeping each MWRS's spec complete.

## Alternatives

### Overrides embedded in MWRS, keyed by clusterSet or placement

This is the direction of [#155][pr-155] and of review feedback on it, which suggested an
extensible `overrides` field with an `overrideStrategy` selecting between `clustersets` and
`placements`:

```yaml
overrides:
  overrideStrategy: placements
  placements:
    - name: aws-placement
      patch: ...
    - name: gke-placement
      patch: ...
```

*For:* near-zero cost — the reconciler already iterates `placementRefs` and holds the
`Placement` per iteration. No new CRD, no second selection mechanism, no new informer if
keyed by placement. Fields on an API that is still `v1alpha1`.

*Against:* overrides cannot be shared across `ManifestWorkReplicaSet`s; the same patch has
to be copied into each one.

This alternative was not chosen because of the sharing argument, even though it is materially
cheaper. @kahirokunn, as approver, confirmed the separate resource on
[#202][pr-202-kahirokunn].

### Implicit application with an `overrideMode` opt-out

The earlier draft of this proposal: every policy in the namespace applies to every MWRS,
and `overrideMode: Disabled` on an MWRS turns all of them off. Rejected because
all-or-nothing cannot express Story 4, and a per-policy deny list to fix that would make every
new policy reach every existing MWRS until each one denies it. It also hides from the MWRS
spec which policies apply to it.

### Overrides referenced from Placement

@everpeace's original sketch added an `overridePolicies` list to `Placement`, with MWRS
continuing to reference only the `Placement`. Rejected because `Placement` is used for things
other than workload distribution — selecting clusters to audit or observe, for example — and
coupling it to workload concerns narrows it.

### Templating instead of patches

Make patch values reference cluster data: `{{CLUSTER_NAME}}`, or CEL over the `ManagedCluster`
object. This addresses both needs in the motivation and removes the need to enumerate
clusters or distinct values anywhere, which is the property that fails at fleet scale. OCM has
precedent: `pkg/addon/templateagent` substitutes `{{CLUSTER_NAME}}` with `fasttemplate`, and
the policy framework offers Go templating with `lookup` and `fromClusterClaim`.

Not an alternative so much as a complement, and the thread agreed to sequence it separately.
It is listed here because it weakens the case for sharing: much of what teams would want to
share is precisely a cluster-to-value mapping, and the architecturally correct home for that
is the `ManagedCluster` object rather than a list that restates it.

### Do nothing; direct users to GitOps

`ApplicationSet` over `PlacementDecision`s already solves per-cluster customisation for users
on Argo CD. Zero cost, and it genuinely serves a large population. It does not help anyone
using MWRS directly, which is the population MWRS exists for — more relevant now that the MWRS
feature gate is enabled by default.

## References

- [enhancements#198 — Feature request: Support cluster-specific resource overrides][issue-198]
- [enhancements#155 — Add proposal for cluster set level override in MWRS][pr-155]
- [ocm#1175 — the originating request][ocm-1175]
- [ocm#1792 — renderer prototype][ocm-1792]
- [Support Rollback for ManifestWorkReplicaSet][enh-229]
- [ManifestWorkReplicaSet Rollout Plugin][enh-231]
- [Karmada OverridePolicy](https://karmada.io/docs/userguide/scheduling/override-policy/)
- [Kustomize custom OpenAPI schema][kustomize-openapi]

[issue-198]: https://github.com/open-cluster-management-io/enhancements/issues/198
[issue-198-schema-source]: https://github.com/open-cluster-management-io/enhancements/issues/198#issuecomment-6686426405
[pr-202]: https://github.com/open-cluster-management-io/enhancements/pull/202
[pr-202-everpeace]: https://github.com/open-cluster-management-io/enhancements/pull/202#issuecomment-6863619311
[pr-202-kahirokunn]: https://github.com/open-cluster-management-io/enhancements/pull/202#issuecomment-7042250849
[pr-202-kahirokunn-declarative]: https://github.com/open-cluster-management-io/enhancements/pull/202#issuecomment-7165932619
[pr-202-priority]: https://github.com/open-cluster-management-io/enhancements/pull/202#discussion_r4697379043
[pr-155]: https://github.com/open-cluster-management-io/enhancements/pull/155
[ocm-1175]: https://github.com/open-cluster-management-io/ocm/issues/1175
[ocm-1792]: https://github.com/open-cluster-management-io/ocm/pull/1792
[enh-224]: ../224-event-based-manifestwork/README.md
[enh-229]: ../229-manifestworkreplicaset-rollback/README.md
[enh-231]: ../231-manifestworkreplicaset-rollout-plugin/README.md
[ocm-manifest-limit]: https://github.com/open-cluster-management-io/ocm/blob/0375f8745966ad0030d83dbd3e24226e621ad1f4/pkg/work/webhook/common/validator.go#L19-L60
[ocm-work-names]: https://github.com/open-cluster-management-io/ocm/blob/0375f8745966ad0030d83dbd3e24226e621ad1f4/pkg/work/hub/controllers/manifestworkreplicasetcontroller/manifestworkreplicaset_deploy_reconcile.go#L529-L543
[ocm-condition-message]: https://github.com/open-cluster-management-io/ocm/blob/0375f8745966ad0030d83dbd3e24226e621ad1f4/pkg/work/hub/controllers/manifestworkreplicasetcontroller/manifestworkreplicaset_deploy_reconcile.go#L458-L485
[apiserver-json-merge-patch]: https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/apiserver/pkg/endpoints/handlers/patch.go#L415-L428
[json-patch-v4-pruning]: https://github.com/evanphx/json-patch/blob/v4.13.0/merge.go#L9-L86
[crd-storage-decoder]: https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#L1275-L1309
[crd-embedded-metadata]: https://github.com/kubernetes/apiextensions-apiserver/blob/v0.36.0/pkg/apiserver/schema/objectmeta/coerce.go#L54-L89
[crd-embedded-validation]: https://github.com/kubernetes/apiextensions-apiserver/blob/v0.36.0/pkg/apiserver/schema/objectmeta/validation.go#L78-L115
[sdk-rollout-soak]: https://github.com/open-cluster-management-io/sdk-go/blob/67d049d71d46b01eaf51332ae365378a0a88a42b/pkg/apis/cluster/v1alpha1/rollout.go#L470-L483
[sdk-work-comparison]: https://github.com/open-cluster-management-io/ocm/blob/0375f8745966ad0030d83dbd3e24226e621ad1f4/vendor/open-cluster-management.io/sdk-go/pkg/apis/work/v1/applier/workapplier.go#L142-L185
[sdk-cloudevents-work-create]: https://github.com/open-cluster-management-io/sdk-go/blob/v1.4.0/pkg/cloudevents/clients/work/source/client/manifestwork.go#L89-L128
[kustomize-openapi]: https://github.com/kubernetes-sigs/kustomize/blob/fd486c1f231f4b51ee67dc9d15e54311f9c5f3a3/examples/customOpenAPIschema.md
