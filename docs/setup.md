# Setup

These instructions assume you have a running n8n instance and a PostgreSQL server that n8n can reach. The workflow was developed and tested using Docker on Ubuntu Server.

## 1. Prepare PostgreSQL

Create the PostgreSQL database `contact_sync` first. Then run [schema.sql](../database/schema.sql) against that database to create the `contacts` table:

```bash
createdb -U YOUR_DB_USER contact_sync
psql -U YOUR_DB_USER -d contact_sync -f database/schema.sql
```

Run the commands from the repository root with a user authorised to create databases and tables. If PostgreSQL runs in Docker, use a client in the database container or one that can connect to it.

The schema creates `public.contacts` inside the `contact_sync` database. It defines an integer primary key and required text fields for name, email and company. Give the n8n database role permission to connect to the database, use the public schema and select, insert and update rows in the contacts table.

## 2. Prepare file paths

The workflow uses these paths inside the n8n container:

| Purpose | Container path |
| --- | --- |
| Input CSV | `/home/node/.n8n-files/p01/expected_contacts.csv` |
| Output report | `/home/node/.n8n-files/reports/contact_differences.csv` |

From the repository root on the Docker host, create the directories and copy the example input file:

```bash
mkdir -p n8n-files/p01 n8n-files/reports
cp data/expected_contacts.csv n8n-files/p01/
```

Add the two bind mounts to your existing n8n service in Docker Compose. Adjust the host-side paths if your Compose file is elsewhere. Keep the existing n8n data volume and other settings.

```yaml
volumes:
  - ./n8n-files/p01:/home/node/.n8n-files/p01:ro
  - ./n8n-files/reports:/home/node/.n8n-files/reports:rw
```

The n8n container user needs read access to the input file and write access to the reports directory. Check its UID and GID with `docker compose exec n8n id`. For a container user with UID and GID 1000, for example:

```bash
sudo chown -R 1000:1000 n8n-files
chmod 755 n8n-files/p01 n8n-files/reports
chmod 644 n8n-files/p01/expected_contacts.csv
```

Use the actual IDs for your installation. If n8n restricts file access, ensure the allowed paths include both mounted directories (for example, allow `/home/node/.n8n-files`). Recreate the n8n container after changing its Compose configuration.

## 3. Import the workflows

Create a workflow in n8n and import each JSON file from the workflow menu:

- [global-error-handler.json](../workflows/global-error-handler.json)
- [p01-contact-sync.json](../workflows/p01-contact-sync.json)

Save both workflows. The exports are inactive and contain no credential bindings.

## 4. Configure credentials

**PostgreSQL:** Create a PostgreSQL credential in n8n. Enter the database host (the Docker service name if both services share a Compose network), port (usually 5432), database `contact_sync`, username and password. Configure SSL as required by your connection.

Select the credential in **Fetch Existing DB Contacts** and **Upsert Valid Contacts**. Check that the selected table is `public.contacts` and the UPSERT matches on `id`.

**Telegram:** Create a bot with BotFather if needed. Start a conversation with the bot or add it to the intended chat, obtain the chat ID, and create a Telegram API credential in n8n using the bot token.

In the Global Error Handler's **Send Error Notification** node, select the credential and replace `YOUR_TELEGRAM_CHAT_ID` with your own chat ID. Save the workflow.

## 5. Register the error handler

Open P01 – Contact Sync & Report. In the workflow settings, select **Global Error Handler** as the Error Workflow and save. This association is not included in the exported JSON because it depends on your n8n instance.

The handler starts with an Error Trigger and does not need its own schedule. n8n invokes it for failed automatic executions, not normal manual test runs.

## 6. Run and schedule

Run the main workflow manually. Inspect the database rows, generated report and execution summary. See the [testing notes](testing.md) for checks you can repeat.

Confirm the workflow timezone is Europe/Berlin and the Schedule Trigger uses `0 8 * * 1-5`. Change either setting if you need a different schedule. Publish or activate the main workflow (depending on your n8n version) to enable automatic execution.

To use another contact source, update the API endpoint and **Normalize API Contacts** node to map the response to `id`, `name`, `email` and `company`. Check the validation rules and supply an expected CSV with those columns.

Keep credentials, generated reports and locally configured workflow exports outside the public repository.
