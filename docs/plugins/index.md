# Plugins

OXFORDIA's extensibility model is a two-axis plugin system:

- **Data Plugins** describe a kind of *data*: a domain-specific shape, schema and vocabulary.
- **Statistic Plugins** describe a kind of *computation*: mean, count, Kaplan–Meier, and so on.

The two axes compose. The Mean plugin can compute the mean of any numeric field exposed by any Data Plugin. Adding a new disease's data model does not require touching any statistic, and adding a new statistic does not require touching any data model.

## Plugins included in every node

The release packages, Docker image and Helm chart all ship the default plugin bundle. There is nothing extra to install: every node built from a release has these plugins.

### Data Plugins

| Plugin | Domain | R package |
|---|---|---|
| [Nemaline](data-plugins.md#nemaline) | Nemaline Myopathy Data Federation pilot analysis (2026/2027) | `oxfordiar.data.nemaline` |
| [Legacy Nemaline](data-plugins.md#legacy-nemaline) | The original nemaline dataset format (clusters, MFM visits) | `oxfordiar.data.legacynemaline` |
| [Angelman](data-plugins.md#angelman) | Angelman syndrome quality-of-life assessments | none yet |

### Statistic Plugins

| Plugin | Computation | Group-by | R package |
|---|---|---|---|
| [Count](statistic-plugins.md#count) | Number of participants or values | up to 2 | `oxfordiar.stat.count` |
| [Mean](statistic-plugins.md#mean) | Arithmetic mean | up to 2 | `oxfordiar.stat.mean` |
| [Standard deviation](statistic-plugins.md#standard-deviation) | Pooled sample standard deviation | up to 2 | `oxfordiar.stat.standarddeviation` |
| [Kaplan–Meier](statistic-plugins.md#kaplanmeier) | Survival / time-to-event analysis | 1 | `oxfordiar.stat.kaplanmeier` |

Researchers install the matching R packages from the OXFORDIA R repository; see [Query OXFORDIA](../query.md#installation).

## How plugins are packaged

Each plugin is a set of small packages in the [OXFORDIA-node monorepo](https://github.com/OXFORDIA-project/OXFORDIA-node), named `{type}-plugin-{name}_{layer}`:

| Layer | Data plugin | Statistic plugin |
|---|---|---|
| `_core` | Schema and graph shortcuts | Name, route and access-rule schema |
| `_server` | none | Query handling and access-rule checks |
| `_ui` | Dataset view and importer in the dashboard | Access-rule editor in the dashboard |
| R package | `oxfordiar.data.{name}`: shortcuts | `oxfordiar.stat.{name}`: query function |

The node itself is two thin bundles over generic cores:

- `pod-server` injects the default data and statistic plugins into `pod-server-core`.
- `pod-ui` injects the default plugin UIs into `pod-ui-core`, the admin dashboard.

## Adding a plugin

To add a plugin to your deployment, add it to the plugin lists in `packages/pod-server/src/index.ts` (server) and `packages/pod-ui/src/index.ts` (dashboard), then build your own Debian package or Docker image from the repository (`npm run build:deb`, `npm run build:docker`). To propose a plugin for every node, open a pull request; it will ship in the next release.

See [Data Plugins](data-plugins.md#writing-a-new-data-plugin) and [Statistic Plugins](statistic-plugins.md#writing-a-new-statistic-plugin) for what each layer must provide.

## Operational note

A statistic can only be queried at nodes that have its plugin. When a new statistic plugin is released, every node in the federation that should support it needs to upgrade to that release. Because plugins ship inside the regular release, this is the same step as any other upgrade (see [Upgrading](../deploy.md#upgrading)).
