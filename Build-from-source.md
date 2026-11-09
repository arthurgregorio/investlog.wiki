# Build from source

Use this to run whatever is currently on `main` (or your own branch) as the packaged stack, before it is released. For day-to-day coding with hot reload, see [Local development](Local-development) instead.

## Prerequisites

- **Docker** with **Docker Compose v2**. The server image is built with Cloud Native Buildpacks through Gradle, which runs in Docker.
- **No JDK and no Node on the host.** The Gradle wrapper downloads its own toolchain, and the client is built inside its Dockerfile.

## Build and run

```bash
cd build-from-source

# 1. (optional) create your .env — the committed defaults already work
cp example.env .env

# 2. build both images
./build.sh           # Windows PowerShell: ./build.ps1

# 3. start the whole stack
docker compose up -d
```

Open **http://localhost:8081**. The first login is the same as in the [Quick start](Quick-start#first-login).

## What the build does

| Image | Built by | Tag |
|---|---|---|
| `investlog/server` | `./gradlew bootBuildImage` in `server/` — a layered Spring Boot jar on a JVM 25 image from BellSoft's Alpaquita (musl) Buildpacks builder | `SERVER_IMAGE_TAG` |
| `investlog/client` | `docker build` of `client/Dockerfile` — `npm ci` and `npm run build` on `node:24-alpine`, then the `dist/` folder copied into `nginx:alpine` with the proxy template | `CLIENT_IMAGE_TAG` |

`build-from-source/compose.yaml` is the same stack as the root `compose.yaml` (same container names, same network, same settings), except that it uses these locally built images instead of the Docker Hub ones. It reads `build-from-source/.env`.

## Settings

`build-from-source/example.env` holds every setting of the root `example.env` (see [Environment variables](Environment-variables)), plus the two image tags:

| Variable | Default | Purpose |
|---|---|---|
| `SERVER_IMAGE_TAG` | `latest` | Tag for the locally built `investlog/server` image |
| `CLIENT_IMAGE_TAG` | `latest` | Tag for the locally built `investlog/client` image |

To keep several builds side by side, set both tags (for example to a version) before running `build.sh`, then `docker compose up -d` from `build-from-source/`; Compose starts the images with the tags from the same `.env`.

The client shows its version from the `VITE_APP_VERSION` build argument, which defaults to `dev` for local builds; release images carry their tag (see [Releases & deployment](Releases-and-deployment)).

## Stopping

Run `docker compose down` from `build-from-source/` (see [Health, logs & reset](Health-logs-and-reset)). The database volume and the `investlog-postgres` container name are shared with the quick-start stack, so stop one before starting the other.
