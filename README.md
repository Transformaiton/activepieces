# AI Workflow Automation by Transformaiton.com

based on the open-source Activepieces project

A self-hosted tool for small businesses that need repeatable work done the same way every time: a weekday morning note, a form that becomes a task, a webhook that files an order, an approval that waits for a person. You run it on a computer you control, with Docker Compose. The Community Edition has no software license fee.

Transformaiton.com is an AI consultancy for small businesses. We share this tool with our customers. The application itself is the open-source Activepieces project. The screens on this page still say Activepieces, because this copy does not change the product code, the Docker image name, or the package names.

These pictures are from a real local run of the Community Edition image `ghcr.io/activepieces/activepieces:0.94.0`. The account is a sample (`Sam Rivera`, `sam.rivera@example.com`). The flow uses a schedule and a short script. No paid API key was used.

![Create your account. The first person to sign up becomes the administrator. The form starts empty.](docs/images/sign-up.png)

![The flow builder. Morning shop note runs every weekday and has a tested Code step.](docs/images/flow-builder.png)

![The automations list after publishing. The flow is on and scheduled Monday to Friday at 12 AM UTC.](docs/images/automations-list.png)

## What it does

You build a **flow** on a dotted canvas.

- A **trigger** starts the flow. A schedule, a webhook, or an event from an app you connect.
- **Steps** run after the trigger. Send a message, write a row, call an HTTP API, or run a short TypeScript snippet.
- **Publish** makes the current draft the live version. Until you publish, the previous live version keeps running.
- **Runs** record what each step received and returned, so you can see why a flow failed.

The Community Edition includes the builder, schedules, webhooks, branches, loops, a code step, tables, and hundreds of app connections called **pieces**. Pieces are installed from the public catalog when you add them. Connecting Gmail, Slack, OpenAI, or a similar app uses *your* account with that service.

The product stores flows, runs, and connection secrets in PostgreSQL. Redis is the job queue. Workers run the flows. The web app and the API are the same image, started with a different role.

## Small-business use cases

| Job | How a flow does it | Extra account |
| --- | --- | --- |
| Weekday opening note | A schedule runs a code step, or reads a sheet, and produces a short summary | None for a code-only note. A sheet or inbox needs that app's login |
| New lead from a form | A webhook or a form trigger adds a table row or creates a task | The form tool, if the trigger is not a plain webhook |
| "Tell the team" | A step posts to chat when an order or a booking arrives | The chat app |
| Hold for a person | An approval step pauses a refund or a discount until someone accepts it | None for the built-in approval |
| Same work, many rows | A loop walks a list and runs the same steps for each row | Whatever app holds the list |

Start with the sample in [docs/USAGE.md](docs/USAGE.md). It needs no API key. Add an outside app only when a step has to talk to that app.

## Requirements

| Need | Detail |
| --- | --- |
| Computer | 2 vCPU and 4 GB RAM to start. A small shop machine or a small VPS is enough for a few flows |
| Disk | Several gigabytes free. The application image is about 500 MB. PostgreSQL, Redis, and run history need more. Run details are kept for 30 days by default |
| Software | Docker with Compose v2 (`docker compose version` must succeed), `git`, and `openssl` |
| Windows | Docker Desktop with WSL2. Run the commands in the Linux terminal, not in PowerShell |
| Network | Outbound HTTPS to pull images and to load the piece catalog. Inbound access only if other services must call your webhooks |
| API keys | None to install, and none for the sample flow. A key or a login is required only for the apps you connect |
| License key | None for the Community Edition. Enterprise features are a separate commercial license. See below |

The image and database names this install uses, unchanged:

- `ghcr.io/activepieces/activepieces:0.94.0` (the app and the worker)
- `pgvector/pgvector:0.8.0-pg14` (PostgreSQL)
- `redis:7.0.7`

Pieces are loaded from `https://cloud.activepieces.com/api/v1/pieces`. The template list is loaded from `https://cloud.activepieces.com/api/v1/flow-templates`. Those addresses are how this version finds integrations. Leave them in place.

## Costs

- **This software (Community Edition).** No license fee. The MIT terms are in [LICENSE](LICENSE).
- **The machine.** You pay your host, or you use a computer you already have. There is no per-flow charge in the Community Edition.
- **Connected apps.** OpenAI, Google, Slack, email providers, and similar services bill you on their own terms, and only if you connect them.
- **Enterprise features.** A commercial license from Activepieces Inc. Transformaiton.com does not sell that license.

## Install

The full command list is in [docs/INSTALL.md](docs/INSTALL.md). Short version, from a machine with Docker Compose v2:

```bash
git clone https://github.com/Transformaiton/activepieces.git
cd activepieces
sh tools/deploy.sh
```

Check that the secrets are filled in:

```bash
grep -E '^(AP_ENCRYPTION_KEY|AP_JWT_SECRET|AP_POSTGRES_PASSWORD)=' .env
```

Each of those three lines needs a value. Then, in `docker-compose.yml`, set the worker service to one replica and point it at the app container:

```yaml
worker:
  environment:
    - AP_CONTAINER_TYPE=WORKER
    - AP_FRONTEND_URL=http://app
  deploy:
    replicas: 1
```

The file as shipped asks for five workers. That is more than a 4 GB machine can run comfortably.

Start the stack and confirm it answers:

```bash
docker compose -p activepieces up -d
curl http://localhost:8080/api/v1/health
```

A healthy app returns `{"status":"Healthy"}`. Open [http://localhost:8080](http://localhost:8080). The first account you create is the administrator. There is no default password.

Copy `.env` somewhere safe. `AP_ENCRYPTION_KEY` is what decrypts saved connections. A database backup cannot replace that key.

Leave `AP_EDITION` unset. Unset means the Community Edition. Setting `ee` turns on code that needs a commercial license from Activepieces Inc.

## Quick start

The click-by-click version is [docs/USAGE.md](docs/USAGE.md).

1. Open [http://localhost:8080](http://localhost:8080) and create the first account.
2. Under **Build a Flow**, choose **Start from scratch**.
3. Name the flow. The sample on this page is **Morning shop note**.
4. Set the trigger to **Schedule → Every Day**. Pick an hour and a timezone.
5. Add a **Code** step. Keep `export const code`. Return a small note and a short list of sample orders.
6. Click **Test Step**. The output panel should show the note and the list.
7. Click **Publish**. The switch reads **On schedule**. Turn the switch off when you are only practicing.

![A published sample flow, on a weekday midnight schedule, with the trigger settings open.](docs/images/published-flow.png)

## Troubleshooting and FAQ

**The page does not load.** Run `docker compose -p activepieces ps`. The app, Postgres, and Redis should be Up. Then `curl http://localhost:8080/api/v1/health`. Logs: `docker compose -p activepieces logs -f app`.

**Port 8080 is already used.** Change the host side of `ports` on the `app` service (the left number in `'8080:80'`) and set `AP_FRONTEND_URL` in `.env` to the same port. Leave the container port at 80.

**`docker compose` is not found.** You have the old v1 `docker-compose` tool, or Docker Compose is not installed. Install Compose v2. The command has a space in it.

**The Workers page is empty, or Test Step never finishes.** The worker must use `AP_FRONTEND_URL=http://app`. The address in `.env` is the public address for browsers. Inside the worker, `localhost` means the worker itself.

**Publish stays disabled.** A required field is empty, or the code step no longer has `export const code`. The builder shows **Complete N steps** when something is unfinished.

**Webhooks from other sites never arrive.** `AP_FRONTEND_URL` has to be an address those sites can reach. `http://localhost:8080` works only on that same computer.

**The piece list is empty.** The machine must reach `https://cloud.activepieces.com` over HTTPS. Flows you write yourself still run when the catalog cannot be loaded.

**I forgot the administrator password.** This install does not send mail unless you configure SMTP, so there is no reset email. The recovery steps are in [docs/INSTALL.md](docs/INSTALL.md#i-forgot-the-administrator-password).

**I lost `.env`.** Flows in the database volume are still there. Saved connection secrets cannot be decrypted without the original `AP_ENCRYPTION_KEY`.

**Is there a monthly fee for this copy?** The Community Edition has no license fee. You pay for the computer, and for any outside app you connect.

**Do I need the enterprise license?** For the Community Edition, no. Features under `packages/ee/` and `packages/server/api/src/app/ee` need a commercial license from Activepieces Inc. before you use them in production.

**Does the product phone home?** Product analytics starts on. Set `AP_TELEMETRY_ENABLED=false` in `.env` before the first start to opt out from the beginning. After the first start, the switch is **Platform Admin → Account → Configurations**. The event list is on that same screen. Analytics is separate from your flow data.

More install failures are in [docs/INSTALL.md](docs/INSTALL.md). More builder problems are in [docs/USAGE.md](docs/USAGE.md).

## Enterprise features

The Community Edition in this repository is MIT-licensed. Read [LICENSE](LICENSE).

Code under `packages/ee/` and `packages/server/api/src/app/ee` is not MIT. It is covered by the commercial terms in [packages/ee/LICENSE](packages/ee/LICENSE). Using those enterprise features in production requires a valid commercial license from **Activepieces Inc.** for the right number of seats. Their terms are at [https://activepieces.com/terms](https://activepieces.com/terms). Questions about that license go to Activepieces Inc. at [sales@activepieces.com](mailto:sales@activepieces.com).

This customer guide installs the Community Edition. It does not turn enterprise features on.

## Built and supported by Transformaiton.com

Transformaiton.com helps small businesses put practical AI and automation to work. The spelling is deliberate: Transformaiton.

| | |
| --- | --- |
| Website | [https://transformaiton.com/](https://transformaiton.com/) |
| Email | [info@transformaiton.com](mailto:info@transformaiton.com) |
| GitHub | [https://github.com/Transformaiton](https://github.com/Transformaiton) |

Write to us about installing this copy, the sample flow, or how a small shop might use it. We support customers who run this Community Edition package. We are not the vendor of the enterprise license.

## Credits

The original project is [Activepieces](https://github.com/activepieces/activepieces), by Activepieces Inc. and the people who contribute pieces and fixes there.

- Copyright (c) 2020-2024 Activepieces Inc. The MIT text for the Community Edition is in [LICENSE](LICENSE), unchanged.
- Enterprise and commercial terms: copyright (c) 2022-2023 Activepieces Inc., in [packages/ee/LICENSE](packages/ee/LICENSE), unchanged.
- Third-party components keep the license their owners gave them, as the LICENSE file states.
- The contributor list and the project's history live on the upstream repository: [https://github.com/activepieces/activepieces](https://github.com/activepieces/activepieces).

**Transformaiton.com is not affiliated with, sponsored by, or endorsed by Activepieces Inc.** "Activepieces" is their trademark. It stays on the Docker image, the package names, and the product interface.

## Modifications by Transformaiton.com

This public copy keeps the application code as published by the Activepieces project. Transformaiton.com replaced this README and added [docs/INSTALL.md](docs/INSTALL.md) and [docs/USAGE.md](docs/USAGE.md), plus the screenshots under `docs/images/` that were captured from a real Community Edition run. No files under `packages/ee/` were edited.

## License

Community Edition: MIT. See [LICENSE](LICENSE).

Enterprise code under `packages/ee/` and `packages/server/api/src/app/ee`: commercial license. See [packages/ee/LICENSE](packages/ee/LICENSE).
