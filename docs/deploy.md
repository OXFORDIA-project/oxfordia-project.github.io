# Deploy OXFORDIA

This page covers deploying an OXFORDIA Node, the on-premise server that holds your institution's data and answers queries from researchers across the federation. It also covers the identity provider (IDP) that issues WebIDs and client credentials to your researchers and administrators.

An OXFORDIA deployment has three parts:

| Component | What it does |
|---|---|
| **OXFORDIA Node** (`oxfordia-pod`) | Serves the admin dashboard, stores datasets and Statistic Access Rules, and answers statistic queries |
| **Triplestore** | A SPARQL endpoint that holds the node's data. Bring your own, or let the installer set up Blazegraph |
| **Identity provider** (`oxfordia-pod-idp`) | Hosts user accounts, WebIDs and client credentials. One IDP can serve many nodes |

The node ships in three forms. Pick the one that matches your infrastructure.

| Artifact | Best for |
|---|---|
| **Debian packages** (amd64 / arm64) | A single VPS or bare-metal server running Debian or Ubuntu |
| **Helm chart** | Kubernetes clusters |
| **Docker image** (amd64 / arm64) | Container-native deployments |

Every release, with its packages, init scripts, Helm chart and R packages, is on the [releases page](https://github.com/OXFORDIA-project/OXFORDIA-node/releases).

---

## Option 1: Debian package (recommended for a single VPS)

A fresh Debian 12 server with a public DNS name can be running a TLS-terminated OXFORDIA Node in under thirty minutes.

### 1. Install the node package

```bash
curl -LO https://github.com/OXFORDIA-project/OXFORDIA-node/releases/latest/download/oxfordia-pod_amd64.deb
sudo apt install ./oxfordia-pod_amd64.deb
```

On arm64 servers, replace `amd64` with `arm64`. These links always point to the latest release. Versioned files (`oxfordia-pod_<version>_<arch>.deb`) for every release are on the [releases page](https://github.com/OXFORDIA-project/OXFORDIA-node/releases).

The package installs:

- the application in `/opt/oxfordia-pod`
- a systemd unit, `oxfordia-pod.service`
- the configuration file `/etc/default/oxfordia-pod`

It does not install nginx, certbot or a triplestore. The init script in the next step can set those up for you.

### 2. Run the interactive setup script

```bash
curl -LO https://github.com/OXFORDIA-project/OXFORDIA-node/releases/latest/download/oxfordia-pod-init.sh
sudo bash oxfordia-pod-init.sh
```

The script asks for:

- **Public base URL**: the `https://` address researchers will use, for example `https://oxfordia.med.example.edu`
- **Data directory**: where internal node state is kept (default `/var/lib/oxfordia-pod/data`)
- **HTTP port**: the local port the node listens on (default `3000`)

Then it asks three yes/no questions:

- **Do you want nginx set up?** Installs nginx and writes a reverse-proxy site for your hostname.
- **Do you want SSL configured via certbot?** Requests a Let's Encrypt certificate for your hostname. This needs a public DNS name; it does not work for `localhost` or a bare IP address.
- **Do you want Blazegraph set up?** Installs a local Blazegraph triplestore as a systemd service. If you answer no, the script asks for the URL of your existing SPARQL endpoint.

The script writes `/etc/default/oxfordia-pod`, then enables and starts the `oxfordia-pod` service. A timestamped log is written to `/var/log/oxfordia-pod/init.log`.

### 3. Check the service

```bash
sudo systemctl status oxfordia-pod
sudo journalctl -u oxfordia-pod -f
```

Wait for the log line `Listening to server at http://localhost:3000/` before testing the site; `systemctl` can report the service as running a few seconds before it accepts requests. Then open your public URL in a browser.

From here the node is managed like any other Debian service: `systemctl`, `journalctl`, `apt`, and the environment file at `/etc/default/oxfordia-pod`. After editing that file, run `sudo systemctl restart oxfordia-pod`.

### Upgrading

Download the newer `.deb` and install it over the old one. Your configuration and data are kept.

```bash
curl -LO https://github.com/OXFORDIA-project/OXFORDIA-node/releases/latest/download/oxfordia-pod_amd64.deb
sudo apt install ./oxfordia-pod_amd64.deb
sudo systemctl restart oxfordia-pod
```

---

## Option 2: Helm chart (Kubernetes)

```bash
helm repo add oxfordia https://oxfordia-project.github.io/OXFORDIA-node
helm repo update

helm install my-pod oxfordia/pod-server \
  --set app.baseUrl=https://oxfordia.med.example.edu \
  --set triplestore.mode=external \
  --set triplestore.external.url=https://sparql.example.edu/bigdata/sparql \
  --set ingress.enabled=true \
  --set ingress.hostname=oxfordia.med.example.edu
```

Or put the same settings in a values file and run `helm install my-pod oxfordia/pod-server -f my-values.yaml`.

| Value | Description |
|---|---|
| `app.baseUrl` | Public `https://` URL of the node. Required. Sets `CSS_BASE_URL` |
| `app.trustProxy` | Trust `X-Forwarded-*` headers from the ingress. Sets `TRUST_PROXY` |
| `triplestore.mode` | `external` to use your own SPARQL endpoint (set `triplestore.external.url`), or `managed` to run Blazegraph in the cluster |
| `persistence.*` | Persistent volume for internal node state |
| `ingress.*` | Ingress hostname, annotations and TLS |
| `image.tag` | Image version to deploy. Defaults to the chart's app version |
| `css.extraEnv`, `css.secretEnv` | Extra environment variables for the node |
| `css.extraArgs` | Extra Community Solid Server command-line flags |

Operational notes:

- **One replica only.** `replicaCount` must be `1`; the node keeps state on a ReadWriteOnce volume with file-based locks. Upgrades use the `Recreate` strategy and cause a few seconds of downtime.
- **Upload size.** ingress-nginx rejects request bodies over 1 MB by default, which blocks dataset uploads. Raise the limit with an annotation such as `nginx.ingress.kubernetes.io/proxy-body-size: "100m"` under `ingress.annotations`.
- **Managed Blazegraph** (`triplestore.mode=managed`) is for evaluation and small deployments. It needs about 1.5 GiB of memory, runs on amd64 nodes only, accepts unauthenticated updates from inside the cluster (restrict it with a NetworkPolicy), and is not backed up by the chart. Use an external, managed triplestore for production data.

---

## Option 3: Docker image

The Docker image is published to the GitHub Container Registry for amd64 and arm64. Run it directly, or add it to your existing container stack.

```bash
docker run -d --name oxfordia-node --restart unless-stopped \
  -p 3000:3000 \
  -e CSS_BASE_URL=https://oxfordia.med.example.edu/ \
  -e CSS_SPARQL_ENDPOINT=https://sparql.example.edu/bigdata/sparql \
  -e TRUST_PROXY=true \
  -v oxfordia-data:/var/lib/oxfordia-pod/data \
  ghcr.io/oxfordia-project/oxfordia-node:latest
```

- **Tags:** `latest` and `<version>` (the release number without the leading `v`) for releases; `next` and `0.0.0-next.<sha>` for pre-releases.
- **Port:** the server listens on `3000` inside the container.
- **Volume:** mount persistent storage at `/var/lib/oxfordia-pod/data`. It must be writable by uid `10001`.
- **TLS:** terminate HTTPS in a reverse proxy (nginx, Traefik, a cloud load balancer) in front of the container, set `CSS_BASE_URL` to the public `https://` URL, and set `TRUST_PROXY=true`.
- **Health check:** `GET /healthz` returns `200` when the node is up and its SPARQL endpoint responds, `503` otherwise. The image's built-in Docker `HEALTHCHECK` uses it.
- **CSS flags:** standard Community Solid Server flags such as `--workers` or `--config` can be passed after the image name.

---

## Configuration reference

The node is configured with environment variables: in `/etc/default/oxfordia-pod` (Debian), as container environment variables (Docker), or through Helm values (Kubernetes).

| Variable | Default | Description |
|---|---|---|
| `CSS_BASE_URL` | `http://localhost:3000/` | Public HTTPS URL of this node, with a trailing slash |
| `CSS_SPARQL_ENDPOINT` | none (required) | URL of the SPARQL endpoint that stores the node's data |
| `CSS_ROOT_FILE_PATH` | `/var/lib/oxfordia-pod/data` | Directory for internal node state (accounts, access-control lists) |
| `CSS_PORT` | `3000` | Port the server listens on |
| `TRUST_PROXY` | `false` | Set to `true` when the node runs behind a TLS-terminating reverse proxy |

Any other Community Solid Server `CSS_*` variable, such as `CSS_LOGGING_LEVEL` or `CSS_WORKERS`, is passed through as well. On Kubernetes, `app.baseUrl` and `triplestore.*` set `CSS_BASE_URL` and `CSS_SPARQL_ENDPOINT` for you; add others under `css.extraEnv`.

---

## Deploy the identity provider

Researchers and data administrators sign in with a WebID issued by an identity provider. The IDP ships as a separate package so that one IDP can serve your whole organization: one set of user accounts, many nodes. If your institution already runs an OXFORDIA IDP, skip this section.

The IDP needs its own public DNS name, for example `idp.example.edu`. It can run on the same server as a node.

```bash
curl -LO https://github.com/OXFORDIA-project/OXFORDIA-node/releases/latest/download/oxfordia-pod-idp_amd64.deb
sudo apt install ./oxfordia-pod-idp_amd64.deb

curl -LO https://github.com/OXFORDIA-project/OXFORDIA-node/releases/latest/download/oxfordia-pod-idp-init.sh
sudo bash oxfordia-pod-idp-init.sh
```

The init script asks for the IDP's public base URL and local port (default `3300`), installs and configures nginx, offers to set up a Let's Encrypt certificate, writes `/etc/default/oxfordia-pod-idp`, and starts the `oxfordia-pod-idp` service. Its log is at `/var/log/oxfordia-pod-idp/init.log`.

Check that it is reachable:

```bash
curl -fsSL https://idp.example.edu/.well-known/openid-configuration
```

The IDP can also run with Docker Compose behind Caddy; see [`packages/pod-idp`](https://github.com/OXFORDIA-project/OXFORDIA-node/tree/main/packages/pod-idp) in the source repository.

### Create accounts and client credentials

Each user, including the first administrator, sets up their account the same way:

1. Open `https://idp.example.edu/.account/login/password/register/` and register with an email and password.
2. On the account page, create a pod. This generates the user's WebID, for example `https://idp.example.edu/alice/profile/card#me`.
3. Researchers who will query from R also create **client credentials** for that WebID on the account page. The secret is shown only once; store it like a password.

The WebID is what data administrators add to Statistic Access Rules. The client credentials are what the R client uses to sign in (see [Query OXFORDIA](query.md#step-2-authenticate)).

!!! note "Restricting registration"
    Registration is open by default. If self-registration is too open for your institution, restrict access to `/.account/` with Community Solid Server authorization rules, or seed accounts in advance.

---

## Next steps

Once your node is running:

- [Check which plugins are installed](plugins/index.md)
- [Load data and configure access rules](provide-data.md)
