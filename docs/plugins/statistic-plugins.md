# Statistic Plugins

A Statistic Plugin describes a kind of computation. It defines the query a researcher sends, the access-rule vocabulary a data administrator uses to authorize it, and the logic each node runs to answer it.

## Components

### Query definition

A JSON Schema for the query: which graph paths it takes (for example `graphPath`, or `timeGraphPath` and `eventGraphPath`), optional group-by paths, and the dataset `resourceUri`. The R client builds requests that match it.

### Statistic Access Rule definition

A ShEx schema for the policy that authorizes this statistic. Different statistics need different constraints: a mean needs a `minCount`, a standard deviation also needs `minDistinctValues`, and a Kaplan–Meier curve uses `k-anonymity`. Because each plugin brings its own rule definition, the access-control language grows without changes to the core.

### Access rule editor

The editor data administrators use to write this statistic's policy in the dashboard's Statistic Access Rule view.

### Pre-query check

Runs *before* any database query. It checks that the requested graph paths, and any group-by paths, are on the rule's list of allowed paths. If not, the request is rejected and no query is issued.

### Query execution

Translates the request into SPARQL, runs it against the node's triplestore, and computes the local result.

### Post-query check

Disclosure control, run *after* the query but before anything is returned. If too few records contributed, the result is withheld. For grouped results the check applies to every cell: cells below the threshold are suppressed and the rest are released.

### R client

An R package, `oxfordiar.stat.{name}`, that sends the query to every target and combines the per-site results into a federated answer.

---

## Common features

**Allowed paths.** Every statistic's policy is a list of allowed paths. Each entry names the graph path(s) the statistic may run on, the group-by paths permitted with them, and the thresholds that apply.

**Group-by.** Count, Mean and Standard deviation accept up to two group-by paths; Kaplan–Meier accepts one. Each group-by must be listed in the matching allowed path's `groupByGraphPath` set. Grouped results have one row per group, with `sites` (the sites that reported it) and `suppressed_sites` (the sites that withheld it for being below their threshold; the combined value is then partial).

**Shortcuts or paths, not strings.** R functions take a shortcut object, such as `ox_nemaline_shortcut("BaselineAge")`, or a full `ox_graph_path()`. Plain strings such as `"BaselineAge"` are rejected on purpose.

**Results.** Every function returns an `ox_result_set`. The combined answer is in `result$data`, the per-site rows are in `result$per_site` (and `result$by_target`), and failures are in `result$errors` when `fail_fast = FALSE`.

---

## Count

Counts the distinct participants or values a graph path resolves to.

| | |
|---|---|
| API route | `POST /.api/stat/count` |
| R package | `oxfordiar.stat.count` |
| R function | `ox_count(shortcut, targets, auth, group_by = NULL, fail_fast = TRUE)` |
| Combined result | `count`: the sum of the per-site counts |

**Access rule:** for each allowed path, `graphPath`, optional `groupByGraphPath`, and `minCount`. A site withholds its count (HTTP 403) when it is below `minCount`; grouped cells below `minCount` are suppressed.

```r
ox_count(
  ox_nemaline_shortcut("Participant"),
  targets = targets,
  auth = auth,
  group_by = list(
    ox_nemaline_shortcut("CausativeGene"),
    ox_nemaline_shortcut("GenderAssignedAtBirth")
  )
)
```

---

## Mean

Computes the arithmetic mean of a numeric graph path.

| | |
|---|---|
| API route | `POST /.api/stat/mean` |
| R package | `oxfordiar.stat.mean` |
| R function | `ox_mean(shortcut, targets, auth, group_by = NULL, fail_fast = TRUE)` |
| Combined result | `mean` (count-weighted across sites) and `count` |

**Access rule:** for each allowed path, `graphPath`, optional `groupByGraphPath`, and `minCount`.

```r
ox_mean(ox_nemaline_shortcut("BaselineAge"), targets = targets, auth = auth)
```

---

## Standard deviation

Computes the sample standard deviation of a numeric graph path. Per-site results are pooled into the standard deviation of the combined sample, using each site's standard deviation, mean and count.

| | |
|---|---|
| API route | `POST /.api/stat/standard-deviation` |
| R package | `oxfordiar.stat.standarddeviation` |
| R function | `ox_standard_deviation(shortcut, targets, auth, group_by = NULL, fail_fast = TRUE)` |
| Combined result | `standard_deviation`, `mean` and `count` |

**Access rule:** for each allowed path, `graphPath`, optional `groupByGraphPath`, `minCount`, and `minDistinctValues`. A site withholds its result when the sample has fewer than two values, fewer than `minCount` values, or fewer than `minDistinctValues` distinct values.

```r
ox_standard_deviation(
  ox_nemaline_shortcut("BaselineAge"),
  targets = targets,
  auth = auth,
  group_by = ox_nemaline_shortcut("CausativeGene")
)
```

---

## Kaplan–Meier

Collects time-to-event observations from every site, optionally grouped by one categorical variable, for survival analysis.

| | |
|---|---|
| API route | `POST /.api/stat/kaplan-meier` |
| R package | `oxfordiar.stat.kaplanmeier` |
| R function | `ox_kaplan_meier(time, event, targets, auth, group_by = NULL, fail_fast = TRUE)` |
| Combined result | one row per observation: `target`, `time`, `event`, `group`, `group_value`. With `group_by`, `result$grouped` also splits the rows by group |

**Access rule:** for each allowed path, `timeGraphPath`, `eventGraphPath`, optional `groupByGraphPath`, and `k-anonymity`. Every released curve must be built from at least `k-anonymity` participants. An ungrouped result below the threshold is withheld; for a grouped result, groups below the threshold are dropped and the rest are released.

```r
km <- ox_kaplan_meier(
  time = ox_nemaline_shortcut("AmbGainTime"),
  event = ox_nemaline_shortcut("AmbGainEvent"),
  targets = targets,
  auth = auth,
  group_by = ox_nemaline_shortcut("CausativeGene")
)
```

!!! note "Privacy considerations for survival analysis"
    Kaplan–Meier inputs are observation-level times and event flags, so they reveal more than a single aggregate. For sensitive cohorts, set a conservative `k-anonymity` and authorize only the time, event and group-by paths you need.

---

## Writing a new Statistic Plugin

Adding a statistic does not require changing any other statistic, any Data Plugin, or the OXFORDIA core. A Statistic Plugin is three packages in the [OXFORDIA-node monorepo](https://github.com/OXFORDIA-project/OXFORDIA-node), plus an R package:

1. **`stat-plugin-{name}_core`**: the plugin's `name`, its API `route`, and its access-rule ShEx schema with generated LDO types.
2. **`stat-plugin-{name}_server`**: the query JSON Schema, the pre-query check, the SPARQL query execution and the post-query check. Shared SPARQL and group-by helpers live in `stat-plugin_server`.
3. **`stat-plugin-{name}_ui`**: the access-rule policy editor for the dashboard.
4. **`oxfordiar.stat.{name}`**: an R package exporting `ox_{name}()`, which calls `oxfordiar::ox_query()` and combines the per-site results.

Register the server plugin in `packages/pod-server/src/index.ts` and the UI plugin in `packages/pod-ui/src/index.ts`. The Mean and Kaplan–Meier plugins are the reference implementations.
