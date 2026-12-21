# Contact Sync & Report

An n8n automation that retrieves contacts from a REST API, compares them with an expected CSV file and synchronises valid records with PostgreSQL. It writes a CSV discrepancy report and sends Telegram notifications when an automatic execution fails.

![Contact Sync & Report workflow in n8n](assets/workflow.png)

## How it works

1. Fetch contacts from the API and map them to four fields: ID, name, email and company.
2. Validate the incoming contacts and record reasons for rejected records.
3. Compare valid contacts with the expected CSV by ID. Report missing contacts, field differences and rejected records.
4. Compare valid contacts with existing PostgreSQL records and insert or update them using UPSERT.
5. Return an execution summary with inserted, updated, unchanged, total checked and rejected counts.

The CSV is a reference for reporting, not a filter for database writes. All valid API contacts are passed to PostgreSQL, including unchanged contacts.

Failed API requests are retried. Critical errors stop the execution, and a separate Global Error Handler sends a Telegram message when a registered automatic execution fails.

The workflow can be run manually or scheduled for weekdays at 08:00 (Europe/Berlin).

## Technologies

n8n, REST API, JavaScript, JSON, CSV, PostgreSQL, Docker and Telegram Bot API.

## Getting started

1. Set up n8n, create the PostgreSQL database `contact_sync`, then run [schema.sql](database/schema.sql) to create the `contacts` table in that database.
2. Place the [expected contacts CSV](data/expected_contacts.csv) in the configured input directory and provide a writable report directory.
3. Import the [main workflow](workflows/p01-contact-sync.json) and [Global Error Handler](workflows/global-error-handler.json).
4. Configure the PostgreSQL and Telegram credentials and register the error handler.
5. Test the main workflow manually before publishing or activating it for automatic execution.

Follow the [setup instructions](docs/setup.md) for the required paths, permissions and credential configuration.

The included workflows are inactive on import, without credential bindings. They use the public JSONPlaceholder users API and example contact data. To use your own API, adjust the endpoint, field mapping in **Normalize API Contacts** and validation rules to match its response, and supply your own expected CSV.

## Example output

The [example discrepancy report](examples/contact_differences.csv) shows seven contacts missing from the expected CSV and one contact missing from the valid API results.

On a successful repeat run with 10 valid, unchanged contacts and no rejected records, the execution summary looks like this:

```json
{
  "inserted": 0,
  "updated": 0,
  "unchanged": 10,
  "total_checked": 10,
  "rejected": 0
}
```

The summary counts data changes detected before the database write, not the number of SQL operations performed. All 10 valid contacts still pass through UPSERT.

## Documentation

- [Setup and configuration](docs/setup.md)
- [Workflow architecture and limitations](docs/architecture.md)
- [Testing and verification](docs/testing.md)

## Licence

Released under the [MIT Licence](LICENSE).
