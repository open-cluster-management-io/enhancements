Spread Policy across Failure-domains in Placement APIs
---

## Summary
This document proposes relevant API and code changes to apply for the OCM project [Topology-aware scheduling in cloud-native multi-cluster/multi-cloud environments](https://summer-ospp.ac.cn/#/org/prodetail/221390086) in OSPP 2022.
This work is based on [previous community discussions](https://github.com/open-cluster-management-io/community/issues/49#issuecomment-857743027) on spread policy with several modifications.

## Status update (2026)

The API in this proposal was merged in October 2022 ([api#181](https://github.com/open-cluster-management-io/api/pull/181)) and is served in `cluster.open-cluster-management.io/v1beta1`.
The scheduler code was never merged.
Today the API server accepts `spec.spreadPolicy`, and the placement scheduler ignores it: clusters are sorted by score, then by name, and the first `numberOfClusters` are kept.
The `builtIn: Spread` prioritizer listed in the API doc is rejected by the scheduler as misconfigured.
See [ocm#1853](https://github.com/open-cluster-management-io/ocm/issues/1853) for a kind reproduction.

This update:

1. Splits the work into phases. Alpha covers one topology key, behind a feature gate that is off by default. Joint spread across several keys (the original design below) moves to Beta.
2. Describes the Alpha design against the current scheduler.
3. Answers edge cases the 2022 design left open.
4. Adds a test plan, upgrade notes and graduation criteria.

No API changes are proposed. The served API stays as it is.

## Background
Modern cloud providers typically provide K8s clusters in different datacenters and cities.
Besides, as a user, a company may want to use clusters from different providers plus some self-hosted clusters.
Here, three failure domains appeared (i.e., zone, region, and provider).
To achieve fault-tolerance and better resource utilization, it is natural that users want to distribute workloads among these failure domains using a spread policy.

K8s itself supports spread policy (by [PodTopologySpread](https://web.archive.org/web/20200507113854/https://kubernetes.io/blog/2020/05/introducing-podtopologyspread/)).
The support on other multicluster management systems [like Karmada](https://github.com/karmada-io/karmada/pull/1646) is on the way. Hence, it seems necessary for OCM to support a spread policy.

## Motivation
In this section, some use cases will be presented to motivate potential features we need for spread policy.
Generally, by using the spread policy, we want to spread the workload across different failure domains.

Through this document, the following failure domain topology is used for example.

<table align="center">
<thead>
  <tr>
    <th>Provider</th>
    <th>Region</th>
    <th>Zone</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">aws</td>
    <td rowspan="2">us-east</td>
    <td>us-east-1a</td>
  </tr>
  <tr>
    <td>us-east-1b</td>
  </tr>
  <tr>
    <td>us-west</td>
    <td>us-west-1a</td>
  </tr>
  <tr>
    <td>alibaba<br></td>
    <td>cn-hangzhou</td>
    <td>cn-hangzhou-e</td>
  </tr>
</tbody>
</table>

### Use Case 1: User-defined Topology of Failure Domains

Different companies may manage clusters with different topology structures of failure domains.
Hence, we use labels or claims to denote the failure domain where a ManagedCluster belongs.
The label key is named topology key.
Notably, all examples will be given with labels in this document.

**Example.** A company with only self-hosted clusters may only have “region” and “zone” labels for the clusters, while a company that also uses the public cloud has an extra “provider”.

### Use Case 2: Even Spread

The most intuitional way to spread the workload within a topology key is to break the workload into several identical parts and assign each failure domain the same number of parts.
In the model of OCM Placement, this means that we need to select the same numbers of clusters for use from the different failure domains within the same topology key.

**Example.** We have a backend service to deploy in the clusters located in the region us-east.
We want to spread the workload across the zones to achieve disaster tolerance, and we need four clusters in total.
The final placement decision should contain two from us-east-1a and other two from us-east-1b.

### Use Case 3: Max Skew

When the even spread is unsatisfiable to a certain degree, we may want the scheduler to generate a placement decision whose skew do not exceed the degree.

**Example.** We want a even spread across the zones in us-east (i.e., us-east-1a and us-east-1b) and four clusters in total.
If us-east-1a can provide three clusters and us-east-1b can only provide one cluster, then the even spread cannot be satisfied strictly.
Following K8s's PodTopologySpread, we define the skew of a topoloy to be selected_clusters_in_current_topology - **min** selected_clusters_in_a_topology.
For the above example, max skew is 3 - 1 = 2.

If we want the max skew to be 1, then the scheduling result may contain less clusters (like 2 clusters from us-east-1a and 1 cluster from us-east-1b) to ensure the max skew. 

### Use Case 4: Joint Spread

To express hierarchical topology structure, clusters are labeled with multiple topology keys (i.e., region, zone, etc.), we want them to work jointly to determine the spread decision.

**Example.** We want four clusters from aws to put our backend service.
Further, we want to spread the workload first across regions and then across zones.
Assuming all zones here can provide enough clusters.
Then, the scheduling result should contain one cluster from us-east-1a, one cluster from us-east-1b, and other two clusters from us-west-1a.

### Use Case 5: Spread with Ratio (Out of Scope)

Sometimes, we may need to spread the workload with a specified ratio.
Let us consider a scenario where most of the access to the workload is from the east coast of the US, even spread between us-east and us-west would be inappropriate.
Instead, we want to place more workload on us-east than us-west.
Besides, we want to control such preferences by user-specified configurations.

**Example.** We want six clusters to deploy our backend service.
Moreover, we want 2/3 of them to be located in us-east and 1/3 to be located in us-west since there are more clients from the east coast of the US.

## Goal
Generally, we have two goals for the spread policy:
1. Cover the full functionality in the Motivation section;
2. Implement a high-performance and scalable mechanism that works for thousands of clusters efficiently.

### Goals by phase

**Alpha**
- Use case 1 (label or claim as the topology key), use case 2 (even spread) and use case 3 (max skew) for **one** topology key.
- Both `whenUnsatisfiable` modes.
- Off by default, behind the `PlacementTopologySpread` feature gate. When the gate is off, scheduling is unchanged.

**Beta**
- Use case 4 (joint spread across several keys), using the design in [Joint spread design](#joint-spread-design-beta).
- Decide whether `builtIn: Spread` is needed as a weight that blends spread with prioritizer scores.
- Decide whether decision groups should be spread-aware.

### Non-Goals
- Use case 5 (spread with ratio).
- Spreading across hubs. Each hub schedules only its own ManagedClusters.
- Moving existing decisions only to rebalance onto a newly added domain, when the constraint is still met (see [Domain changes](#domain-changes)).

## Proposal

### API Spec
```go
type PlacementSpec struct {
	// ...

	// SpreadPolicy defines how placement decisions should be distributed among a set of ManagedClusters.
	// +optional
	SpreadPolicy SpreadPolicy `json:"spreadPolicy,omitempty"`
}

// SpreadPolicy defines how the placement decision should be spread among the ManagedClusters.
type SpreadPolicy struct {
	// SpreadConstraints defines how the placement decision should be distributed among a set of ManagedClusters.
	// The importance of the SpreadConstraintsTerms follows the natural order of their index in the slice.
	// The scheduler first consider SpreadConstraintsTerms with smaller index then those with larger index
	// to distribute the placement decision.
	// +optional
	// +kubebuilder:validation:MaxItems=8
	SpreadConstraints []SpreadConstraintsTerm `json:"spreadConstraints,omitempty"`
}

// SpreadConstraintsTerm defines a terminology to spread placement decisions.
type SpreadConstraintsTerm struct {
	// TopologyKey is either a label key or a cluster claim name of ManagedClusters.
	// +required
	// +kubebuilder:validation:Required
	// +kubebuilder:validation:Pattern=`^([a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*/)?([A-Za-z0-9][-A-Za-z0-9_.]*)?[A-Za-z0-9]$`
	// +kubebuilder:validation:MaxLength=316
	TopologyKey string `json:"topologyKey"`

	// TopologyKeyType indicates the type of TopologyKey. It could be Label or Claim.
	// +required
	// +kubebuilder:validation:Required
	// +kubebuilder:validation:Enum=Label;Claim
	TopologyKeyType TopologyKeyType `json:"topologyKeyType"`

	// MaxSkew represents the degree to which the workload may be unevenly distributed.
	// Skew is the maximum difference between the number of selected ManagedClusters in a topology and the global minimum.
	// The global minimum is the minimum number of selected ManagedClusters for the topologies within the same TopologyKey.
	// The minimum possible value of MaxSkew is 1, and the default value is 1.
	// +optional
	// +kubebuilder:validation:Minimum=1
	// +kubebuilder:default=1
	MaxSkew int32 `json:"maxSkew"`

	// WhenUnsatisfiable represents the action of the scheduler when MaxSkew cannot be satisfied.
	// It could be DoNotSchedule or ScheduleAnyway. The default value is ScheduleAnyway.
	// DoNotSchedule instructs the scheduler not to schedule more ManagedClusters when MaxSkew is not satisfied.
	// ScheduleAnyway instructs the scheduler to keep scheduling even if MaxSkew is not satisfied.
	// +optional
	// +kubebuilder:validation:Enum=DoNotSchedule;ScheduleAnyway
	// +kubebuilder:default=ScheduleAnyway
	WhenUnsatisfiable UnsatisfiableMaxSkewAction `json:"whenUnsatisfiable"`
}

// TopologyKeyType represents the type of TopologyKey.
type TopologyKeyType string

const (
	// Valid TopologyKeyType value is Claim, Label.
	TopologyKeyTypeClaim TopologyKeyType = "Claim"
	TopologyKeyTypeLabel TopologyKeyType = "Label"
)

// UnsatisfiableMaxSkewAction represents the action when MaxSkew cannot be satisfied.
type UnsatisfiableMaxSkewAction string

const (
	// Valid UnsatisfiableMaxSkewAction value is DoNotSchedule, ScheduleAnyway.
	DoNotSchedule  UnsatisfiableMaxSkewAction = "DoNotSchedule"
	ScheduleAnyway UnsatisfiableMaxSkewAction = "ScheduleAnyway"
)
```

### API Example

Examples 1 and 4 use several topology keys and `builtIn: Spread`, so they are Beta.
Examples 2 and 3 are supported in Alpha.

1. General

```yaml
apiVersion: cluster.open-cluster-management.io/v1beta1
kind: Placement
metadata:
  name: demo-placement
spec:
  numberOfClusters: 4
  # Prediates work before the spread constraints to filter
  # out some undesired topologies.
  predicates:
  - # ...
  spreadPolicy:
    # spreadConstraints contain two terms, which work
    # independently and jointly.
    spreadConstraints:
    # The scheduler will consider to first do the spread according to the
    # terms with smaller index.
    # In this example, the scheduler will first spread the workload
    # by providers.
    # Within each provider, the scheduler then spread the workload by
    # regions. 
    - topologyKey: provider
      topologyKeyType: Label
      maxSkew: 2
      whenUnsatisfiable: DoNotSchedule
    - topologyKey: region
      topologyKeyType: Label
      whenUnsatisfiable: ScheduleAnyway # A soft constraint. ScheduleAnyway can be omitted.
  # The spread policy has a scoreCoordinate in prioritizerPolicy.
  # In Additive mode, the weight of SpreadPolicy is 2 by default.
  # In Exact mode, the weight of SpreadPolicy should be set by users.
  prioritizerPolicy:
    mode: Additive
    configurations:
      - scoreCoordinate:
          type: BuiltIn
          builtIn: Spread
        weight: 3
```

2. For the example in use case 2

```yaml
apiVersion: cluster.open-cluster-management.io/v1beta1
kind: Placement
metadata:
  name: use-case-2
spec:
  numberOfClusters: 4
  predicates:
  - requiredClusterSelector:
      labelSelector:
        matchLabels:
          region: us-east
  spreadPolicy:
    spreadConstraints:
    - topologyKey: zone
      topologyKeyType: Label
```

3. For the example in use case 3

```yaml
apiVersion: cluster.open-cluster-management.io/v1beta1
kind: Placement
metadata:
  name: use-case-3
spec:
  numberOfClusters: 4
  predicates:
  - requiredClusterSelector:
      labelSelector:
        matchLabels:
          region: us-east
  spreadPolicy:
    spreadConstraints:
    - topologyKey: zone
      topologyKeyType: Label
      maxSkew: 2
      whenUnsatisfiable: DoNotSchedule
```
4. For the example in use case 4

```yaml
apiVersion: cluster.open-cluster-management.io/v1beta1
kind: Placement
metadata:
  name: use-case-4
spec:
  numberOfClusters: 4
  predicates:
  - requiredClusterSelector:
      labelSelector:
        matchLabels:
          provider: aws
  spreadPolicy:
    spreadConstraints:
    - topologyKey: region
      topologyKeyType: Label
    - topologyKey: zone
      topologyKeyType: Label
```

### Alpha design (one topology key)

#### Where spread runs

The placement scheduler runs these steps today:

1. Filters (predicates, taint tolerations) produce the feasible clusters.
2. Prioritizers score them.
3. Clusters are sorted by total score, then by name.
4. `selectClusters` keeps the first `numberOfClusters`.
5. Decisions are split into decision groups and written to PlacementDecisions.

Alpha replaces step 4 with a spread-aware selection when both of these are true:

- the `PlacementTopologySpread` feature gate is enabled, and
- `spec.spreadPolicy.spreadConstraints` is not empty.

In every other case, step 4 is unchanged.
Filters, prioritizers, sorting and decision groups are not changed.

The feature gate is added to the placement feature gates and set through `ClusterManager.spec.placementConfiguration.featureGates`:

```go
const (
	// PlacementTopologySpread makes the placement scheduler honor
	// spec.spreadPolicy.spreadConstraints when it selects clusters.
	PlacementTopologySpread featuregate.Feature = "PlacementTopologySpread"
)

var DefaultHubPlacementFeatureGates = map[featuregate.Feature]featuregate.FeatureSpec{
	// existing placement gates ...
	PlacementTopologySpread: {Default: false, PreRelease: featuregate.Alpha},
}
```

#### Selection

Definitions, for the topology key of the constraint:

- A cluster's **domain** is the value of the label (`topologyKeyType: Label`) or of the ClusterClaim (`topologyKeyType: Claim`) named by `topologyKey`.
- The **domains** are the distinct values among the feasible clusters that have the key.
- **count(d)** is the number of clusters already selected from domain `d`.
- **skew** is `max(count) - min(count)`, over all domains, including those with nothing left to select.
- A candidate in `d` **keeps skew within `maxSkew`** if the skew computed with `count(d)` raised by one is at most `maxSkew`.

The scheduler selects one cluster at a time, keeping the score order from step 3, until `numberOfClusters` are selected or no candidates are left:

1. Candidates are the feasible clusters that have the key and are not yet selected.
2. Keep the candidates that keep skew within `maxSkew`.
3. If any are left, select the first one in score order.
4. If none are left:
   - `DoNotSchedule`: stop. Fewer than `numberOfClusters` are selected.
   - `ScheduleAnyway`: select the candidate that gives the smallest skew. Ties go to score order.

This is the selection in the original design for a single key, with one difference: Alpha does not add a weighted spread score.
Within `maxSkew`, the prioritizer scores decide, so `maxSkew` controls how much spread can give way to scores.
With `maxSkew: 1`, spread always wins over score.

With the candidates of each domain kept in score order, the cost is O(numberOfClusters × domains), which is small next to scoring.

#### Example: the fault-domain use case

Six clusters, all with equal scores, `numberOfClusters: 3`, `maxSkew: 1`:

| Cluster | faultdomain | Today | Alpha |
|---------|-------------|-------|-------|
| c1 | pod1 | selected | selected |
| c2 | pod1 | selected |  |
| c3 | pod2 | selected | selected |
| c4 | pod2 |  |  |
| c5 | pod3 |  | selected |
| c6 | pod3 |  |  |

Today, one pod1 failure takes down 2 of 3 copies. With Alpha, each domain holds one copy.

Steps:
1. All counts are 0, so every candidate keeps skew at 1. c1 is first in score order.
2. Selecting from pod1 again would make skew 2, so only pod2 and pod3 remain. c3 is first.
3. Only pod3 keeps skew within 1 (1/1/1, skew 0). c5 is selected.

#### Example: not enough clusters

pod1 has c1, c2 and c3, and pod2 has c4. `numberOfClusters: 4`, `maxSkew: 1`:

1. c1 (counts pod1=1, pod2=0)
2. c4: pod1 would make skew 2 (pod1=1, pod2=1)
3. c2: pod2 has nothing left; pod1 gives skew 1 (pod1=2, pod2=1)
4. c3 would make skew 2.
   - `DoNotSchedule`: stop with 3 clusters. `PlacementSatisfied` is `False` with reason `NotAllDecisionsScheduled`, and the message says that `maxSkew` on `faultdomain` cannot be met.
   - `ScheduleAnyway`: select c3, and the message says the skew limit was exceeded.

#### Edge cases

| Case | Alpha behavior |
|------|----------------|
| Cluster without the topology key | Not selected, in both modes. Kubernetes also filters them out for `DoNotSchedule`; with `ScheduleAnyway` it keeps them with no spread score. Alpha skips them in both modes so every selected cluster has a domain. The condition message reports how many feasible clusters were skipped. |
| `numberOfClusters` not set | The target is the number of feasible clusters that have the key, and the selection above runs as usual. With `ScheduleAnyway`, all of them are selected. With `DoNotSchedule`, selection stops when no candidate keeps skew within `maxSkew`: with 3 clusters in pod1, 1 in pod2 and `maxSkew: 1`, 3 clusters are selected. |
| More than one constraint | Only the first is applied. The Placement gets a Warning event naming the ignored constraints, and the `PlacementSatisfied` message says they were not checked. The condition status follows the first constraint only: it stays `True` when that constraint is met and all decisions are scheduled, so a consumer that reads only the status does not see the unchecked constraints; the message and the event are where they show. The Placement is not marked `Misconfigured`, because a misconfigured Placement loses all its decisions, so turning on the gate would remove workloads. |
| `prioritizerPolicy` with `builtIn: Spread` | Still rejected as misconfigured, as today. Weighted spread is a Beta question. |
| Decision groups | Groups are cut from the spread selection as they are today. A group can hold a whole domain. Spread-aware groups are a Beta question. |
| Gate off, `spreadPolicy` set | Selection is unchanged. The Placement gets a Warning event saying spreadPolicy is not applied. |

#### Domain changes

Each scheduling run selects from scratch, as today.

- **A domain is added.** If the current decisions still meet `maxSkew`, spread does not ask for a move. Whether the current clusters are kept follows the prioritizer scores, as today (the `Steady` prioritizer, on by default in `Additive` mode).
- **A move is needed to meet the constraint.** Example: 4 clusters spread 2/2 over two domains with `maxSkew: 1`, then a third domain appears. 2/2/0 has skew 2, so at least one decision moves to the new domain. How many move depends on the scores: if the new domain's clusters score highest, for example with `Steady` disabled, selection can end at 1/1/2 and two decisions move. This happens in both modes: `ScheduleAnyway` only differs from `DoNotSchedule` when no candidate keeps skew within `maxSkew`, and the new domain has one.
- **A domain is removed or its clusters are filtered out.** Decisions in it are replaced from the remaining domains, as when any cluster becomes infeasible today. With `DoNotSchedule`, the replacement can be incomplete when the remaining domains cannot meet `maxSkew`. Example: domains with 5, 2 and 2 clusters, 6 decisions spread 2/2/2, `maxSkew: 1`. When the third domain is removed, selection stops at 3/2, so only one of the two lost decisions is replaced, and `PlacementSatisfied` is `False` with reason `NotAllDecisionsScheduled`.

### Joint spread design (Beta)
The current scheduling framework contains two types of plugins, i.e., `Filter`s and `Prioritizer`s. 
`Filter`s are invoked *before* `Prioritizer`s to handle hard constrains, filtering the clusters. 
Then, the `Prioritizer`s score the clusters.
To implement `maxSkew` (with `whenUnsatisfiable: DoNotSchedule`), we need to first score the clusters (i.e., do the spread), then ensure the `maxSkew` is not exceeded by some filter-like operations for hard constraints.
This cannot be implemented in the current framework.
Hence, a new plugin type, `Selector`, is proposed to implement hard constrains *after* `Prioritizer`s.
The `Selector` interface is showed below.

```go
// Selector defines a selector plugin that selects clusters after scoring them.
type Selector interface {
	Plugin

	// Select returns the selected clusters.
	Select(ctx context.Context, placement *clusterapiv1beta1.Placement, scores map[string]int64, clusters []*clusterapiv1.ManagedCluster) (PluginSelectResult, *framework.Status)
}

// PluginSelectResult contains the details of a select plugin result.
type PluginSelectResult struct {
	// Selected contains the selected ManagedCluster.
	Selected []*clusterapiv1.ManagedCluster
}
```

Then, a `EvenSpreadSelector` will run the following steps (each step is called `selectOne`) n times to select n clusters:

1. Exclude the clusters whose selection would cause the violation to `maxSkew` (with `whenUnsatisfiable: DoNotSchedule`).  

2. Calculate the spread score of each cluster according to the current skew.  

3. Sum the spread scores and the scores from Prioritizers, and select the cluster with highest final score.  

### Implementation Example

We have the following five clusters.
And we now want to select two clusters and ensure a even spread first across the regions then across the zones.
For regions, we don't want to set the max skew.
But for zones, we want to set the max skew to 1, and `whenUnsatisfiable` to `DoNotSchedule`.

| Cluster Name | Prioritizer Score | Region  | Zone       |
|--------------|-------------------|---------|------------|
| c1           | 50                | us-east | us-east-1a |
| c2           | 50                | us-east | us-east-1a |
| c3           | 0                 | us-east | us-east-1b |
| c4           | 0                 | us-west | us-west-1a |
| c5           | 50                | us-west | us-west-1a |

The selection algorithm first runs `selectOne` to select cluster c1.
(The selecting process of cluster c1 is not described here as we focus on the selecting process of the next cluster to demonstrate the algorithm.)
Then, we get some information about the topologies and their already selected clusters (the selected count table).

| Topology Tuple        | Selected Count |
|-----------------------|----------------|
| (us-east, *)          | 1              |
| (us-east, us-east-1a) | 1              |
| (us-east, us-east-1b) | 0              |
| (us-west, *)          | 0              |
| (us-west, us-west-1a) | 0              |

Note that in the table, we organize the topology hierarchy into topology tuples according to:

> ... ensure a even spread first across the regions then across the zones.

Hence, two regions can have a zone with the same name. The algorithm can distinguish them.

We then want to run `selectOne` the second time to get the second cluster.  

**1. Exclude the clusters whose selection would cause the violation to `maxSkew` (with `whenUnsatisfiable: DoNotSchedule`).**  

We exclude cluster c2 since if we select it, we will get a selected count table:

| Topology              | Selected Count |
|-----------------------|----------------|
| (us-east, *)          | 2              |
| (us-east, us-east-1a) | 2              |
| (us-east, us-east-1b) | 0              |
| (us-west, *)          | 0              |
| (us-west, us-west-1a) | 0              |

In the table, we can see that the skew for the zones under the region us-east is two, which exceeds one and violates the max skew constraint.

**2. Calculate the spread score of each cluster according to the current skew.**  

For cluster c3, c4 and c5, we calculate their spread scores.
Since the clusters are organized by regions and zones, we have two scores for a cluster (i.e., the region score and the zone score).
The calculation of them follows a rationale that a cluster in a topology which have less selected count in the selected count table will have a higher score (for zones, this is only valid for the ones in the same region).
The score range is `[0, 63]` (i.e., `[0b000000, 0b111111]`).
We get:

| Cluster Name | Region Score | Zone Score |
|--------------|--------------|------------|
| c3           | 0            | 63         |
| c4           | 63           | 0          |
| c5           | 63           | 0          |

We want to get a single score for each cluster from the region score and the zone score.
Because

> ... ensure a even spread first across the regions then across the zones.

, we think a higher region score is of more importance than a higher zone score.
For two clusters, we only compare their zone scores when they have the same region score.
Hence, the final score is calculated by `region_score << 6 + zone_score`.
We use `6` here since the max region score or the max zone score `63` can be present in a 6-bit int.
We get:

| Cluster Name | Spread Score |
|--------------|--------------|
| c3           | 63           |
| c4           | 4032         |
| c5           | 4032         |

We further normalize the spread scores to `[-100, 100]` since we will later add them with the scores from priorizizers.
We get:

| Cluster Name | Spread Score (Normalized) |
|--------------|---------------------------|
| c3           | -100                      |
| c4           | 100                       |
| c5           | 100                       |

**3. Sum the spread scores and the scores from Prioritizers, and select the cluster with highest final score.**  

Here, we need a weight of the spread selector. If it is two:

| Cluster Name | Spread Score (Normalized) | Prioritizer Score | Final Score   |
|--------------|---------------------------|-------------------|---------------|
| c3           | -100                      | 0                 | -100*2+0=-200 |
| c4           | 100                       | 0                 | 100*2+0=200   |
| c5           | 100                       | 50                | 100*2+50=250  |

Hence, for this `selectOne`, we select cluster c5.

### Test Plan

**Unit tests** for the selection:
- Names alternate between domains, and names sorted by domain. With equal scores and `maxSkew: 1`, both orders select 1/1. With `maxSkew: 2` and `numberOfClusters: 2`, sorted-by-domain selects 2/0 and alternating selects 1/1, because within `maxSkew` score and name order decide.
- Label and Claim keys.
- `maxSkew` 1 and 2. Not enough clusters with both `whenUnsatisfiable` modes.
- Clusters without the key, `numberOfClusters` not set, more than one constraint.
- Gate off: selection matches today's for the same input.

**Integration tests** (envtest) for the scheduling controller: decisions, the `PlacementSatisfied` message, and Warning events with the gate on and off.

**E2E test** on kind: a hub with ManagedClusters labeled across three fault domains, names sorted by domain, `numberOfClusters: 3`, `maxSkew: 1`. Expect one cluster per domain. Add a fourth domain whose clusters score lower than the selected ones and expect no decision to move. In a second case, give a cluster in the new domain the highest score and expect at least one decision to move into it.

### Graduation Criteria

#### Alpha
1. `PlacementTopologySpread` gate, off by default.
2. One topology key, `maxSkew`, both `whenUnsatisfiable` modes, Label and Claim keys, as in [Alpha design](#alpha-design-one-topology-key).
3. Unit, integration and e2e tests above pass in CI.
4. Spread behavior documented on open-cluster-management.io.

#### Beta
1. Joint spread across several keys, as in [Joint spread design](#joint-spread-design-beta).
2. Decisions recorded for `builtIn: Spread` weighting and spread-aware decision groups.
3. Feedback from Alpha users addressed.
4. Gate on by default.

#### GA
1. Pass the performance/scalability testing.
2. Upgrade and gate on/off tests for Placements that already have `spreadPolicy`.

### Upgrade / Downgrade Strategy

No API changes, so there is nothing to migrate.

Placements that already set `spreadPolicy` are scheduled as today until the gate is turned on.
Turning the gate on can change their decisions on the next scheduling run. That is the intended effect, and the release notes must say so.
Clusters without the topology key are not selected, so a Placement whose topology key no feasible cluster has loses all its decisions when the gate is turned on.
Before turning the gate on, operators should check that each topology key in an existing `spreadPolicy` is set on its feasible clusters. The release notes must call this out.
Turning the gate off, or downgrading, returns to today's selection on the next run.

### Version Skew Strategy

Only the placement controller on the hub changes. Managed clusters and agents are not involved.

### Open Questions

1. **Moves to meet the constraint.** In both modes, a new domain can move a decision (see [Domain changes](#domain-changes)). Is that acceptable for Alpha, or should a decision only move when its own cluster becomes infeasible?
2. **Clusters without the key.** Skip them (proposed; matches Kubernetes for `DoNotSchedule` only), or treat them as one extra domain?
3. **More than one constraint in Alpha.** Apply the first and warn (proposed), or reject with an admission check so the Placement is never stored?
4. **Debug server.** Should the placement debug server show the spread step, as it shows filter and prioritizer results?

### Alternatives

1. **Keep using decision groups.** Users can list each domain in `decisionStrategy.groups`. It works today, but every domain has to be listed and the list goes stale as domains are added or renamed. That burden is what this proposal removes.
2. **Deprecate `spreadPolicy`.** The field has never worked, so removing it is an option. It is already in a served v1beta1 API, and users still need the feature, so this update implements it instead.
3. **Implement the full original design at once.** Joint spread and weighted spread add a new plugin type and more review. Alpha delivers the single-key case first, which covers the common fault-domain use case.
