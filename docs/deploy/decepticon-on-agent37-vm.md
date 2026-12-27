# Decepticon on a persistent agent37 VM

Run the whole stack on one always-on VM: the agent server, its databases, the
OpenShell gateway and the engagement sandboxes. The steps target
[agent37](https://www.agent37.com/docs/agents-api/vm-instances), but apply to
any persistent Linux VM with root and Docker.

> **Authorized use only.** Run Decepticon only against systems you own or have
> explicit written authorization to test. Give each operator a dedicated VM.

**Verification status:** the `.env` and gateway config below were generated with
these commands and rendered with `docker compose config`. The full stack has
not been started on an agent37 VM. agent37 details come from its documentation
as of 2026-12-27.

## Why one VM

Agent tools run through the OpenShell gateway, which creates sandbox containers
through the Docker socket. The host therefore needs a Docker daemon. A gVisor
chat sandbox without root, raw sockets or nested containers can run the agent
server, but not the engagement sandboxes.

Keep the server and gateway on the same VM. The server connects with
`ClientConfig::new(url)` in
[`server.rs`](../../runtime/quantum-agent/src/bin/server.rs) and supplies no
bearer token or client certificate. The SDK supports OIDC, edge JWT and mTLS,
but the server does not configure them, and it does not read
`DECEPTICON_OPENSHELL_BEARER_TOKEN`. A gateway on another host would have to
accept unauthenticated calls over the network. Splitting them safely needs a
code change first.

## 1. Create the VM

| | vCPU | RAM | Disk |
|---|---|---|---|
| Floor | 4 | 8 GB | 60 GB |
| Recommended | 4+ | 16 GB | 100 GB |

These are planning estimates, not measurements. Compose caps `langgraph` and
`sandbox` at 4 GB each, and `postgres` and `neo4j` at 2 GB each. Those limits
already total 12 GB, before LiteLLM, Skillogy, the gateway and each
engagement's own sandbox container. At 8 GB, run one engagement at a time. The
disk figures allow for building the images, including two Rust projects and a
Kali toolset.

Follow agent37's guides for [VM instances](https://www.agent37.com/docs/agents-api/vm-instances)
and [SSH access](https://www.agent37.com/docs/agents-api/ssh). For this stack:

- **Request `"type": "vm"`.** Default instances use gVisor and cannot run a
  Docker daemon. An existing instance cannot be converted.
- **Consider the `agent37-ubuntu` template.** It includes Docker and Compose,
  with Docker's data already on the persistent disk. Set the disk size
  explicitly, because the default is 12 GB.
- **Leave auto-sleep off.** It is off by default. Sleep would interrupt long
  runs.
- **Keep durable files under `$HOME`.** agent37 documents that disk as
  surviving stop, start, restart, update and resize.

Connect as root, then check the host:

```bash
ssh root@<INSTANCE_ID>.agent37.app

id -u                                    # 0
docker compose version                   # v2
docker info --format '{{.DockerRootDir}}'  # a path under $HOME on agent37
docker run --rm hello-world
```

Stop if any check fails. On another provider, install
[Docker Engine](https://docs.docker.com/engine/install/) first. This runbook
uses the Docker engine. For rootless Podman, see
[the engine comparison](openshell-gateway.md#engines).

The gateway holds the Docker socket. With a rootful daemon, that is equivalent
to root on the VM, which is another reason not to share it.

## 2. Configure the stack

```bash
cd "$HOME"
git clone https://github.com/BitterSecurity/Decepticon.git
cd Decepticon
git checkout <REVIEWED_COMMIT>
```

Use a commit from `main` that includes this runbook, not the v2.2.2 release.
That release predates the Rust agent server and the gateway service. The steps
below build every Decepticon image from the checkout, so the code and
configuration match.

Set a name for the engagement, using letters, digits, `.`, `_` or `-`. Then
create `.env`. This overwrites an existing `.env`, so run it only for a new
installation: the databases keep the passwords they were first started with.

```bash
export ENGAGEMENT=example-engagement

umask 077
cat > .env <<EOF
# Installation secrets
LITELLM_MASTER_KEY=sk-$(openssl rand -hex 32)
LITELLM_SALT_KEY=sk-$(openssl rand -hex 32)
POSTGRES_PASSWORD=$(openssl rand -hex 24)
NEO4J_PASSWORD=$(openssl rand -hex 32)
BHCE_POSTGRES_PASSWORD=$(openssl rand -hex 24)
BHCE_NEO4J_PASSWORD=$(openssl rand -hex 32)
BHCE_DEFAULT_ADMIN_PASSWORD=$(openssl rand -hex 24)
BHCE_JWT_SIGNING_KEY=$(openssl rand -hex 32)

# Model provider: replace the placeholder in an editor
ANTHROPIC_API_KEY=your-anthropic-key-here
DECEPTICON_AUTH_PRIORITY=anthropic_api
DECEPTICON_MODEL_PROFILE=eco

# Images built from this checkout
DECEPTICON_VERSION=local
DECEPTICON_STACK_NAME=
DECEPTICON_OPENSHELL_IMAGE=ghcr.io/bittersecurity/decepticon-sandbox:local

# Persistent paths and the active engagement
DECEPTICON_HOME=$HOME/.decepticon
DECEPTICON_RUNTIME_ENGAGEMENT=$ENGAGEMENT
DECEPTICON_ENGAGEMENT_WORKSPACE=$HOME/.decepticon/workspace/$ENGAGEMENT

# OpenShell gateway
DECEPTICON_OPENSHELL_ENDPOINT=openshell-gateway:8080
OPENSHELL_DATA_DIR=$HOME/.decepticon/openshell
OPENSHELL_GATEWAY_TOML=$HOME/.decepticon/openshell/gateway.toml
EOF
```

Edit `.env` to add your model key. For another provider, change the key and
`DECEPTICON_AUTH_PRIORITY` together; see [`.env.example`](../../.env.example)
and [Models](../models.md). The BHCE values are required even when BloodHound is
not used, because Compose checks every variable in the file.
`DECEPTICON_OPENSHELL_IMAGE` makes engagement sandboxes use the local build;
without it, the gateway falls back to the published `latest` image.

Keep `.env` readable only by its owner. Use a model key created for this VM,
with a spending limit. Never commit `.env` or copy it into an image. If you use
a secret store, write `.env` from it at deploy time.

### Model settings

Compose sets the server's model connection. Do not override the first three
values.

| Variable | In Compose |
|---|---|
| `DECEPTICON_QUANTUM_MODEL_BASE_URL` | Fixed: `http://litellm:4000/v1` |
| `DECEPTICON_QUANTUM_MODEL_KEY_FILE` | Fixed: a secret file containing `LITELLM_MASTER_KEY` |
| `DECEPTICON_QUANTUM_MODEL_ROUTE_MODE` | Fixed: `litellm` |
| `DECEPTICON_QUANTUM_MODEL` | Optional: one registered model for every role |

### Gateway endpoint

The right address depends on where the agent server runs:

| Agent server | `DECEPTICON_OPENSHELL_ENDPOINT` |
|---|---|
| Compose service (this runbook) | `openshell-gateway:8080` |
| Process running directly on the VM | `http://127.0.0.1:8080` |

Do not use `localhost` with the Compose service. Inside the `langgraph`
container it means that container, so the connection fails and the server does
not start. Both addresses stay on the VM.

A server run directly on the VM also needs its own model, Postgres and Neo4j
settings. See the [runtime README](../../runtime/quantum-agent/README.md).

## 3. Prepare the gateway

Create the gateway's config from the
[Docker template](../../containers/openshell/gateway.docker.toml):

```bash
mkdir -p "$HOME/.decepticon/openshell"
sed -e "s#/var/lib/openshell#$HOME/.decepticon/openshell#g" \
    -e 's#^allow_unauthenticated_users = false#allow_unauthenticated_users = true#' \
    containers/openshell/gateway.docker.toml \
    > "$HOME/.decepticon/openshell/gateway.toml"
```

This makes two changes:

- **Data directory.** Keys and gateway state move from `/var/lib/openshell` to
  the persistent disk.
- **Admission.** The template rejects calls without a user token, but this
  stack has no token issuer and the server sends none. Without this change,
  sandbox admission fails with `UNAUTHENTICATED`.

Every process on the VM and every container on `decepticon-net` can then use
the gateway. This is acceptable only on a single-operator VM with the gateway
port kept private. See the [security notes](openshell-gateway.md#security-notes).

You do not need to create certificates. The `openshell-gateway-init` service
runs `generate-certs` on first start and keeps existing keys. The gateway uses
the resulting JWT keys to authenticate sandbox supervisors, not users. The
template sets `disable_tls = true`, so gateway traffic is plaintext inside the
VM.

## 4. Prepare the engagement scope

```bash
mkdir -p "$HOME/.decepticon/workspace/$ENGAGEMENT/plan"
```

Save the reviewed scope as `plan/roe-authorized.json` in that engagement
directory. Its `engagement_name` should match `$ENGAGEMENT`, and it needs a
`machine_enforcement` block. Use the
[RoE example](../roe-provisioning.md#required-json-and-validation-boundary) and
[enforcement reference](../security/roe-machine-enforcement.md).

The agent server runs as UID 10001, so give it access to the workspace:

```bash
chown -R 10001:10001 "$HOME/.decepticon/workspace/$ENGAGEMENT"
```

## 5. Start and check

```bash
docker compose -f docker-compose.yml --profile openshell config --quiet
docker compose -f docker-compose.yml --profile openshell --profile cli build
docker compose -f docker-compose.yml --profile openshell up -d
docker compose -f docker-compose.yml --profile openshell ps -a
```

`config --quiet` prints nothing when the configuration is valid. The first
build is large; run it in `tmux` so that a dropped connection does not stop it.
`openshell-gateway-init` and `openshell-public-web-image` should exit with
code 0; the other services should be running.

```bash
curl -fsS http://127.0.0.1:28081/readyz   # gateway
curl -fsS http://127.0.0.1:2024/ok        # agent server
```

Use these Compose commands with this configuration. `make openshell-up` and
`decepticon start` generate their own gateway config and would replace the
paths set here.

## 6. Use the CLI over SSH

The CLI is an interactive terminal program with no web address. Connect to the
VM and run it there, inside `tmux` if you want it to survive a dropped
connection:

```bash
ssh -t root@<INSTANCE_ID>.agent37.app
cd "$HOME/Decepticon"
export ENGAGEMENT=example-engagement

docker compose -f docker-compose.yml --profile openshell --profile cli run --rm \
  -e DECEPTICON_ENGAGEMENT="$ENGAGEMENT" \
  -e DECEPTICON_WORKSPACE_PATH=/workspace \
  cli
```

On first use, import the reviewed scope in the CLI:

```text
/scope import plan/roe-authorized.json --confirm
```

The CLI runs as root and creates `plan/roe.json` readable only by its owner.
In a second SSH session, set `ENGAGEMENT` again, then restore the server's
access and check it before starting work:

```bash
cd "$HOME/Decepticon"
chown -R 10001:10001 "$HOME/.decepticon/workspace/$ENGAGEMENT"
docker compose -f docker-compose.yml exec langgraph test -r /workspace/plan/roe.json && echo readable
```

Back in the CLI, enter `/mode red`. OpenShell compiles the network policy from
`plan/roe.json` when it creates the sandbox. A missing or unconfigured scope
blocks execution.

For a different engagement, wait for active work to finish. Change
`DECEPTICON_RUNTIME_ENGAGEMENT` and `DECEPTICON_ENGAGEMENT_WORKSPACE` in `.env`,
then repeat steps 4 to 6. Do not widen an existing scope to cover new targets.

## Keep the VM private

Compose publishes its ports on the VM's `127.0.0.1` only. agent37 also offers
an HTTPS address for each VM port, protected by the workspace key unless you
make the port public.

- Never make a port used by this stack public, especially `8080` (gateway),
  `2024` (agent server) and `4000` (LiteLLM).
- Do not change the `127.0.0.1` port bindings to `0.0.0.0`.
- Treat agent37 API and SSH keys as administrator credentials. They are not
  limited to one instance: a workspace API key and a registered SSH key open
  every instance in the workspace. Use a separate workspace if other people
  should not reach this VM.

## Maintain it between engagements

- **Patch** the operating system and Docker, and review a newer Decepticon
  revision before upgrading, then rebuild the images. Keep the gateway, supervisor and sandbox runtime
  on the same OpenShell release.
- **Review access.** Remove unused SSH and API keys, and rotate the model key.
- **Archive and remove** engagement evidence according to its data-handling
  terms.
- **Watch disk space** with `df -h "$HOME"` and `docker system df`.
- **Back up** `$HOME/.decepticon`, `.env` and the database volumes before
  upgrades. Stop the stack first for a consistent copy, and protect the backup
  as you would the VM.

`postgres_data` and `neo4j_data` are Docker volumes, so they survive restarts
when Docker's data directory is on the persistent disk. To stop the stack and
keep them:

```bash
docker compose -f docker-compose.yml --profile openshell down
```

Adding `--volumes` deletes the databases.

## Troubleshooting

| Symptom | Check |
|---|---|
| `langgraph` reports `OpenShell gateway connection failed` | Set the endpoint to `openshell-gateway:8080`, then check `docker compose --profile openshell logs openshell-gateway` |
| `UNAUTHENTICATED` during admission | `allow_unauthenticated_users` in the generated `gateway.toml`, and `OPENSHELL_GATEWAY_TOML` in `.env` |
| Sandbox will not bind, or `roe.json` is missing | Repeat the ownership and readability check in step 6 |
| Image pull fails on an overlay filesystem | Move Docker's data directory under `$HOME`; see agent37's VM guide |
| Containers are killed | Compare `docker stats` and `free -h`, then resize the VM |
