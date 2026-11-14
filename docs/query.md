# Query OXFORDIA

This page is for **researchers** who want to run analyses across the OXFORDIA federation from R.

## Prerequisites

- R 4.1 or newer
- An account on an OXFORDIA identity provider, with a WebID and **client credentials** (an ID and a secret). Your institution's administrator can tell you which IDP to use; see [Create accounts and client credentials](deploy.md#create-accounts-and-client-credentials).
- The dataset URL for each partner site you want to query, provided by that site's data administrator
- A Statistic Access Rule at each partner site that lists your WebID for the statistics you want to run

---

## Installation

The OXFORDIA R packages are published to the OXFORDIA R repository, a CRAN-style repository hosted on GitHub Pages. Install them with plain `install.packages()`, adding the OXFORDIA repository alongside CRAN:

```r
install.packages(
  c(
    "solidauthr",
    "oxfordiar",
    "oxfordiar.data.nemaline",
    "oxfordiar.stat.count",
    "oxfordiar.stat.mean",
    "oxfordiar.stat.standarddeviation",
    "oxfordiar.stat.kaplanmeier"
  ),
  repos = c(
    oxfordia = "https://oxfordia-project.github.io/OXFORDIA-node/r",
    CRAN = "https://cloud.r-project.org"
  )
)
```

| Package | Provides |
|---|---|
| `solidauthr` | Solid sign-in with client credentials (from CRAN) |
| `oxfordiar` | Shared runtime: authentication, targets, graph paths, federated queries |
| `oxfordiar.data.nemaline` | [Nemaline](plugins/data-plugins.md#nemaline) shortcuts. Use `oxfordiar.data.legacynemaline` for the legacy format |
| `oxfordiar.stat.*` | One package per [statistic](plugins/statistic-plugins.md): count, mean, standard deviation, Kaplan–Meier |

Leave out any statistic you don't need. Always list `solidauthr` and `oxfordiar` explicitly: `install.packages()` only upgrades the packages you name. To upgrade, run the same command again.

On macOS and Windows you may see a warning like `unable to access index for repository .../bin/macosx/...`. This is expected: the packages are pure R, published as source only, and need no compiler.

??? tip "Use the repository in every session"
    Add this to your `~/.Rprofile`, and `install.packages()` and `update.packages()` work as they do for CRAN packages:

    ```r
    local({
      repos <- getOption("repos")
      repos["oxfordia"] <- "https://oxfordia-project.github.io/OXFORDIA-node/r"
      options(repos = repos)
    })
    ```

??? info "Versions, pre-releases and offline installs"
    Every node release has a matching set of R packages. R versions must be numeric, so the R version is the release version without its pre-release label plus a build number: release `v0.0.1-alpha.8` might publish R packages `0.0.1.42`. Each release's notes list the exact R version.

    - **Pre-releases:** builds from the `next` branch are published to `https://oxfordia-project.github.io/OXFORDIA-node/r-next`. When switching between `r` and `r-next`, reinstall the packages rather than relying on `update.packages()`.
    - **Pinned or offline:** each release on the [releases page](https://github.com/OXFORDIA-project/OXFORDIA-node/releases) has one `<package>_<r-version>.tar.gz` per package. `solidauthr` is not among them; install it and `jsonlite` from CRAN first, then install `oxfordiar`, then the data and statistic packages:

        ```r
        install.packages(c("solidauthr", "jsonlite"))  # from CRAN

        version <- "0.0.1.42"  # the R version from the release's assets
        for (pkg in c("oxfordiar", "oxfordiar.data.nemaline", "oxfordiar.stat.count",
                      "oxfordiar.stat.mean", "oxfordiar.stat.standarddeviation",
                      "oxfordiar.stat.kaplanmeier")) {
          install.packages(sprintf("%s_%s.tar.gz", pkg, version), repos = NULL)
        }
        ```

        To pin a version from the repository instead, use `remotes::install_version("oxfordiar", "0.0.1.42", repos = ...)`. Older versions stay in the repository's `src/contrib/Archive/`.
    - **From a local clone** (to edit the packages; only R is needed):

        ```sh
        git clone https://github.com/OXFORDIA-project/OXFORDIA-node.git
        cd OXFORDIA-node
        Rscript packages/oxfordiar/scripts/install-deps.R
        ```

---

## Step 1: Load the packages

```r
library(oxfordiar)
library(oxfordiar.data.nemaline)
library(oxfordiar.stat.count)
library(oxfordiar.stat.mean)
library(oxfordiar.stat.standarddeviation)
library(oxfordiar.stat.kaplanmeier)
```

## Step 2: Authenticate

Sign in once with the client credentials from your identity provider. Keep the secret out of your scripts, for example in `~/.Renviron` or a project `.env` file:

```r
auth <- ox_auth_solid(
  issuer = "https://idp.example.edu/",
  client_id = Sys.getenv("SOLID_CLIENT_ID"),
  client_secret = Sys.getenv("SOLID_CLIENT_SECRET")
)
```

Replace `issuer` with your identity provider's URL. The session requests and refreshes tokens automatically, and proves your WebID to every node you query.

## Step 3: Declare target sites

List the datasets you want to query. Each `name` is your own label, used in the per-site results; each `resource_uri` is the dataset URL from the partner site's data administrator.

```r
targets <- ox_targets(
  ox_target("oxford",    "https://oxfordia.med.ox.ac.uk/nemaline/pilot.ttl"),
  ox_target("hacettepe", "https://oxfordia.hacettepe.edu.tr/nemaline/pilot.ttl"),
  ox_target("partner3",  "https://oxfordia.partner3.edu/nemaline/pilot.ttl")
)
```

## Step 4: Run queries

Each query goes to every target. Each site checks your identity and its access rules, runs the query locally, and returns only an aggregate. The R client combines the per-site results into one answer.

Graph fields are passed as shortcut objects. A short alias keeps the code readable:

```r
field <- ox_nemaline_shortcut
```

### Count

```r
n <- ox_count(field("Participant"), targets = targets, auth = auth)

n$data$count                          # total participants across all sites
n$per_site[, c("target", "count")]    # participants per site
```

### Grouping

Count, mean and standard deviation take up to two group-by fields:

```r
by_gene_gender <- ox_count(
  field("Participant"),
  targets = targets,
  auth = auth,
  group_by = list(field("CausativeGene"), field("GenderAssignedAtBirth"))
)

# Gene in the columns, gender in the rows; suppressed cells are NA
xtabs(count ~ GenderAssignedAtBirth + CausativeGene,
      data = by_gene_gender$data, addNA = TRUE)
```

Grouped results have one row per group, with a column per group-by field, the statistic, `sites` (the sites that reported the group) and `suppressed_sites` (the sites that withheld it because it fell below their minimum count; the combined value is then partial).

### Mean and standard deviation

```r
age_mean <- ox_mean(field("BaselineAge"), targets = targets, auth = auth,
                    group_by = field("CausativeGene"))
age_sd   <- ox_standard_deviation(field("BaselineAge"), targets = targets, auth = auth,
                                  group_by = field("CausativeGene"))

merge(
  age_mean$data[, c("CausativeGene", "mean", "count")],
  age_sd$data[, c("CausativeGene", "standard_deviation")],
  by = "CausativeGene"
)
```

The federated mean is weighted by each site's count. The standard deviation is pooled, so it is the standard deviation of the combined sample, not an average of the sites' standard deviations.

### Kaplan–Meier

```r
km <- ox_kaplan_meier(
  time = field("AmbGainTime"),
  event = field("AmbGainEvent"),
  targets = targets,
  auth = auth,
  group_by = field("CausativeGene")
)

head(km$data)    # one row per observation: target, time, event, group
names(km$grouped)
```

The result holds the pooled time-to-event observations, ready for standard survival tools:

```r
library(survival)

fit <- survfit(Surv(time, event) ~ group, data = km$data)
plot(fit, col = seq_along(fit$strata), xlab = "Age (years)",
     ylab = "Proportion not yet walking")
```

![Federated Kaplan-Meier survival curve aggregated from 6 data pods, grouped by sex, showing survival probability over time with confidence intervals](assets/images/statisticsExample.png)

---

## Handling sites that don't respond

By default a query stops at the first site that fails. Set `fail_fast = FALSE` to collect failures instead and combine the results from the sites that did answer:

```r
result <- ox_mean(field("BaselineAge"), targets = targets, auth = auth,
                  fail_fast = FALSE)

result$data      # combined result from the sites that answered
result$per_site  # one row per contributing site
result$errors    # one row per site that failed, with the reason
```

A site rejects a query when no access rule there authorizes your WebID for that statistic and field, when a group-by field is not allowed, or when the result falls below the site's minimum count. Set `options(oxfordia.debug = TRUE)` to print request and response details.

---

## What happens behind the scenes

1. The R client obtains a token from your identity provider and sends the query to each target's `/.api/stat/<statistic>` endpoint.
2. Each node verifies your WebID.
3. Each node loads the dataset's Statistic Access Rule and checks that your WebID is an allowed agent and that the requested fields and group-by fields are on the statistic's allowed paths.
4. If authorized, the node runs the query against its local triplestore.
5. The node applies the rule's disclosure thresholds (`minCount`, `minDistinctValues`, `k-anonymity`), withholding the result or suppressing small groups.
6. Each node returns its local aggregate.
7. The R client combines the per-site results: summed counts, count-weighted means, pooled standard deviations, pooled Kaplan–Meier observations.

---

## Try it: the pilot analysis script

Each release includes `smoke-test-next.R`, which runs the full nemaline pilot analysis (federation summary, baseline table, statistical comparison and a Kaplan–Meier curve) against one to three sites.

```sh
curl -LO https://github.com/OXFORDIA-project/OXFORDIA-node/releases/latest/download/smoke-test-next.R
curl -LO https://github.com/OXFORDIA-project/OXFORDIA-node/releases/latest/download/smoke-test.env.example
mv smoke-test.env.example .env
# edit .env: OX_SOLID_ISSUER, OX_SOLID_CLIENT_ID, OX_SOLID_CLIENT_SECRET,
# and OX_TARGET_1_SERVER_NAME / OX_TARGET_1_RESOURCE_URI (up to 3 targets)
Rscript smoke-test-next.R
```

If a package is missing, the script stops and prints the `install.packages()` command to fix it.

---

## Building your own graph paths

Shortcuts cover the common fields. For anything else, build a graph path directly with `ox_graph_path()`, `ox_node_filter()`, `ox_predicate_filter()` and `ox_traversal_step()`, and pass it wherever a shortcut is accepted. The path must still match an allowed path in each site's access rule. See the [`oxfordiar` reference](https://github.com/OXFORDIA-project/OXFORDIA-node/tree/main/packages/oxfordiar#api) for the full API.
