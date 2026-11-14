# OXFORDIA Documentation Site

Source for the [oxfordia-project.github.io](https://oxfordia-project.github.io) documentation site. Built with [MkDocs](https://www.mkdocs.org/) and the [Material theme](https://squidfunk.github.io/mkdocs-material/).

## Prerequisites

- Python 3.x
- pip

## Local development

```bash
# Install dependencies
pip install -r requirements.txt

# Start the live-reload dev server
mkdocs serve
```

The site is available at `http://127.0.0.1:8000`. Changes to any file under `docs/` or `mkdocs.yml` are reflected immediately without restarting.

## Site structure

```
mkdocs.yml                        # Site configuration and nav
requirements.txt                  # Python dependencies
docs/
  index.md                        # Overview / home page
  how-it-works.md                 # The problem, Statistic Access Rules, architecture
  deploy.md                       # Deploying a node (Debian, Helm, Docker) and the identity provider
  provide-data.md                 # Uploading data and reviewing Statistic Access Rules
  query.md                        # Querying from R with the oxfordiar packages
  plugins/
    index.md                      # Plugins bundled with every node
    data-plugins.md               # Data Plugin reference (Nemaline, Legacy Nemaline, Angelman)
    statistic-plugins.md          # Statistic Plugin reference (Count, Mean, SD, Kaplan–Meier)
  team.md, code.md, whitepaper.md
```

Install commands, plugin lists and R APIs on these pages mirror the
[OXFORDIA-node](https://github.com/OXFORDIA-project/OXFORDIA-node) README and
package READMEs. When those change, update the matching page here.

## Adding or editing pages

1. Edit or create a Markdown file under `docs/`.
2. If it is a new page, add it to the `nav:` section in `mkdocs.yml`.
3. Run `mkdocs serve` to preview.
4. Open a PR against `main`. The deploy workflow runs automatically on merge.

## Deployment

Pushing to `main` triggers the [Deploy to GitHub Pages](.github/workflows/deploy.yml) workflow, which builds the site and publishes it via the GitHub Pages API.

**First-time setup** — a repository administrator must enable GitHub Pages via Actions once:

1. Go to **Settings → Pages** in the GitHub repository.
2. Under **Source**, select **GitHub Actions**.

No branch configuration is needed after that; the workflow handles everything.

## Building locally

```bash
mkdocs build
```

The compiled site lands in `site/`. This directory is not committed — it is generated on every CI run.
