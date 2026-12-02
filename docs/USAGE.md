# Use the product

A short path through the Community Edition for a small business: create the administrator, build one flow that needs no API key, test it, and publish it. Then connect a real app when you are ready.

The screens below are from a real run of `ghcr.io/activepieces/activepieces:0.94.0` (Community Edition). The sample person is **Sam Rivera** (`sam.rivera@example.com`). The flow is **Morning shop note**. The orders in the script are fictional. The interface says Activepieces because the application code is unchanged.

Install first, if you have not: [INSTALL.md](INSTALL.md). When `curl http://localhost:8080/api/v1/health` returns `{"status":"Healthy"}`, continue here.

## 1. Create the first account

Open [http://localhost:8080](http://localhost:8080).

![Create your account. First name, last name, email, and password. This account becomes the administrator.](images/sign-up.png)

Fill in:

- First name and last name
- A real email you can remember. This install does not send mail unless you add SMTP later, so pick an address you will not lose
- A long password

You can clear the updates checkbox. This install does not send mail until SMTP is configured.

Click **Sign up**.

The first account is the platform administrator. There is no shared default password.

You land in **Personal Project**, on **Automations**.

## 2. Create a flow

On a new project the page says **Get started** and offers **Build a Flow → Start from scratch**.

After the first flow exists, the same action is **Create New** on the Automations list.

1. Click **Start from scratch** (or **Create New**).
2. Click the name **Untitled** in the top bar and rename it `Morning shop note`.
3. Click the empty trigger.
4. Choose **Schedule**, then **Every Day**.
5. Set **Hour of the day** and **Timezone**. The sample uses midnight, `(GMT+00:00) UTC`, with **Run on weekends** left off. That schedule runs Monday to Friday.
6. Click the **+** under the trigger.
7. Choose **Code**, then the action **Code** ("Powerful Node.js & TypeScript code with npm").

The canvas now has two steps: **1. Every Day** and **2. Code**.

![Morning shop note in the builder. The schedule is step 1. The Code step has been tested.](images/flow-builder.png)

## 3. Write a step that needs no API key

Open the Code step. The editor must keep this first line. If you rename or delete `code`, the step fails:

```ts
export const code = async (inputs) => {
```

Replace the body with a packing note and three sample orders. Nothing in this script calls the network.

```ts
export const code = async (inputs) => {
  const orders = [
    { id: "1001", item: "Ceramic mug", qty: 2 },
    { id: "1002", item: "Linen tote", qty: 1 },
    { id: "1003", item: "Notebook", qty: 4 },
  ];
  return {
    note: "Good morning. Three sample orders are ready to pack.",
    orderCount: orders.length,
    orders,
  };
};
```

Click **Test Step**.

A successful test shows a green **Tested Successfully** bar and the return value:

- `note` — `Good morning. Three sample orders are ready to pack.`
- `orderCount` — `3`
- `orders` — three rows: ceramic mug, linen tote, notebook

![The Code step after Test Step. The output is the sample note, a count of 3, and the three orders.](images/test-output.png)

The step on the canvas shows a green **Tested** mark. That mark means this draft ran once in the builder. It does not mean the flow is live.

**Inputs** on the Code step are optional. Add a pair only when later steps must read a value from an earlier step (`inputs.key`). This sample does not need any.

## 4. Publish

Drafts are saved as you edit. A draft does not run on the schedule.

Click **Publish**. Publishing turns the flow on. The switch in the top right reads **On schedule**, with the next description under it (`Mon–Fri at 12 AM` in the sample).

![The same flow after Publish. The switch is on, and the trigger is set to midnight UTC on weekdays.](images/published-flow.png)

Turn the switch **off** when you were only practicing. A flow that is off ignores its trigger.

While the flow is on, the next matching time will run it for real. The sample only writes a note inside the run record. It does not send email or call another service.

Find it again under **Automations**. Status shows the schedule and the owner.

![Automations list. Morning shop note is on schedule, owned by the sample account.](images/automations-list.png)

## 5. Read the run

After a test of the whole flow, or after the schedule fires:

1. Open **Runs** (the tab on the project, or **Runs** in the builder's top bar).
2. Open the run.
3. Click a step. **Input** and **Output** are on the side.
4. A failed step shows the error in the output.

Two ways to try again, from the run:

| Choice | What it does |
| --- | --- |
| **From failed step** | Continues the same run at the step that failed. Earlier steps keep their output. Uses the version the run started on |
| **On latest version** | Starts a new run on the latest published version, with the same trigger data. Publish your fix first |

A flow that was never published has nothing to run, so its switch stays disabled until the first successful publish.

## 6. Connect a real app

Do this when a step must talk to a service you already pay for or already use. The sample above does not need it.

1. Add a step and pick the app (Gmail, Slack, a spreadsheet, an AI provider, and so on).
2. When the step asks for a **connection**, create one.
3. Sign in, or paste the API key that vendor gave you.
4. Test the step. Fix the key if the vendor rejects it.
5. Publish again. The live flow updates in place. A webhook URL stays the same across publishes.

Keys are stored encrypted with `AP_ENCRYPTION_KEY` from `.env`. Back that file up. See [INSTALL.md](INSTALL.md).

Each vendor bills its own API. This Community Edition does not add a fee on top.

The piece has to be fetched from `https://cloud.activepieces.com/api/v1/pieces` the first time you use it. The machine needs outbound HTTPS for that.

## 7. A few things you will use next

**Variables.** In the builder, the **Variables** tab stores a value you want to reuse (a shop name, a threshold). Reference it from a step instead of pasting it into every action.

**Tables.** **Create a Table** on the project home is a small database inside the project. A flow can add and read rows. By default a table holds up to 10,000 records and 100 fields.

**Branches and loops.** A router sends the run down one path. A loop repeats a group of steps for each item in a list. Both are pieces on the step picker, under utilities.

**Approval.** A human-input step pauses the run until someone accepts or rejects it. Use it for a refund, a discount, or anything that should not leave the shop unattended.

**Templates.** **Use Templates** opens a gallery loaded from `https://cloud.activepieces.com/api/v1/flow-templates`. Most templates expect accounts at the apps they mention. They are starting points, not finished shop procedures.

## 8. Turn a flow off, or change it

- The switch on the flow, in the builder or in the list, enables or disables the trigger. Off means a webhook call does not start a run.
- Edits after publish stay as a draft until you press **Publish** again. The banner **You have unpublished changes** means the live version is still the previous one.
- **Discard changes** drops the draft and keeps the live version.

## Troubleshooting

### Publish stays grey

A required field is empty, or the code step lost `export const code`. Use **Complete N steps** at the top of the canvas. It jumps to the first unfinished step. A schedule with a bad cron expression fails at publish time and the flow stays off. Fix the trigger and publish again.

### Test Step does nothing, or spins

The worker has to reach the app. On the Docker Compose install, the worker's own `AP_FRONTEND_URL` must be `http://app`. The public URL stays in `.env`. Details are in [INSTALL.md](INSTALL.md#the-workers-page-is-empty).

Also check `docker compose -p activepieces ps` and confirm a worker is running. The shipped compose file asks for five workers; a small machine should use one. See [INSTALL.md](INSTALL.md#5-size-the-worker-for-a-small-machine).

### The code step returns an error

Read the output of that step. Common causes:

- `export const code` was renamed
- The script throws (a typo, or a missing `return`)
- An npm package was named but not added under **Dependencies**

The sample script uses no packages. If you add one, use **Add package** and name the package the `import` expects.

### A connected app returns 401 or "invalid key"

The key or the login expired, or it was pasted with a space. Open the connection, replace the secret, and use **From failed step** if you want the rest of that run to continue without repeating earlier steps.

### The run list is empty

The flow is off, it was never published, or the schedule has not come due yet. **Test Step** checks one step in the builder. It is not the same as a row on the Runs tab. Use **Test Flow** when you want a full run immediately. The trigger may ask you to load sample data first.

### I cannot sign in

There is no default account. Use the email from step 1. If the password is lost, reset it in Postgres. The commands are in [INSTALL.md](INSTALL.md#i-forgot-the-administrator-password).

## Support

Transformaiton.com built this customer guide and supports small businesses who run this package.

- Website: [https://transformaiton.com/](https://transformaiton.com/)
- Email: [info@transformaiton.com](mailto:info@transformaiton.com)
- GitHub: [https://github.com/Transformaiton](https://github.com/Transformaiton)

Transformaiton.com is not affiliated with or endorsed by Activepieces Inc. The original project and its authors: [https://github.com/activepieces/activepieces](https://github.com/activepieces/activepieces).

Enterprise features under `packages/ee/` and `packages/server/api/src/app/ee` need a commercial license from Activepieces Inc. This guide uses the Community Edition only.
