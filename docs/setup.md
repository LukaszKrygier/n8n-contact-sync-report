# Setup

The project was developed on a self-hosted n8n instance on Ubuntu Server using Docker and PostgreSQL. These instructions assume n8n is already running and PostgreSQL is reachable from it.

## 1. Prepare PostgreSQL

Create a database named `contact_sync` with a PostgreSQL administrator:

```bash
createdb -U YOUR_DB_USER contact_sync
psql -U YOUR_DB_USER -d contact_sync -f database/schema.sql
```

Run the commands from the repository root with a user authorised to create databases and tables. For a database in Docker, use the PostgreSQL client inside the database container or connect from a client with access to it.

The schema creates `public.contacts` with an integer primary key and required text fields for name, email and company. Give the n8n database role access to connect to the database, use the public schema and select, insert and update the contacts table.

## 2. Prepare file paths

The workflow uses these exact paths inside the n8n container:

| Purpose | Container path |
| --- | --- |
| Input CSV | `/home/node/.n8n-files/p01/expected_contacts.csv` |
| Output report | `/home/node/.n8n-files/reports/contact_differences.csv` |

For example, from the repository root on the Docker host:

```bash
mkdir -p n8n-files/p01 n8n-files/reports
cp data/expected_contacts.csv n8n-files/p01/
```

Add the following bind mounts to the existing n8n service in your Compose file. Adjust the host-side paths if your Compose file is elsewhere. Keep the existing n8n data volume and other settings.

```yaml
volumes:
  - ./n8n-files/p01:/home/node/.n8n-files/p01:ro
  - ./n8n-files/reports:/home/node/.n8n-files/reports:rw
```

The n8n container user must be able to read the input and write to the reports directory. Check its effective UID and GID with `docker compose exec n8n id`. Set ownership and permissions on the host accordingly. For the standard node UID/GID of 1000, an example is:

```bash
sudo chown -R 1000:1000 n8n-files
chmod 755 n8n-files/p01 n8n-files/reports
chmod 644 n8n-files/p01/expected_contacts.csv
```

Use the actual IDs for your installation. Avoid granting write access to everyone. Ensure the n8n file-access restriction, if configured, allows both mounted directories (for example, restrict it to `/home/node/.n8n-files`). Recreate the n8n container after changing its Compose configuration.

## 3. Import both workflows

In n8n, create a workflow and import each JSON file from the workflow menu:

- [global-error-handler.json](../workflows/global-error-handler.json)
- [p01-contact-sync.json](../workflows/p01-contact-sync.json)

Save both workflows. The exports are inactive and contain no credential bindings.

## 4. Configure credentials

**PostgreSQL:** Create a PostgreSQL credential in n8n. Enter the database host (the Docker service name if n8n and PostgreSQL share a Compose network), port (usually 5432), database `contact_sync`, username and password. Configure SSL according to your database connection. Select the credential in both PostgreSQL nodes: **Fetch Existing DB Contacts** and **Upsert Valid Contacts**. Check that the selected table is `public.contacts` and that the UPSERT matches on `id`.

**Telegram:** Create a bot with BotFather if you do not already have one. Start a conversation with the bot or add it to the intended chat, obtain the chat ID, and create a Telegram API credential in n8n using the bot token. In the Global Error Handler's **Send Error Notification** node, select the credential and replace `YOUR_TELEGRAM_CHAT_ID` with your own chat ID. Save the workflow. Do not commit these values or re-export a configured workflow to the public repository.

## 5. Register the error handler

Open P01 – Contact Sync & Report. In the workflow settings, select **Global Error Handler** as the Error Workflow and save. This association was deliberately omitted from the export because it is specific to the n8n instance. The error handler starts with an Error Trigger and does not need its own schedule.

n8n invokes an error workflow on failed automatic executions, not on normal manual test runs.

## 6. Run and schedule

Run the main workflow manually and inspect the execution summary, the database rows and the generated report. The [testing notes](testing.md) describe the scenarios tested during development.

Confirm that the workflow timezone is Europe/Berlin and that the Schedule Trigger uses `0 8 * * 1-5`. Publish or activate the main workflow (depending on your n8n version) to enable automatic execution at 08:00 on weekdays.

Keep locally configured workflow exports, credentials and generated reports outside the version-controlled project files.
