# Install

Self-host **AI Workflow Automation by Transformaiton.com** with Docker Compose. This is the Community Edition of the open-source Activepieces project, packaged for a small business that wants the tool on a machine it controls.

The product interface says Activepieces. That name is the upstream project. This guide does not rename the Docker image or the packages.

The screenshots in [USAGE.md](USAGE.md) were taken on image `ghcr.io/activepieces/activepieces:0.94.0`, which is the tag pinned in this repository's `docker-compose.yml`.

## What you are installing

Four containers, from `docker-compose.yml` in this repository:

| Service | Image | Role |
| --- | --- | --- |
| `app` | `ghcr.io/activepieces/activepieces:0.94.0` | The website and the API, published on port 8080 |
| `worker` | the same image | Runs your flows |
| `postgres` | `pgvector/pgvector:0.8.0-pg14` | Flows, runs, users, and connection secrets |
| `redis` | `redis:7.0.7` | The job queue |

`AP_EDITION` is unset in the shipped `.env.example`. Unset means the Community Edition (`ce`). That is the edition this guide installs.

Your flows are stored in the Docker volume `postgres_data`, not in the git folder. Copying the folder does not copy the database. The secrets in `.env` are also outside that volume. Back up both.

## Requirements

- A machine with at least **2 vCPU** and **4 GB RAM**.
- **Several gigabytes** of free disk. The application image is about 500 MB. PostgreSQL, Redis, and run history need more. Run details are kept for 30 days by default.
- [Docker](https://docs.docker.com/get-docker/) with **Compose v2**. Check with `docker compose version`. The older `docker-compose` command will not do.
- `git` and `openssl`.
- On Windows, Docker Desktop using the WSL2 backend. Run every command in this guide inside the WSL terminal.

Outbound HTTPS is required to:

- pull `ghcr.io/activepieces/activepieces:0.94.0`
- pull `pgvector/pgvector:0.8.0-pg14` and `redis:7.0.7`
- load pieces from `https://cloud.activepieces.com/api/v1/pieces`
- load the template gallery from `https://cloud.activepieces.com/api/v1/flow-templates` (set in `.env.example` as `AP_TEMPLATES_SOURCE_URL`)

No API key is required to install. No license key is required for the Community Edition.

## Costs

- Community Edition software: no license fee. Terms are in the repository [LICENSE](../LICENSE).
- The computer: whatever you already pay your host. There is no per-flow fee in this edition.
- A connected app (mail, chat, an AI model, a spreadsheet): that vendor's own price, and only after you connect it.
- Enterprise features: a commercial license from Activepieces Inc. This guide does not enable them.

## 1. Get this repository

```bash
git clone https://github.com/Transformaiton/activepieces.git
cd activepieces
```

If you already have the folder, `cd` there and skip the clone.

## 2. Check the tools

```bash
docker compose version
openssl version
```

Both commands must print a version. Install the missing tool before you continue.

## 3. Generate the secrets

From the repository root:

```bash
sh tools/deploy.sh
```

The script copies `.env.example` to `.env` and fills the passwords and keys. It always prints a success line. If `openssl` is missing, the values can still be blank. Check:

```bash
grep -E '^(AP_ENCRYPTION_KEY|AP_JWT_SECRET|AP_POSTGRES_PASSWORD)=' .env
```

Each line must have a long value after the `=`. If any value is empty, install `openssl` and run `sh tools/deploy.sh` again.

What those three values are:

| Variable | Role |
| --- | --- |
| `AP_ENCRYPTION_KEY` | Encrypts connection secrets. 32 hex characters. Losing it makes saved connections unreadable, even from a database backup |
| `AP_JWT_SECRET` | Signs login tokens |
| `AP_POSTGRES_PASSWORD` | Password for the Postgres container. The app reads the same value |

`AP_API_KEY` is also filled. The Community Edition does not need you to set it by hand.

## 4. Set the public address

In `.env`, `AP_FRONTEND_URL` is the address browsers and other services use.

- On the same computer: leave `http://localhost:8080`.
- On a server: set the real address, for example `https://automation.example.com`.

Webhooks and app triggers are built from this address. A service on the internet cannot call `http://localhost:8080`.

Leave these hostnames as they are. They are the Docker service names:

```bash
AP_POSTGRES_HOST=postgres
AP_REDIS_HOST=redis
```

## 5. Size the worker for a small machine

Open `docker-compose.yml`. The `worker` service is set to `replicas: 5`. Five workers are more than a small machine with 4 GB of RAM wants. Set one replica, and give the worker an internal address for the app:

```yaml
worker:
  environment:
    - AP_CONTAINER_TYPE=WORKER
    - AP_FRONTEND_URL=http://app
  deploy:
    replicas: 1
```

`http://app` is the app container on the Docker network. It is only for the worker. The `AP_FRONTEND_URL` in `.env` stays as the address you typed in the browser.

Keep `app` and `worker` on the same image tag. This repository pins both to `ghcr.io/activepieces/activepieces:0.94.0`.

## 6. Decide about product analytics

`.env.example` sets `AP_TELEMETRY_ENABLED=true`. That is a starting value for product analytics (page views and a short list of product events). It is not the contents of your flows.

To opt out before the first start, set:

```bash
AP_TELEMETRY_ENABLED=false
```

After the first start, the switch that matters is in the product: **Platform Admin → Account → Configurations**. The same screen lists the events. Changing the variable later does not override a setting that already exists.

## 7. Leave the edition on Community

Do not add `AP_EDITION=ee` unless Activepieces Inc. has issued you a commercial license and you intend to run the enterprise code.

The enterprise code lives in `packages/ee/` and `packages/server/api/src/app/ee`. Its license is [packages/ee/LICENSE](../packages/ee/LICENSE). Production use needs a valid license from Activepieces Inc. for the correct number of seats. Terms: [https://activepieces.com/terms](https://activepieces.com/terms). License questions: [sales@activepieces.com](mailto:sales@activepieces.com).

If you do set `AP_EDITION=ee` under a valid license, also set `AP_EXECUTION_MODE=SANDBOX_CODE_ONLY`. The shipped value `UNSANDBOXED` is rejected at startup when the edition is `ee`, and the app container restarts in a loop. The Community Edition accepts `UNSANDBOXED`, which is the value `.env.example` ships.

## 8. Start the stack

```bash
docker compose -p activepieces up -d
```

The first start downloads the images. Wait until the app answers:

```bash
docker compose -p activepieces ps
curl http://localhost:8080/api/v1/health
```

You want the app, Postgres, Redis, and the worker listed as running, and a body of:

```json
{"status":"Healthy"}
```

If you changed the host port, use that port in the `curl` URL.

## 9. Open it

Go to [http://localhost:8080](http://localhost:8080), or `http://<server>:<port>` if the machine is remote.

Create the first account. That account is the platform administrator. There is no default username or password. The next steps are in [USAGE.md](USAGE.md).

![The first screen. Create the administrator account here. The fields start empty.](images/sign-up.png)

## 10. Back up the two things that matter

Back up `.env` as soon as the stack is up. Store a copy off the machine.

```bash
cp .env ~/activepieces.env.backup
```

Back up the database:

```bash
docker compose -p activepieces exec postgres pg_dump -U postgres activepieces > backup.sql
```

If Postgres asks for a password, use `AP_POSTGRES_PASSWORD` from `.env`.

Restore later with a file you trust, into an empty database, using `psql`. Practice the restore once on a spare machine before you need it.

## Upgrade

1. Read the breaking-change notes for the version you are moving to. The notes that shipped with this repository are in `docs/install/reference/breaking-changes.mdx`. A newer image can add notes that are not in this folder yet. The upstream history is at [https://github.com/activepieces/activepieces](https://github.com/activepieces/activepieces).
2. Back up `.env` and the database, as above.
3. In `docker-compose.yml`, change the tag on **both** `app` and `worker` to the same new tag. Example: `ghcr.io/activepieces/activepieces:0.94.0` becomes the tag you chose. Keep the image name `ghcr.io/activepieces/activepieces`.
4. Apply it:

```bash
docker compose -p activepieces pull
docker compose -p activepieces up -d
curl http://localhost:8080/api/v1/health
```

A worker on a different version from the app will sit idle. Matching tags avoid that.

## Stop and uninstall

Stop the containers and keep the database volume and `.env`:

```bash
docker compose -p activepieces down
```

Start again later with `docker compose -p activepieces up -d`.

Delete the containers **and** the database volume. This erases flows, runs, and users. `.env` remains on disk until you delete it yourself.

```bash
docker compose -p activepieces down -v
```

## Troubleshooting

### `docker compose` fails immediately

```bash
docker compose version
```

If that errors, install Compose v2. A binary named `docker-compose` (with a hyphen) is the old tool.

### Port 8080 is already in use

In `docker-compose.yml`, change the app port mapping. Only the left number is the host port:

```yaml
ports:
  - '8090:80'
```

Set `AP_FRONTEND_URL` in `.env` to `http://localhost:8090` (or your real host and the same port). Then:

```bash
docker compose -p activepieces up -d
```

Leave the right-hand port at `80`. That is the port inside the container.

### The app container restarts

```bash
docker compose -p activepieces logs app | grep -i "failed to start"
```

A common cause is `AP_EDITION=ee` together with `AP_EXECUTION_MODE=UNSANDBOXED`. On the Community Edition, remove `AP_EDITION` or set `AP_EDITION=ce`. On a licensed enterprise install, set `AP_EXECUTION_MODE=SANDBOX_CODE_ONLY`.

Also confirm `AP_ENCRYPTION_KEY` and `AP_JWT_SECRET` are non-empty.

### The health URL never answers

```bash
docker compose -p activepieces ps
docker compose -p activepieces logs -f app
```

Give the first start a minute after the images finish downloading. Postgres has to accept connections before the app can finish booting.

### The Workers page is empty

```bash
docker compose -p activepieces logs worker | grep -i socket
```

Repeated socket errors mean the worker cannot see the app. `AP_FRONTEND_URL` on the **worker** must be `http://app`, as in step 5. The value in `.env` is the public URL and must stay that way.

### Pieces or templates do not load

The machine must open HTTPS to `https://cloud.activepieces.com`. A fully offline machine can still run flows you already built. It cannot fetch new pieces or the template gallery.

### Webhooks never fire

`AP_FRONTEND_URL` must be reachable by the service that sends the webhook. Restart after you change it:

```bash
docker compose -p activepieces up -d
```

### I forgot the administrator password

Mail is not configured, so the product cannot email you a reset. You can set a new password directly in Postgres. Generate a bcrypt hash of the new password with cost factor 10 (any trusted bcrypt tool you already use). Then:

```bash
docker compose -p activepieces exec postgres psql -U postgres -d activepieces
```

```sql
UPDATE public.user_identity
SET password = 'HASH_PASSWORD'
WHERE email = 'you@example.com';
```

Use the email you signed up with. Replace `HASH_PASSWORD` with the bcrypt string. Quit `psql` with `\q`, then sign in with the new password.

### I lost `AP_ENCRYPTION_KEY`

The database can still hold your flows. Connections that were saved with the old key cannot be decrypted. Create the connections again after you generate a new key, and protect the new `.env`.

## Where to go next

Create the sample flow in [USAGE.md](USAGE.md).

Support for this package: [info@transformaiton.com](mailto:info@transformaiton.com), [https://transformaiton.com/](https://transformaiton.com/).

Transformaiton.com is not affiliated with or endorsed by Activepieces Inc.
