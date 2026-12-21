# Set up Allura Memory for development

Use **64-bit Ubuntu 24.04** to follow the same Linux setup as the project's CI. On macOS or Windows, use an Ubuntu VM for the steps below. The persistent device client and its tests use Linux Secret Service. You can read the [code map](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/DEVELOPMENT.md#follow-a-change-through-the-code) on any platform.

| Goal | What you will see |
| --- | --- |
| [Check the source](#install-the-toolchain-and-check-the-source) | Unit tests, TypeScript checks, and lint complete in your checkout. |
| [Exercise the database and dashboard](#run-the-docker-backed-tests) | Browser and database tests exercise real components against a temporary PostgreSQL instance. |
| [Run an isolated instance](#run-an-isolated-instance) | A packaged service listens on loopback. Authorized users can open the dashboard and review a proposal. |

## Install the toolchain and check the source

Install the Linux packages used by the development and client tests.

```sh
sudo apt-get update
sudo apt-get install -y git curl ca-certificates tar unzip libsecret-tools gnome-keyring dbus-daemon libglib2.0-bin util-linux
```

Install **Node.js 24.19.0** for your architecture. If you use nvm, run `nvm install 24.19.0` and `nvm use 24.19.0`. With that Node installation active, install **Bun 1.3.14** using its bundled npm. Check both versions before cloning. [Node.js 24.19.0 downloads](https://nodejs.org/dist/v24.19.0/) · [Bun 1.3.14 release](https://github.com/oven-sh/bun/releases/tag/bun-v1.3.14)

```sh
npm install --global bun@1.3.14
node --version   # v24.19.0
bun --version    # 1.3.14
git clone --branch main https://github.com/Allura-Ecosystem/Allura_Memory.git
cd Allura_Memory/foundation
bun run check:toolchain
bun run install:frozen
bun run check
```

Run the remaining source commands from `foundation/`. A successful `check` exits zero after unit tests, TypeScript checks, and lint. If the toolchain check reports another version, inspect `command -v node` and `command -v bun` in the same shell. [Product development guide](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/DEVELOPMENT.md)

## Run the Docker-backed tests

Start from the checked source in `Allura_Memory/foundation/`. This path adds Docker, Chromium, and the embedding model to exercise the database and dashboard together.

### Install Docker Engine

If Docker is already running, skip to the verification commands below. For a **fresh Ubuntu host**, install Docker Engine from Docker's signed apt repository. For a host with an existing container runtime, check Docker's conflicting-package and upgrade guidance first. [Docker's Ubuntu installation guide](https://docs.docker.com/engine/install/ubuntu/)

```sh
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF_DOCKER
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF_DOCKER
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

Verify Docker **as the user who will run Bun**. The first command should show both Client and Server. The second downloads a small image, prints “Hello from Docker!” and removes its container. If you see a socket permission error, configure access using your machine's Docker policy. Membership in the Docker group grants root-level privileges. [Linux post-installation options](https://docs.docker.com/engine/install/linux-postinstall/)

```sh
docker version
docker run --rm hello-world
```

### Run the integration suite

The first run needs network access for Chromium, its Linux dependencies, the pinned public embedding model, and the PostgreSQL image. Use the Playwright CLI installed by the lockfile. The model preparation command runs CPU inference and reports 384 dimensions. Run it without model-service credentials.

```sh
node node_modules/@playwright/test/cli.js install --with-deps chromium
env -u HF_TOKEN -u HF_ACCESS_TOKEN bun scripts/prepare-model.ts
bun run test:db
```

The harness creates its own PostgreSQL 16.15 container, binds an available loopback port, runs the database and browser tests, then removes that container. A successful run exits zero after cleanup. It needs neither a Compose file nor a database URL from your environment. If browser startup fails, repeat the Playwright installation from the same checkout. If model loading fails, rerun preparation and check that it completed inference. [Docker test harness](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/scripts/test-db.ts) · [CI setup](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/.github/workflows/allura-ci.yml)

## Run an isolated instance

For a persistent dashboard, complete the [source setup](#install-the-toolchain-and-check-the-source) and [verify Docker](#install-docker-engine). You can go directly from there to packaging the application in `foundation/`. Each command prints the archive path, its SHA-256 digest, and the receipt path. Keep the output directory outside the source checkout.

```sh
mkdir -p "$HOME/.local/share/allura-dev"
artifact_dir=$(mktemp -d "$HOME/.local/share/allura-dev/instance.XXXXXX")
bun scripts/pack-core.ts "$artifact_dir"
bun scripts/pack-consumer.ts "$artifact_dir"
```

Verify and unpack the core archive from the fresh artifact directory. Keep the consumer archive for the client setup.

```sh
(
  set -eu
  cd "$artifact_dir"/allura-core-artifact-*
  node -e 'const r = require("./pack-receipt.json"); console.log(r.sha256 + "  " + require("node:path").basename(r.tarball))' | sha256sum --check -
  mkdir "$artifact_dir/core"
  tar -xzf allura-core-*.tar.gz -C "$artifact_dir/core"
)
cd "$artifact_dir/core"
bun run install:frozen
env -u HF_TOKEN -u HF_ACCESS_TOKEN bun run prepare:model
```

### Provision PostgreSQL with Docker

Use a new container and a new volume for this local development instance. First supply a unique, URL-safe owner password as `POSTGRES_PASSWORD` in your private shell environment and save it in your development secret store. Docker administrators can inspect a container's environment. This example uses the PostgreSQL image pinned by the project's test harness.

```sh
(
  set -eu
  : "${POSTGRES_PASSWORD:?Supply the development database owner password first}"
  if docker volume inspect allura-dev-pgdata >/dev/null 2>&1; then
    echo "Choose a new volume name for a fresh instance." >&2
    exit 1
  fi
  docker volume create allura-dev-pgdata
  docker run --detach --name allura-dev-postgres \
    --publish 127.0.0.1::5432 \
    --mount source=allura-dev-pgdata,target=/var/lib/postgresql/data \
    --env POSTGRES_DB=allura_dev --env POSTGRES_PASSWORD \
    postgres@sha256:721873c34ceb9f8d8fc265984940dc982404c105f19ad51be9fdc5970a6080ea
)
docker port allura-dev-postgres 5432/tcp
docker exec allura-dev-postgres pg_isready -h 127.0.0.1 -U postgres -d allura_dev
```

Use the printed loopback port in both database URLs. Wait for `accepting connections` before initializing. To pause and resume this database, use `docker stop allura-dev-postgres` and `docker start allura-dev-postgres`. Check the assigned port again after restart. The named volume retains the data.

### Initialize and open the dashboard

1. **Prepare your configuration.** From the extracted core directory, create `config.json` with the public HTTPS origin, identity-provider issuer, application audience, listening port, and trusted public verification keys for your isolated instance. Use the exact field names and formats in the core guide. [Core setup guide](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/core-package/README.md#install-and-initialize-a-new-empty-isolated-instance)
2. **Initialize the database.** With the empty PostgreSQL instance accepting connections, set `ALLURA_INIT_DATABASE_URL` to the private owner connection for `allura_dev` and `ALLURA_INIT_APP_PASSWORD` to a fresh 32-byte password encoded as 64 hex characters, then run `bun run init:empty` once. Use a new database and instance because initialization creates a restricted database role as well as the schema. Keep the test harness database disposable.
3. **Start the service.** Remove the initialization credentials. Supply `ALLURA_DATABASE_URL` for the restricted `allura_app` login, `ALLURA_CURSOR_KEY` (32 random bytes encoded as base64url), and your configuration for the HTTPS origin and identity provider. From the extracted core run `bun run start ./config.json`. Use the reported port and configured protocol to request `/health/live`. A running process returns `{"status":"up"}`.
4. **Try one review.** Once your operator has provisioned workspace membership and device access, open `/dashboard` through the configured origin. Capture a fictional policy note with an enrolled client, submit a proposal, and have a second authorized person approve it. From a client with approved-search access, look up the reviewed wording. The consumer guide covers the endpoint, credentials, and SDK, CLI, and MCP entry points. [Client setup](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/consumer-package/README.md) · [Illustrated walkthrough](https://github.com/Allura-Ecosystem/Allura_Memory#why-choose-allura)

The public repository distributes development source. Check the owning repository for current hosting, recovery, and release status before evaluating a deployment. [Project status](https://github.com/Allura-Ecosystem/Allura_Memory#project-status)
