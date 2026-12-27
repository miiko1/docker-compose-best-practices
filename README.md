# Docker Compose stack: best practices and reusable template

A checklist, a complete reusable stack template (app + PostgreSQL), and the
host-level gotchas that only show up in production. Targets **Docker Compose v2
on Linux, single host** — the deployment shape used by this project's homelab
(a Docker host running ~30 Compose stacks behind a reverse proxy), but nothing
here is homelab-specific.

## Scope

Use a current Compose release for security and bug fixes; **Compose 2.22.0 or
later** is required for `develop.watch`. The examples use an application plus
PostgreSQL; replace image names, ports, health checks, watch paths, and resource
limits with values for your application.

A Compose file alone is not production readiness. You still need TLS and
firewall configuration, host patching, image scanning, monitoring, secret
rotation, tested backups, and a rollback procedure. Swarm and Kubernetes have
different deployment and secret semantics.

## Best-practice checklist

1. **Make deployments reproducible.** Omit the obsolete top-level `version:`
   field. Set a top-level `name:` so project/container/volume names are
   deterministic regardless of directory. Avoid fixed `container_name` values.
   Pin image tags or immutable digests — never `:latest`; treat digest bumps as
   reviewed code changes.
2. **Validate before applying.** `docker compose -f <file> config -q` — and read
   the resolved output; interpolation and override merges happen there, not in
   the files.
3. **Keep the base file production-safe.** Put local builds, source sync, and
   debug conveniences in `compose.dev.yaml` (or `compose.override.yaml`, which
   auto-merges). Merge semantics: mappings merge, scalars replace, sequences
   append; `!reset`/`!override` give explicit control.
4. **Share repeated fragments with YAML anchors** (`x-logging: &logging ...`)
   rather than duplicating blocks. Use `profiles:` to keep dev-only/one-shot
   services out of the default `up`.
5. **Separate configuration from secrets.** `.env` files drive Compose
   interpolation; they are NOT injected into containers. Pass what each service
   needs via `environment:` or `env_file:`, and grant secrets only to services
   that need them.
6. **Escape dollar signs deliberately.** Compose interpolates single `$`, so a
   variable meant for the *container's* shell must be written `$$VAR` — in
   health checks, commands, and environment values alike.
7. **Use least privilege.** Small multi-stage images, non-root `user:`, dropped
   capabilities, read-only root filesystem with a small `tmpfs` where the
   application allows. No `privileged`, host networking, or broad host bind
   mounts without a documented need. Expose the minimum devices — a GPU stack
   needs only its `/dev/kfd` + `/dev/dri` and the right `group_add`.
8. **Expose only what is necessary.** Service names for internal DNS. Databases
   off host ports, on an internal network. Bind app ports to localhost when a
   same-host reverse proxy provides external access; if you do publish on all
   interfaces, keep a port convention so collisions are visible at review time.
9. **Model readiness, not just startup.** Every long-running service gets a
   health check that probes what dependents actually care about (HTTP
   `/health`, `pg_isready`, `redis-cli ping`) — not "port open". A probe that
   always passes is worse than none. `depends_on` alone only waits for *start*:
   gate on `condition: service_healthy` for datastores and
   `service_completed_successfully` for one-shot migration jobs.
10. **Keep health-check knobs coherent.** `timeout` ≤ `interval`; generous
    `start_period` for slow starters (databases, model servers); `retries` sets
    how many consecutive failures mark unhealthy. `CMD` exec-form when no shell
    or variables are needed; `CMD-SHELL` for pipes and `$$` expansion.
11. **Pair health with a restart policy — health alone restarts nothing.** See
    [Restart semantics](#restart-semantics) below; the nesting pitfall there
    silently disables the whole policy.
12. **Preserve and protect data.** Named volumes for persistent state (declared
    in the top-level `volumes:` section); volume lifecycle separate from deploy;
    tested backup *and restore*; `docker compose down -v` is never routine.
13. **Bound resources and logs.** CPU/memory/PID limits from measurement; log
    rotation or forwarding configured in Compose (`logging:` driver options);
    structured logs to stdout/stderr.
14. **Handle lifecycle deliberately.** `init: true` for PID 1 signal/zombie
    hygiene; `stop_grace_period` sized to the service's real shutdown time;
    migrations as controlled one-shot operations, never a service that exits in
    `up`.
15. **Verify with real requests.** After `up`, check health endpoints *and* make
    at least one real request through the full path before declaring success.

## Suggested project layout

```text
project/
├── compose.yaml            # production base
├── compose.dev.yaml        # local dev override (build, watch, debug)
├── compose.production.yaml # prod-only adjustments (optional)
├── .env.example            # committed; real .env is gitignored
├── .gitignore
├── .dockerignore
├── Dockerfile
└── (app source)
```

## `compose.yaml`

```yaml
# Compose v2: do not add the obsolete top-level "version:" field.
name: myapp

x-default-logging: &default-logging
  driver: local
  options:
    max-size: "10m"
    max-file: "3"

services:
  app:
    # Development fallback; production requires an approved immutable reference.
    image: ${APP_IMAGE:-myapp:local}
    restart: unless-stopped
    init: true

    # Ensure the image supports this UID/GID and that it owns required writable
    # paths. Create a matching user if the application needs named-user lookups.
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true

    # Defaults to local-only access. Use a same-host reverse proxy for public TLS.
    ports:
      - "${APP_BIND:-127.0.0.1}:${APP_PORT:-8080}:8080"

    environment:
      APP_ENV: ${APP_ENV:-development}
      LOG_LEVEL: ${LOG_LEVEL:-info}
      DB_HOST: db
      DB_PORT: "5432"
      DB_NAME: ${POSTGRES_DB:-app}
      # Defaults match the local initialization role; use a separate role in prod.
      DB_USER: ${APP_DB_USER:-app}
      # Your application must implement reading this file.
      DB_PASSWORD_FILE: /run/secrets/app_db_password

    secrets:
      - app_db_password

    depends_on:
      db:
        condition: service_healthy
        restart: true

    # Replace with an executable included in your image. It must test real
    # readiness, exit 0 on success and non-zero on failure, and finish quickly.
    healthcheck:
      test: ["CMD", "/app/healthcheck"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

    stop_grace_period: 30s
    networks:
      - edge
      - data
    logging: *default-logging

  db:
    # Use a major tag for local development only; pin an exact version/digest in prod.
    image: ${POSTGRES_IMAGE:-postgres:18}
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-app}
      POSTGRES_USER: ${POSTGRES_USER:-app}
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - type: volume
        source: db_data
        # PostgreSQL 18+ uses a major-version-specific PGDATA below this mount.
        # For PostgreSQL 17 and earlier, target /var/lib/postgresql/data instead.
        target: /var/lib/postgresql
    healthcheck:
      # $$ passes $VAR through Compose so PostgreSQL evaluates it at runtime.
      test: ["CMD-SHELL", "pg_isready -U \"$${POSTGRES_USER}\" -d \"$${POSTGRES_DB}\""]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    # Example only: tune this to measured checkpoint and shutdown duration.
    stop_grace_period: 60s
    networks:
      - data
    # Intentionally no host "ports:" entry for PostgreSQL.
    logging: *default-logging

volumes:
  db_data:

networks:
  edge:
  data:
    internal: true

secrets:
  db_password:
    file: ${DB_PASSWORD_FILE:-./secrets/db_password.txt}
  app_db_password:
    # Local development shares the password file; use a distinct file in prod.
    file: ${APP_DB_PASSWORD_FILE:-./secrets/db_password.txt}
```

The volume target follows the [PostgreSQL image's PostgreSQL 18+ layout](https://hub.docker.com/_/postgres#pgdata): `PGDATA` is `/var/lib/postgresql/18/docker` for PostgreSQL 18, while the volume is mounted at `/var/lib/postgresql`. PostgreSQL 17 and earlier use `/var/lib/postgresql/data` instead. Do not point a different PostgreSQL major version at an existing data directory and treat it as an in-place upgrade; back up the database and follow the image's `pg_upgrade` guidance.

The [official image](https://hub.docker.com/_/postgres#postgres_user) creates `POSTGRES_USER` as a **superuser**. The local defaults reuse that initialization role and password file so the example needs no separate provisioning script. Before production use, provision a separate least-privileged application role, grant only the privileges it needs, and set `APP_DB_USER` and `APP_DB_PASSWORD_FILE` to that role and its distinct secret. Use separate migration and runtime roles where practical. The two Compose secrets have independent names so production can grant the application and database different files without changing the service definitions.

## `compose.dev.yaml`

```yaml
services:
  app:
    build:
      context: .
      target: development
    image: myapp:local
    restart: "no"
    read_only: false
    environment:
      APP_ENV: development
      LOG_LEVEL: debug
    develop:
      watch:
        # Adapt these paths to your repository/image. The container user must
        # be able to write to the sync target; set ownership in the dev image.
        - action: sync
          path: ./src
          target: /app/src
        - action: rebuild
          path: ./Dockerfile
        # Also add dependency manifests/lockfiles that require a rebuild.
```

Run development explicitly with both files so a conventionally named override cannot accidentally weaken a production deployment. Compose Watch also requires `stat`, `mkdir`, and `rmdir` in the development image, and its sync target must be writable by the container user.

## `compose.production.yaml`

```yaml
services:
  app:
    # Example: registry.example.com/myapp@sha256:<64-character-digest>
    image: ${APP_IMAGE:?Set APP_IMAGE to an approved immutable image reference}
    pull_policy: always
    restart: always
    environment:
      APP_ENV: production
      LOG_LEVEL: info
    deploy:
      resources:
        limits:
          cpus: "1.00"
          memory: 512M
          pids: 200

  db:
    # Pin the reviewed PostgreSQL patch version or, preferably, digest.
    image: ${POSTGRES_IMAGE:?Set POSTGRES_IMAGE to an approved pinned image}
    pull_policy: always
    restart: always
    deploy:
      resources:
        limits:
          cpus: "2.00"
          memory: 1G
          pids: 300
```

The resource values are examples, not recommendations for every workload. Measure normal and peak behavior before setting them; an overly low memory limit can cause out-of-memory kills. Do not add replicas blindly: stateful services, fixed host ports, session handling, and reverse-proxy configuration all affect whether scaling is safe.

## `.env.example`

Commit only safe example values.

```dotenv
# Local development defaults
APP_IMAGE=myapp:local
POSTGRES_IMAGE=postgres:18
APP_BIND=127.0.0.1
APP_PORT=8080
APP_ENV=development
LOG_LEVEL=debug
POSTGRES_DB=app
POSTGRES_USER=app
DB_PASSWORD_FILE=./secrets/db_password.txt
# Local defaults share the initialization role and password file.
APP_DB_USER=app
APP_DB_PASSWORD_FILE=./secrets/db_password.txt
```

Use a separate, protected `.env.production` for deployment. It should set at least:

```dotenv
APP_IMAGE=registry.example.com/myapp@sha256:REPLACE_WITH_REVIEWED_DIGEST
POSTGRES_IMAGE=postgres:18@sha256:REPLACE_WITH_REVIEWED_DIGEST
APP_BIND=127.0.0.1
APP_PORT=8080
POSTGRES_DB=app
POSTGRES_USER=postgres
DB_PASSWORD_FILE=/secure/path/postgres_password.txt
# Provision this least-privileged role before deployment; initialization does not create it.
APP_DB_USER=app_runtime
APP_DB_PASSWORD_FILE=/secure/path/app_runtime_password.txt
```

Changing `POSTGRES_USER`, `POSTGRES_DB`, `APP_DB_USER`, or a password file does not create roles or rotate credentials in an already initialized PostgreSQL volume. The PostgreSQL image's initialization variables primarily affect a new, empty data directory; the application variables only tell the application what to use. Provision and rotate roles separately, then update the relevant secrets and restart or recreate their consumers.

## `.gitignore`

```gitignore
.env
.env.*
!.env.example
secrets/
```

## `.dockerignore`

```dockerignore
.git
.env
.env.*
secrets/
```

Add language-specific caches, test output, local data, and other files that are not needed in the build context. Do not bake secret files into an image.

## Setup and validation

```bash
# 1. Create local configuration and a development-only database password.
cp .env.example .env
umask 077
mkdir -p secrets
openssl rand -base64 32 > secrets/db_password.txt

# File-backed secrets are bind mounts. For this rootful local-Docker example,
# let the app's UID/GID own the file; the PostgreSQL entrypoint starts as root.
# Adapt ownership to your container users and rootful/rootless Docker setup.
sudo chown 10001:10001 secrets/db_password.txt
sudo chmod 0400 secrets/db_password.txt

# 2. Update the app health-check command and development watch paths.

# 3. Inspect the fully merged/interpolated development model.

docker compose -f compose.yaml -f compose.dev.yaml config

# 4. Start local development with build and file watching.

docker compose -f compose.yaml -f compose.dev.yaml up --build --watch
```

For production:

```bash
# Validate and inspect the resolved model before pulling or changing services.

docker compose \
--env-file .env.production \
-f compose.yaml -f compose.production.yaml \
config

docker compose \
--env-file .env.production \
-f compose.yaml -f compose.production.yaml \
pull

# Adjust the timeout to the slowest expected startup; avoid waiting forever.
docker compose \
--env-file .env.production \
-f compose.yaml -f compose.production.yaml \
up -d --wait --wait-timeout 120

docker compose \
--env-file .env.production \
-f compose.yaml -f compose.production.yaml \
ps

# Remove containers/networks only when intended. Do not routinely add -v:

# -v deletes named volumes declared by this Compose project, including db_data.

docker compose \
--env-file .env.production \
-f compose.yaml -f compose.production.yaml \
down
```

## Restart semantics

The `restart:` policy is where silent misconfiguration lives. Know the four
values:

| Value | Behavior |
| --- | --- |
| `no` (default) | Never restarts. |
| `always` | Restarts on any exit, and on host reboot — even a container you manually `docker stop`ped comes back once Docker restarts. |
| `unless-stopped` | `always`, except a manually stopped container stays down across reboots. Right default for long-running services. |
| `on-failure` | Restarts only on non-zero exit; combine with `max_attempts`. Never auto-starts with Docker. |

Two pitfalls:

- **Nesting kills the policy silently.** `restart:` must be indented at service
  level. Nested under `environment:` (or any other mapping) it is silently
  ignored — no warning, no error. Verify with `docker compose config`.
- **Health status does not trigger restarts in plain Compose.** Unhealthy is a
  status, not an event. If you need "restart when wedged", you need an external
  watchdog (a cron `docker restart $(docker ps -f health=unhealthy -q)` or
  similar), or an orchestrator. Applications must still use timeouts, retries
  with backoff, and reconnection logic.

Auto-start alternative: a systemd unit (`After=`/`Requires=docker.service`,
`ExecStartPre` stop/rm/pull, `ExecStart` docker run) — useful for rootless
Docker/Podman, but `restart:` in Compose is simpler where available.

## Database and one-shot patterns

- **Init scripts run only on first init** with an empty data dir. Postgres/
  MySQL/MariaDB/Mongo images execute `/docker-entrypoint-initdb.d/*.sh` and
  import `*.sql`/`*.sql.gz` — wipe the volume to re-trigger.
- `POSTGRES_USER`/`POSTGRES_DB`/`POSTGRES_PASSWORD` (and the MYSQL_* trio)
  create db+user at init. For throwaway stacks, `MYSQL_RANDOM_ROOT_PASSWORD: 1`.
- **One-shot work:** `docker compose run --rm <service>` — never put a
  short-lived image in `up` (it exits immediately and, with `restart:`, loops).
  Migrations: a one-shot job gated with
  `condition: service_completed_successfully`.
- **Backups via the container's own client,** shell form keeps passwords out of
  the command line:

  ```bash
  docker exec db sh -c 'exec pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' | gzip > db.sql.gz
  ```

  For repeatable backups, a dedicated one-shot service in a second compose file:
  `docker compose -f compose.yaml -f compose.backup.yml run --rm backup`.
- Replication is often just a command override: Redis replica =
  `command: redis-server --replicaof master 6379`.

## Compose file conventions recap

- Filename `compose.yaml` (Compose Spec); no top-level `version:`.
- Top-level `name:` for deterministic project names.
- Named volumes must be declared top-level (empty is fine: `db_data:`); the real
  path is `/var/lib/docker/volumes/<project>_<name>/_data`.
- Bind paths are relative to the compose file; `~` works for home. Don't mix
  files and directories at the same mount target. On SELinux hosts add `:z`.
- Single-file config mounts (`./my.cnf:/etc/app/conf.d/my.cnf:ro`) are the clean
  way to override app config without rebuilding.
- Log rotation belongs in the file, not in cron:

  ```yaml
  logging:
    driver: json-file
    options:
      max-size: "50m"
      max-file: "3"
  ```

## Debugging workflow

1. `docker compose up` (no `-d`) — stream all container logs to the console.
2. `docker compose logs <service>` / `docker logs <container>` — one service.
3. `docker ps` — spot exited/crash-looping containers.
4. `docker exec -it <container> /bin/sh` — look inside.
5. `docker compose config` — the fully merged, interpolated model; also the
   validation step. When behavior surprises you, diff it against what you
   expect before touching anything.

## Compose vs stack deploy

- `docker compose` manages containers directly — the right default for
  single-host work.
- `docker stack deploy` runs the same file as Swarm *services* (needs
  `docker swarm init` once, even for one node): no stop/start (only `stack rm`),
  `restart:` ignored in favor of `deploy.restart_policy`, volumes preserved
  across deploys. Reach for it only when scaling across hosts matters.
- Always the v2 `docker compose` subcommand, never legacy v1 `docker-compose`.

## Experiment discipline

Before editing a live compose file: copy it aside (`compose.yaml.orig` or a
dated experiment directory) and keep the known-good version. Apply with the
smallest safe restart (`down` / `up -d`), verify health endpoint **and** a real
request, and record hypothesis → diff → result → rollback. One change per
experiment.

## Production review questions

- Are all application and third-party images approved, scanned, and pinned? Is there a controlled update and rollback process?
- Does every container run with the minimum user, capabilities, filesystem access, devices, and network access it needs?
- Are secrets injected only into services that require them, excluded from source/build contexts, readable only by intended users, and rotatable?
- Has the example PostgreSQL superuser been replaced for application access by a separate least-privileged role and secret? Are major-version upgrades planned and tested separately from routine deployments?
- Does each health check test actual readiness without creating excessive load or depending on an external service that could cause cascading failure?
- Does the application reconnect after database/network failures instead of relying only on startup ordering?
- Are persistent volumes covered by encrypted, off-host backups with tested restores and retention?
- Are CPU, memory, PID, disk, and log usage bounded and monitored? Are alerts actionable?
- Are graceful shutdown, database migrations, deployment, rollback, and disaster recovery rehearsed?
- Are TLS, firewall rules, host hardening, audit logging, and operating-system updates handled outside Compose?
- Has the final `docker compose config` output been reviewed, including all overrides and remote references?

## Troubleshooting

Real failure modes seen running this template in production:

- **`restart:` silently ignored.** It must be at service level. Nested under
  `environment:` (or any other mapping) Compose accepts it and never applies it.
- **Config edits not taking effect.** `sed -i` (and most atomic-save editors) replace a
  bind-mounted file's inode; the container keeps seeing the old file. Edit bind-mounted
  configs in place (`cat > file` / `tee`), then restart the container — and verify the
  edit *from inside the container*, not just on the host.
- **Health check passes but the service is useless.** A port-open probe reports healthy
  before the app can serve. Probe real readiness (an HTTP health endpoint, `pg_isready`,
  etc.), keep `timeout <= interval`, and give slow starters (databases, model servers) a
  generous `start_period`. Note some app health endpoints lie or 404 — probe them once
  before trusting them in a health check.
- **`depends_on` without `condition` only orders startup.** A dependency being *started*
  is not the same as it being *ready*; use `condition: service_healthy` for real
  dependencies and `service_completed_successfully` for one-shot jobs. And remember an
  `unhealthy` status alone does not make plain Compose restart a container.
- **Data gone after "cleanup".** `docker compose down -v` deletes the project's named
  volumes. Never use `-v` as routine cleanup; inspect with `docker volume ls` first.
- **Secrets leaking via `docker inspect` / `docker exec env`.** Anything passed through
  `environment:` is readable by anyone with Docker API access. Prefer file-backed
  secrets (`_FILE`-style env vars where the image supports them, or `secrets:`) for real
  credentials.
- **Variables "missing" in the container.** The root `.env` file only interpolates the
  Compose file; it is not injected into containers. Pass what each service needs via
  `environment:` or `env_file:`.
- **`:latest` drift.** Two deploys of the same file pull different code. Pin tags or
  digests; treat bumps as reviewed changes.

## Official references

### Compose model, configuration, and development

- [Compose version and project name](https://docs.docker.com/reference/compose-file/version-and-name/)
- [Use Compose in production](https://docs.docker.com/compose/how-tos/production/)
- [Merge Compose files](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
- [Compose `include` reference](https://docs.docker.com/reference/compose-file/include/)
- [Compose file watch](https://docs.docker.com/compose/how-tos/file-watch/)
- [Environment-variable best practices](https://docs.docker.com/compose/how-tos/environment-variables/best-practices/)
- [Variable interpolation and `.env` files](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)
- [`docker compose config`](https://docs.docker.com/reference/cli/docker/compose/config/)
- [`docker compose up`, including `--wait` and `--watch`](https://docs.docker.com/reference/cli/docker/compose/up/)

### Security, secrets, and networking

- [Manage secrets securely in Docker Compose](https://docs.docker.com/compose/how-tos/use-secrets/)
- [Compose container specification: `secrets`, `user`, `read_only`, `tmpfs`, `security_opt`, and shutdown settings](https://docs.docker.com/reference/compose-file/container-spec/)
- [Compose services: `container_name`, `pull_policy`, and `restart`](https://docs.docker.com/reference/compose-file/services/)
- [Networking in Compose, including internal networks](https://docs.docker.com/compose/how-tos/networking/)
- [Compose trust model and remote-reference pinning](https://docs.docker.com/compose/trust-model/)
- [Dockerfile building best practices: multi-stage builds, pinning, `.dockerignore`, and non-root users](https://docs.docker.com/build/building/best-practices/)

### Health, resources, logs, lifecycle, and storage

- [Control startup and shutdown order](https://docs.docker.com/compose/how-tos/startup-order/)
- [Compose health-check reference](https://docs.docker.com/reference/compose-file/workload-spec/#healthcheck)
- [Docker restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/#use-a-restart-policy)
- [Compose Deploy Specification: resource limits](https://docs.docker.com/reference/compose-file/deploy/#resources)
- [Local file logging driver and rotation options](https://docs.docker.com/engine/logging/drivers/local/)
- [Docker volumes, lifecycle, backup, and restore](https://docs.docker.com/engine/storage/volumes/)
- [`docker compose down` and volume removal](https://docs.docker.com/reference/cli/docker/compose/down/)
- [PostgreSQL official image: initialization, secrets, `PGDATA`, and major upgrades](https://hub.docker.com/_/postgres)
